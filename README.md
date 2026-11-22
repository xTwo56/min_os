# min_os

MinOS is a bare-metal x86-64 kernel written in Rust. It runs in QEMU and uses Rust's `core` and `alloc` libraries without an operating system or standard library. Its interactive demo prints a startup message and echoes keyboard input to a VGA text console.

## Set up and run

Install Git, Rust via `rustup`, and QEMU with `qemu-system-x86_64` on your PATH. On Debian or Ubuntu, the QEMU package is `qemu-system-x86`.

```sh
git clone https://github.com/xTwo56/min_os.git
cd min_os
rustup toolchain install nightly --component rust-src --component llvm-tools-preview
cargo +nightly install bootimage --locked
cargo run --locked
```

In the QEMU window, look for `we asyncin, let that..`. Click inside the window and type to see your keystrokes echoed. The timer interrupt also prints dots. Close the window to stop the kernel.

## Architecture

1. **Boot.** The bootloader loads the kernel and passes `BootInfo` to [`kernel_main`](src/main.rs). Cargo builds `core`, `alloc`, and `compiler_builtins` for the [custom target](x86_64-min_os.json). The [Cargo configuration](.cargo/config.toml) uses `bootimage runner` to package the kernel and start QEMU.
2. **CPU setup and interrupts.** Kernel initialization loads the GDT and task state segment, installs the interrupt descriptor table, initializes the chained 8259 interrupt controllers, and enables interrupts. The IDT handles breakpoints, page faults, double faults, and timer and keyboard interrupts. Double faults use a dedicated stack so the handler can run after a stack overflow. [GDT](src/gdt.rs) · [Interrupts](src/interrupts.rs)
3. **Paging and heap.** The kernel uses the bootloader's physical memory offset to access the active page tables. It selects unused 4 KiB physical frames from regions marked usable in the bootloader's memory map and maps writable pages for a 100 KiB heap at virtual address `0x4444_4444_0000`. The global allocator reuses fixed-size blocks from 8 to 2,048 bytes and uses a linked-list heap to obtain new blocks or handle larger or more strictly aligned requests. [Paging](src/memory.rs) · [Heap](src/allocator.rs) · [Fixed-size allocator](src/allocator/fixed_size_block.rs)
4. **Tasks and keyboard.** After initializing the heap, the kernel starts the executor with a startup task and a keyboard task. The executor polls pinned futures from a ready queue. Wakers enqueue task IDs for another poll, and the CPU halts when the queue is empty. The keyboard interrupt handler reads a scancode from port `0x60`, hands it to a bounded queue, and acknowledges the interrupt. The keyboard task awaits input, decodes it, and prints from task context. Scheduling is cooperative, so tasks yield when their futures return `Pending`. [Executor](src/task/executor.rs) · [Keyboard stream](src/task/keyboard.rs)

The [VGA console](src/vga_buffer.rs) writes to the text buffer at `0xB8000`. The [serial driver](src/serial.rs) writes to COM1 at port `0x3F8), which QEMU routes to the host terminal during tests.

## Test and build an image

```sh
cargo test --locked       # Run the kernel tests in QEMU
cargo bootimage --locked  # Build a bootable disk image
```

The tests boot in QEMU, report results over serial, and signal success or failure through QEMU's debug-exit device. They cover basic boot, VGA output, breakpoint handling, expected panics, stack overflow, and heap allocation and reuse.

The disk image is saved at `target/x86_64-min_os/debug/bootimage-min_os.bin`. To boot it directly, run:

```sh
qemu-system-x86_64 -drive format=raw,file=target/x86_64-min_os/debug/bootimage-min_os.bin
```

See [LICENSE-MIT](LICENSE-MIT) for the license.

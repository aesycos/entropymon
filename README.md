# Entropymon

A small Linux terminal utility from 2019 that visualizes the kernel's available entropy as a vertical gauge. It is written in C and uses ncurses.

The original version was described as v0.0.1. This is an early experimental utility, not a security or randomness-quality diagnostic.

![Entropymon terminal gauge](screenshots/gifs/entropymon.gif)

## Requirements

- Linux with `/proc/sys/kernel/random/entropy_avail` exposed by procfs.
- An interactive terminal supported by ncurses.
- `make`, Clang (the Makefile's default C compiler), and `strip`.
- ncurses development headers and the ncurses and terminfo libraries (`-lncurses -ltinfo`).

The original README listed Clang 8.0.1 and GCC 8.3.0; those were historical toolchain versions, not verified minimum requirements.

## Build and run

From the repository root:

```sh
mkdir -p bin obj
make
./bin/entropymon
```

Creating the output directories explicitly is important: the existing Makefile does not create them.

To install the already-built executable into `/usr/local/bin`:

```sh
sudo make install
entropymon
```

The `install` target expects the binary to exist first. Installation is optional; running directly from `bin/` needs no administrator privileges.

The application updates its display roughly every 250 ms when idle and adjusts the gauge height to the terminal. There is no dedicated quit key in this version; use **Ctrl+C** to stop it. If the terminal is left in an unusual state, run `reset` in the shell.

A left mouse click, in a terminal that supports mouse events, triggers an experimental 4096-byte read from `/dev/random`. This is not a reliable way to clear the kernel's entropy pool, and the read may block. Avoid clicking if you only want to observe the gauge.

## How the gauge works

`src/main.c` reads Linux's `entropy_avail` counter and converts it to an integer percentage relative to a **hard-coded** reference of 4096. This was the scale used by the original utility. It does not inspect the kernel's actual pool size, and the displayed number is capped at 99%.

For these reasons, the gauge may be misleading on kernels with different pool sizes. It does not measure the quality of cryptographic random numbers or whether a system is safe.

### Source layout

| Path | Role |
| --- | --- |
| [`src/main.c`](src/main.c) | Terminal initialization, event loop, gauge rendering, entropy reads and experimental mouse action. |
| [`Makefile`](Makefile) | Compiles C sources, links ncurses, strips the binary and provides clean/install targets. |
| [`screenshots/gifs/entropymon.gif`](screenshots/gifs/entropymon.gif) | Original demonstration. |
| [`AUTHORS`](AUTHORS) | Original author attribution. |
| [`LICENSE`](LICENSE) | GNU General Public License, version 2. |

### Development and known limitations

- `getEntropy()` reads into a fixed four-byte buffer without checking the byte count or explicitly adding a terminator before calling `atoi()`.
- `flush_entropy()` does not correctly recognize all file-open failures or check read results.
- The fixed 4096-point scale should be replaced with a kernel-appropriate value.
- The endless event loop does not implement normal keyboard quit and terminal teardown.
- The Makefile does not create the output directories automatically.

These are possible future maintenance tasks; the existing behavior is unchanged.

Use `make clean` to remove object files and `make cleanall` to remove object files and the executable.

## License

GNU General Public License version 2. See [LICENSE](LICENSE).

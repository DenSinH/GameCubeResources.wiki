Now that I have gotten quite a way with the CPU it's time to pay attention to graphics. After some reading and asking around I know the following things:
(I will be referencing registers mentioned by YAGCD)

The CPU has a Write Gather Pipe, of which the address can be configured through the WPAR register. Generally, this is set to `0c008000`. Which is the location of the `GX_FIFO` according to YAGCD. This WPAR _could_ be set to something else. But for now Ill assume that this is always the location of it. At the other end of the write gather pipe is the `GX_FIFO`. What happens is that when data is written to the WPAR, it fills a buffer, and when this buffer has at least 32 bytes, it is burst into a different memory location. From what I understand, this memory location is the _actual_ GX_FIFO. 

This _actual_ GX_FIFO is a buffer in memory, of significant size to buffer enough commands. I am using a demo from libOGC to try and get a triangle on the screen (also in this repo). In this demo the following happens:
```C
// initialize fifo buffer to some address in K1 (c0000000) RAM of size 0x40000
fifoBuffer = MEM_K0_TO_K1(memalign(32, FIFO_SIZE));
memset(fifoBuffer, 0, FIFO_SIZE);

GX_Init(fifoBuffer, FIFO_SIZE);
```

Looking at the source for libOGC, `GX_Init` calls `GX_InitFifobase` with the base address and the size, setting the `FIFO_base_lo/hi` registers to the proper values, and the read write distance to 0.

These registers are registers in the Command Processor region of memory (CP). Judging from output from my emulator:

```
[WARN]:Hardware register halfword write access: cc000020 (68e0)
[WARN]:Hardware register halfword write access: cc000022 (001e)
[WARN]:Hardware register halfword write access: cc000024 (68dc)
[WARN]:Hardware register halfword write access: cc000026 (0022)
```

And judging from `GX_InitFifobase` in `gx.h/c`:

```C
ptr->buf_start = (u32)base;
ptr->buf_end = (u32)base + size - 4;
ptr->size = size;
ptr->rdwt_dst = 0;
```
The output makes sense: the FIFO buffer is set from `001e68e0 -> 002268dc (inclusive)` in memory. This buffer is filled whenever commands are written to it (and the CP write pointer advances). Then once commands are written to it, the read pointer starts advancing and reading those same commands and processing them. It is in theory possible that the write pointer catches up with the read pointer (as the buffer is circular). This would cause an interrupt. Then there are things like breakpoints/watermarks to cause interrupts for when the read pointer (or write pointer?) passes certain points in the buffer.

### Parsing the commands

After parsing the commands, I can see somewhat what the flipper does (or tries to at least). There's now some output like this:
```C
[CP]: Load BP reg: 0f0000ff
[CP]: Load BP reg: 6900049e
[CP]: Load BP reg: 0f0000ff
[CP]: Load BP reg: 4600024c
[CP]: Load CP register 80 with 80000000
[CP]: Load CP register 81 with 80000000
[CP]: Load CP register 82 with 80000000
[CP]: Load CP register 83 with 80000000
[CP]: Load CP register 84 with 80000000
[CP]: Load CP register 85 with 80000000
[CP]: Load CP register 86 with 80000000
[CP]: Load CP register 87 with 80000000
[CP]: Load 1 XF registers starting at 1000 (first value 0000003f)
[CP]: Load 1 XF registers starting at 1012 (first value 00000001)
```
First it loads some BP registers, they seem to be timing related according to YAGCD. Then it loads the CP `Vertex attribute table group 1` registers. Then it loads some default values into XF registers (`3f` at `0x1000` = error, `01` at `0x1012` = DualTexTrans (also default)). Then it loads some more default values. This all just seems to be setup. A lot of BP/XF registers seem to be loaded with incrementing values. All of this still seems to be pretty standard stuff.

After this, the most important stuff seems to be the last few commands
```C
[CP]: Load CP register 30 with 3cf3cf00
[CP]: Load 1 XF registers starting at 1018 (first value 3cf3cf00)
[CP]: Load CP register 40 with 00f3cf3c
[CP]: Load 1 XF registers starting at 1019 (first value 00f3cf3c)
[CP]: Data for primitive (00)
[CP]: Data for primitive (03)  <- number of vertices
[CP]: Data for primitive (00)
[CP]: Data for primitive (00)
[CP]: Data for primitive (01)
[CP]: Data for primitive (01)
[CP]: Data for primitive (02)
[CP]: Data for primitive (02)
[CP]: Draw primitive (90)  <- enough data for draw command, 90 means TRIANGLE
[CP]: Load BP reg: 45000002
```
It loads some values into matrix XF/CP registers, and then sends the command to render a triangle, sending 2 bytes per vertex (`00 00`, `01 01` and `02 02`). After this, it sends a write command to internal BP register `45` (`PE_DONE`) to signify the draw is done.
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
[CP]: Draw primitive (90)  <- enough data for draw command, 90 means TRIANGLE, format 0
[CP]: Load BP reg: 45000002
```
It loads some values into matrix XF/CP registers, and then sends the command to render a triangle, sending 2 bytes per vertex (`00 00`, `01 01` and `02 02`). After this, it sends a write command to internal BP register `45` (`PE_DONE`) to signify the draw is done.

### Parsing draw commands

Draw commands take a variable amount of inputs. In this case, it is pretty clear that each vertex took 2 bytes as input, which seem to correspond to the position and color index in an indirect array. The data in a vertex command is always in a fixed order (from YAGCD):

1. PNMTXIDX - Position/Normal Matrix Index
1. TEX0MTXIDX - Texture 0 Matrix Index
1. TEX1MTXIDX - Texture 1 Matrix Index
1. TEX2MTXIDX - Texture 2 Matrix Index
1. TEX3MTXIDX - Texture 3 Matrix Index
1. TEX4MTXIDX - Texture 4 Matrix Index
1. TEX5MTXIDX - Texture 5 Matrix Index
1. TEX6MTXIDX - Texture 6 Matrix Index
1. TEX7MTXIDX - Texture 7 Matrix Index
1. POS - Position Vector
1. NRM - Normal or NBT - Binormal vector (T, B)
1. CLR0 - Color0 (Diffused)
1. CLR1 - Color1 (Specular)
1. TEX0 - Texture 0 data
1. TEX1 - Texture 1 data
1. TEX2 - Texture 2 data
1. TEX3 - Texture 3 data
1. TEX4 - Texture 4 data
1. TEX5 - Texture 5 data
1. TEX6 - Texture 6 data
1. TEX7 - Texture 7 data

Not everything in this list has to be present (though generally, you'd probably want to pass positions and either colors or textures). Whether these values are present is stored in the VCD register corresponding to the format passed in the lower 3 bits of the draw command:

#### VCD (lo) registers:

| bit(s) |   | description                                |
|--------|---|--------------------------------------------|
| 17-31  |   | unused                                     |
| 15-16  |   | COL1 - Color1 (Specular)                   |
| 13-14  |   | COL0 - Color0 (Diffused)                   |
| 11-12  |   | NRM - Normal or Normal/Binormal/Tangent    |
| 9-10   |   | POS - Position                             |
| 8      |   | T7MIDX                                     |
| 7      |   | T6MIDX                                     |
| 6      |   | T5MIDX                                     |
| 5      |   | T4MIDX                                     |
| 4      |   | T3MIDX                                     |
| 3      |   | T2MIDX                                     |
| 2      |   | T1MIDX                                     |
| 1      |   | T0MIDX - Texture Coordinate 0 Matrix Index |
| 0      |   | PMIDX - Position/Normal Matrix Index (*1)  |

#### VCD (hi) registers:

| bit(s) |   | description                 |
|--------|---|-----------------------------|
| 16-    |   | unused                      |
| 14-15  |   | TEX7 - texture coordinate 7 |
| 12-13  |   | TEX6 - texture coordinate 6 |
| 10-11  |   | TEX5 - texture coordinate 5 |
| 8-9    |   | TEX4 - texture coordinate 4 |
| 6-7    |   | TEX3 - texture coordinate 3 |
| 4-5    |   | TEX2 - texture coordinate 2 |
| 2-3    |   | TEX1 - texture coordinate 1 |
| 0-1    |   | TEX0 - texture coordinate 0 |

in which the bits signify the following values:
| value | Vertex/Color                | Pos/Tex Matrix Index |
|-------|-----------------------------|----------------------|
| 0     | no data present             | no data present      |
| 1     | direct                      | direct               |
| 2     | i8 - indirect/8 bit index   | n/a                  |
| 3     | i16 - indirect/16 bit index | n/a                  |

In our case, the VCD was set so only POS and COL0 were enabled, set to `i8 direct` mode, which indeed gives us 2 bytes per vertex. If it is direct, or to know the stride in the case it is indirect, we'd still have to know the format of the eventual data. This is stored in the VAT registers for the format we had selected. 

#### VAT_A:
<table>
<tbody>    
    <tr>
        <td nowrap="" align="center"><b>bit(s)</b></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><b>description</b></td>
    </tr>
    <tr>
        <td nowrap="" align="center">31</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>NORMALINDEX3 (*1)</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">
<table>
<tbody>    <tr>
        <td nowrap="" align="center">0</td>
        <td nowrap="">single index per normal</td>
    </tr>
    <tr>
        <td nowrap="" align="center">1</td>
        <td nowrap="">triple-index per nine-normal</td>
    </tr>
</tbody></table>
</td>
    </tr>
    <tr>
        <td nowrap="" align="center">30</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>BYTEDEQUANT (should always be 1)</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">
<table>
<tbody>    <tr>
        <td nowrap="" align="center">0</td>
        <td nowrap="">shift does not apply to u8/s8 components</td>
    </tr>
    <tr>
        <td nowrap="" align="center">1</td>
        <td nowrap="">shift applies to u8/s8 components</td>
    </tr>
</tbody></table>
</td>
    </tr>
    <tr>
        <td nowrap="" align="center">25 - 29</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>TEX0SHFT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">22 - 24</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>TEX0FMT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">21</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>TEX0CNT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">18 - 20</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>COL1FMT (Specular)</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">17</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>COL1CNT (Specular)</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">14 - 16</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>COL0FMT (Diffused)</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">13</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>COL0CNT (Diffused)</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">10 - 12</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>NRMFMT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">9</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>NRMCNT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">4 - 8</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>POSSHFT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">1 - 3</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>POSFMT</tt></td>
    </tr>
    <tr>
        <td nowrap="" align="center">0</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap=""><tt>POSCNT</tt></td>
    </tr>
</tbody></table>
Our example rom (triangle.dol) gave us `VAT_A = 40016007` (little endian). VAT_B and C are not relevant for now. `xxxCNT` specifies the following formats:

| value | coords                      | normals | tex coords | colors         |
|-------|-----------------------------|---------|------------|----------------|
| 0     | two (x,y)                   | three   | one (s)    | three (r,g,b)  |
| 1     | three (x,y,z)               | nine    | two (s,t)  | four (r,g,b,a) |

So in our case, VAT_A specified `POSCNT = 1`, so three coordinates. `xxxFMT` specifies the format for each of the coordinates:
| value | coords | normals | colors          |
|-------|--------|---------|-----------------|
| 0     | u8     | n/a     | 16 bit rgb565   |
| 1     | s8     | s8      | 24 bit rgb888   |
| 2     | u16    | n/a     | 32 bit rgb888x  |
| 3     | s16    | s16     | 16 bit rgba4444 |
| 4     | f32    | f32     | 24 bit rgba6666 |
| 5     | n/a    | n/a     | 32 bit rgba8888 |
| 6     | unused | unused  | unused          |
| 7     | unused | unused  | unused          |

So the coordinates were in format 3, so `s16` for us. `COLCNT` was also 1, so we have 4 colors, and `COLFMT = 5`, so `32bit rgba8888`, which ultimately makes sense with the data I saw in memory.

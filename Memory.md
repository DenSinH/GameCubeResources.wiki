### General map

Taken from [here](https://www.gc-forever.com/yagcd/chap4.html#sec4)
<table>
<tbody>
<tr>
        <td nowrap="" align="center"><b>start</b></td>
        <td nowrap="" align="center"><b>end</b></td>
        <td nowrap="" align="center"><b>size</b></td>
        <td nowrap=""><b>description</b></td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0x00000000</tt></td>
        <td nowrap="" align="center"><tt>0x017fffff</tt></td>
        <td nowrap="" align="center">24MB</td>
        <td nowrap="">Physical address of the RAM</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0x80000000</tt></td>
        <td nowrap="" align="center"><tt>0x817fffff</tt></td>
        <td nowrap="" align="center">24MB</td>
        <td nowrap="">Logical address of the RAM, cached</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xC0000000</tt></td>
        <td nowrap="" align="center"><tt>0xC17fffff</tt></td>
        <td nowrap="" align="center">24MB</td>
        <td nowrap="">Logical address of the RAM, not cached</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xc8000000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">2MB</td>
        <td nowrap="">Embedded Framebuffer (EFB)</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC000000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">Hardware registers</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC000000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">CP - Command Processor</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC001000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">PE - Pixel Engine</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC002000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">VI - Video Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC003000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">PI - Processor Interface (Interrupt Interface)</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC004000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">MI - Memory Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC005000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">AI - Audio Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC006000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">DI - DVD Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC006400</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">SI - Serial Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC006800</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">EXI - External Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC006C00</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">Streaming Interface</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xCC008000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="">GX FIFO (Graphic display lists)</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xe0000000</tt></td>
        <td nowrap="" align="center"><tt>0xe0003fff</tt></td>
        <td nowrap="" align="center">16k</td>
        <td nowrap="">L2 Cache</td>
    </tr>
    <tr>
        <td nowrap="" align="center"><tt>0xfff00000</tt></td>
        <td nowrap="" align="center">&nbsp;</td>
        <td nowrap="" align="center">1MB</td>
        <td nowrap="">IPL (mapped here at bootup)</td>
    </tr>
</tbody>
</table>

### DOL files

DOL files appear to be loaded into the gamecube's memory starting at `0x80003000`. Execution then begins at `80003100`.

### The IPL

The IPL (internal program loader) is the "BIOS" for the GameCube. BIOS does not seem to be the right term. When you legally dump an IPL from a GameCube, it is encrypted with some form of encryption. The algorithm to decrypt it is reversed by Segher Boessenkool, and a C implementation of it can be found [here](https://github.com/FIX94/Nintendont/blob/master/loader/source/ipl.c).

The IPL contains the following:
  - `0x100` bytes of header (a copyright text padded with 0's)
  - `0x720` bytes of something (?)
  - the rest is actual code for the IPL.

The code for the IPL (so starting at `0x820` into the IPL file) is loaded into `0x81300000` in the GameCube's memory. The Gekko resets to `0x100`, or to `0xfff00100` if a certain bit in a register is set. Some source said that this bit is set shortly when booting the GameCube, causing the Gekko to start running from there. I have not yet found what code goes into the region `0xfff00000 - 0xffffffff`, but that seems the be the code that loads the IPL into memory.
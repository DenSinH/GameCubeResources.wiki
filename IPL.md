The IPL (internal program loader) is the "BIOS" for the GameCube. BIOS does not seem to be the right term. When you legally dump an IPL from a GameCube, it is encrypted with some form of encryption. The algorithm to decrypt it is reversed by Segher Boessenkool, and a C implementation of it can be found [here](https://github.com/FIX94/Nintendont/blob/master/loader/source/ipl.c).

The IPL contains the following:
  - `0x100` bytes of header (a copyright text padded with 0's)
  - `0x720` bytes of something (?)
  - the rest is actual code for the IPL.

The code for the IPL (so starting at `0x820` into the IPL file) is loaded into `0x81300000` in the GameCube's memory. The Gekko resets to `0x100`, or to `0xfff00100` if a certain bit in a register is set. Some source said that this bit is set shortly when booting the GameCube, causing the Gekko to start running from there. I have not yet found what code goes into the region `0xfff00000 - 0xffffffff`, but that seems the be the code that loads the IPL into memory.
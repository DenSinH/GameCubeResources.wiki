After getting PE_DONE interrupts to work, I need to figure out how to get `GX_WaitVSync` calls to work, cause the cube now only rotates because it doesn't wait for VBlank every frame. To do this, I need to add Video Interface Display Interrupts. These work based on TV fields.

Old TVs worked with fields, and interlacing scanlines. If the image was for example 525 lines high (NTSC), 2 fields would both do 262.5 lines, where the most important timing unit is a halfline. The electron beam would sweep the screen twice, causing line 263 not to be in the middle of the frame, but rather at the bottom of the screen. YAGCD mentions 4 fields, but really only the first 2 are most important for emulation (unless you want to emulate absolutely everything). This is because apparently the 3rd and 4th fields are used for stereoscopic 3D imaging, which barely any games use. Most important for now is the math behind the timings.

I assume the DI0 register is the register that corresponds to field 1 (odd field), and DI1 is the register corresponding to the even field (field 2).
```
Visible lines per screen: 480

Lines per screen: 
    NTSC: 525; 
    PAL: 625;
Lines per field (lines per screen / 2): 
    NSTC: 262.5; 
    PAL: 312.5;

Clock: 27 / 2 MHz (not sure why /2, but this seems to be the case) ("sample rate")

GPU clock: Clock * 6 = 162MHz

CPU clock: GPU Clock * 3 = 486MHz

HLW (HalfLineWidth, configured in VI register HTR0 (0x2004)) "default value" = 0x1AD (429 decimal)
This is measured in samples, so that works out to 2 * HLW * 13.5MHz = 63.55555555us, which is what we expect.

To find the amount of CPU cycles per half line, correct for the frequency:
3 * 6 * HLW = 7722 CPU cycles per half line, or 2 * 3 * 6 * HLW = 15444 CPU cycles per full line
```

#### Calculating DI0/1 event timings

I plan on keeping track of the halfline count in flipper, and whether we are in an odd or an even field. This is basically a question of adding 1 to a counter every 3 * 6 * HLW cycles. I plan on not changing this event, and only recalculating the next time based on HLW again. Then for DI0/1 interrupts, I want to calculate the time it takes to be in the next proper halfline. The HCount would either be > or < HLW, so that I can calculate in what halfline we are supposed to be when the interrupt happens. Then the amount of cycles to the next interrupt is basically:
```
offset_for_full_field = (current_field == interrupt_field) * (halflines_per_field * 3 * 6 * HLW);
halfline_in_field = ((HCount < HLW) + 2 * (VCount % (2 * halflines_per_field)));  // VCount is measured in full lines into the frame
intr_time = offset_for_full_field + (halfline_in_field - current_halfline) * 3 * 6 * HLW;
```
Of course, disabling interrupts can remove this event, and it can also change while it is scheduled.




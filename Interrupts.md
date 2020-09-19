A lot of interrupts seem to come from external sources. First interrupts I added were DEC interrupt (jumps to `0x00000900`) and PE_DONE interrupts (external, jump to `0x00000500`). DEC interrupts were fairly straightforward: whenever DEC is written to, I store the current value for the global timer + the offset that DEC throws an interrupt on, then based on that I calculate the value on reads etc.

PE_DONE interrupts were a bit more complicated. Whenever `0x45000002` is sent to the BP registers, PE_DONE is signaled (BP register 0x45 is the PE_DONE register, where bit 1 signifies that the draw command is done.) This is used to wait for `GX_DrawDone` calls in libOGC. This BP register write then signals the pixel engine to be done, and if the proper bit is masked in the Processor Interface INTMR register, a PE_DONE interrupt is thrown. 

A problem I had was treating PI_INTSR writes as normal writes, while really, they are similar to the GBA IF register: writes clear bits. This caused bit 0 to be set (runtime error interrupt bit), and the rotating cube demo to find the wrong source. 

You might as: how do the Pixel engine and the processor interface both mask the interrupt. (I for sure did wonder about this).

Turns out, that the hardware registers seem to be a lot more closely connected to the processor interface. The PI INTSR register is not necessarily written to to clear interrupts, but rather the corresponding registers in the other hardware register regions are. So for example for PE_DONE, when the `0x45000002` command is sent to the command processor, if the interrupt is enabled in PE, it gets set there and signalled to the Processor Interface. If the interrupt is not masked out there, it is handled. Then, the interrupt handler writes to PE, and _not_ to PI. So, writing to PE_INTSR, clears the interrupt from the PI_INTSR register.

The same holds for the video interface interrupts.

I have not yet looked at other interrupt sources, but I expect they work in the same way.
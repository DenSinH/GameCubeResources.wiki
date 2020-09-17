A lot of interrupts seem to come from external sources. First interrupts I added were DEC interrupt (jumps to `0x00000900`) and PE_DONE interrupts (external, jump to `0x00000500`). DEC interrupts were fairly straightforward: whenever DEC is written to, I store the current value for the global timer + the offset that DEC throws an interrupt on, then based on that I calculate the value on reads etc.

PE_DONE interrupts were a bit more complicated. Whenever `0x45000002` is sent to the BP registers, PE_DONE is signaled (BP register 0x45 is the PE_DONE register, where bit 1 signifies that the draw command is done.) This is used to wait for `GX_DrawDone` calls in libOGC. This BP register write then signals the pixel engine to be done, and if the proper bit is masked in the Processor Interface INTMR register, a PE_DONE interrupt is thrown. 

A problem I had was treating PI_INTSR writes as normal writes, while really, they are similar to the GBA IF register: writes clear bits. This caused bit 0 to be set (runtime error interrupt bit), and the rotating cube demo to find the wrong source. 

I am still not sure how the Pixel engine and the processor interface both mask the interrupt.
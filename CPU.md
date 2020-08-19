The CPU is an adapted version of the IBM PowerPC 750CXe, named "Gekko".

### Registers
from the user manual:

> PowerPC processors have two levels of privilege—supervisor mode of operation (typically used by
the operating system) and user mode of operation (used by the application software). The
programming models incorporate 32 GPRs (32 bit), 32 FPRs (floating point, 64 bit for single/paired single/double precision), special-purpose registers (SPRs), and several miscellaneous registers. Each PowerPC microprocessor also has its own unique set of hardware
implementation-dependent (HID) registers.

Some of the GPRs have special purposes:
  - `r1` `sp` stack pointer
  - `r2` `rtoc` global pointer to `_SDA2_BASE_`
  - `r13` global pointer to `_SDA_BASE_`

![Registers diagram](https://github.com/DenSinH/GameCubeResources/blob/master/Wiki/CPU/registers.png?raw=true)

Registers with the number used in the syntax of instruction operands.

![Registers diagram](https://github.com/DenSinH/GameCubeResources/blob/master/Wiki/CPU/arch_registers.png?raw=true)

A few registers with their purpose from the user manual.

### Pipeline

![Pipeline diagram](https://github.com/DenSinH/GameCubeResources/blob/master/Wiki/CPU/pipeline.png?raw=true)

The pipeline is composed of 4 stages:
   - fetch; There is a 6 instruction length queue, so that it can keep fetching if other parts of the pipeline are stalled. It can be filled up with up to 4 instructions per fetch.
   - decode/dispatch; Happens instantly.
   - execute; Takes at most 19 cycles (for division operations)
   - complete (write back); The write back stage completes instructions _in order_, while the CPU itself can actually perform instructions out of order.

All stages seem to have queues associated with them (so do the ALU's, the FPU's etc.). 
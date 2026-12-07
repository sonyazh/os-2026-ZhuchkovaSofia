LAB 18 - Notes

Zhuchkova Sofia FAF-241

Observe: What exactly does thread_switch save and load? Why is ra the register that makes execution continue in the other thread?

thread_switch(old, new) gets two pointers: a0 = the old thread's struct context, a1 = the new thread's struct context. First it saves 14 registers of the running thread into the old context with sd: ra, sp and s0..s11 (the callee-saved registers, 8 bytes each, at offsets 0, 8, 16, ..., 104). Then it loads the same 14 registers from the new context with ld. After that the CPU has the registers of the other thread, including its own stack pointer sp.

Only the callee-saved registers are needed, because thread_switch is called like a normal C function. The compiler already assumes that a function call may change all the other registers (a0-a7, t0-t6), so the caller saves what it needs before the call. The registers that a function must give back unchanged (s0..s11, sp) and the return address ra are the only ones that have to be saved and restored by hand.

ra is the "return address": the last instruction, ret, jumps to the address stored in ra. Since ra was just loaded from the NEW thread's context, ret does not go back to the thread that called thread_switch, but into the new thread. For a thread that was switched out earlier, ra holds the place right after its own call to thread_switch in thread_schedule, so it continues exactly where it stopped. For a brand new thread, thread_create put the address of its function in ctx.ra (and the top of its own stack in ctx.sp), so the first switch "returns" into the function and starts it on its own stack.

Result: uthread runs, thread_a, thread_b and thread_c take turns (c, a, b, c, a, b ...) counting to 99, and then the program ends with "thread_schedule: no runnable threads", because all threads are FREE.

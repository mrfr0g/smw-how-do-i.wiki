# What causes this?

I haven't been able to find a clear table of errors that Lunar Magic's emulator throws, but from experience 1020 generally means its found a loop that it can't escape.

## Instruction loop

In this example the instruction set is looping without escape because the value being compared against will always branch back to `.loop`. This is effectively the same as `while(true) {...}`

```asm
main:
  BRA .loop
  RTL
.loop:
  LDA #$01
  CMP #$01
  BEQ .loop
  RTL
```

It is easy to forget that the code you're writing exists as part of a loop already, the main game loop. `main:` is called once per frame, so you should structure your code in a way that you don't need to "manually" loop like this unless the loop has a clear end.
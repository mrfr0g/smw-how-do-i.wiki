# What's happening?

This error is caused by the program trying to jump to a branch that is too "far away", i.e., the distance between the branch call and the code is too far. At the time of writing, I think the maximum distance is 128 lines but I'm not sure.

This is a consequence of growing complexity in your program, and the best way to resolve this is to split up your program into logical chunks. However it is possible to reorganize your branches so that the called branch is closer to where its being called.

## How to solve: reorganization

Depending on the flow of your program, you might be able to move the branch closer to its execution, like:

```asm
main: 
  LDA $99
  CMP #$01
  BEQ .something_important
.other_branch:
  ...
.another_branch:
  ...
.something_important
```

```asm
main: 
  LDA $99
  CMP #$01
  BEQ .something_important
.something_important:
.other_branch:
  ...
.another_branch:
  ...
```

## How to solve: subroutines

Subroutines don't appear to be calculated as part of branch distance. My assumption is this is due to the special handling of subroutines, since they don't branch they "jump" to the new memory address. [Docs](https://github.com/Ersanio/snes-assembly-book/blob/master/docs/programming/subroutine.md)

```asm
main: 
  LDA $99
  CMP #$01
  BEQ .something_important
.other_branch:
  ...
.another_branch:
  ...
.something_important:
  JSR Something_importantCode
```

## How to solve: shared subroutines

If the code is something that should be reused across multiple parts of your program, you might consider using a shared subroutine instead. This is a feature of UberASM that lets you define a subroutine in the "routines" folder, and call it from any program using `%UberRoutine(name)` where "name" is the name of the file.

These files use a special syntax which replaces the `?` character with the name of the routine at compile time. Here is an example:

**routines/CoolThing.asm**
```asm
?main:
  LDA $99 ; Load the value of $7E0099 into the A accumulator
  STA $AC ; Store the value into $7E00AC
  BRA ?.next_step
  RTL
?.next_step:
  LDA $AC
  INC
  STA $AC ; Load the value from AC and increment it by one
```

In the above example the `?` character would be replaced with `CoolThing` to ensure uniqueness. 
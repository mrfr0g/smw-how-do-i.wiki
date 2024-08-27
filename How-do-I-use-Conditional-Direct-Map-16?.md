# What is Conditional Direct Map16?

Conditional Direct Map16 is a feature of Lunar Magic that allows you to render a Map16 block based on the value in the memory range `$7FC060-$7FC06F`. This rendering occurs at level load time, meaning that even if the condition changes during gameplay, the tile won't update until Mario re-enters the level. A classic use-case is the switch tile: at the end of a Switch Palace level, Mario triggers a large switch, which sets a value in the `$7FC060-$7FC06F` memory range to `1`. The next time Mario enters a level containing a switch block, the block is rendered as solid instead of transparent.

There are two modes for Conditional Direct Map16:

1. **Hidden Until Set**
2. **Always Show Objects with 0x100 Added to Tiles if Flag is Enabled**

## Hidden Until Set

This is the default mode, used unless "Always Show Objects" is selected. In this mode, the Map16 block will remain hidden (unrendered) until the flag is set. On level load, the game checks the value in memory to determine whether to render the block.

## Always Show Objects with 0x100 Added to Tiles if Flag is Enabled

In this mode, the tile renders normally unless the memory value is set. If the value is set, the game adds `0x100` to the tile's ID during level load. For example, if you're using block `2A` (a coin block), and the memory value isn't set, the Cement Block renders as usual. If the memory value is set, the game renders block `12A` (an unbreakable turn block with a feather).

## What Value Enables the Game?

Any non-zero value in the memory range will be considered enabled.

## How do I set the value in memory using ASM?

This will enable the flag:

    LDA #$01     ; Load the value of 1 into A
    STA $7FC060  ; Set the value of A(1) into memory at the $7FC060 address

When to enable the flag, and under what conditions are up to you. For example, let's say you want to enable the flag after Mario collects 50 coins:

_Assuming UberASM_

```
init:
    LDA #$00    ; Load the value of 0 into A
    STA $7FC060 ; Set the value of A(0) into memory, at the $7FC060 address
    RTL

main:
    LDA $7E0DBF ; This memory address stores the amount of coins Mario has, load that value into A
    CMP #$50    ; Compare A to the value of 50
    BNE .return ; If not 50, goto .return
    LDA #$01    ; If 50, load the value of 1 into A
    STA $7FC060 ;  store the value of A(1) into memory, at the $7FC060 address
    RTL         ;  Return from the subroutine

.return
    RTL         ; Return from the subroute
```

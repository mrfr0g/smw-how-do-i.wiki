# What is it?

`FindVanillaSprite` is a shared routine provided by UberASM. It's unclear whether the authors of UberASM wrote it themselves or forked it from another library. `FindVanillaSprite` searches for a vanilla sprite in the occupied sprite slots by its sprite number (e.g., `0E` for Brown "used" blocks).

## How do I use it?

`FindVanillaSprite` expects two inputs: the sprite slot to begin searching at, and the sprite number. To provide these inputs, load the sprite slot offset number into the X register. Then, load the sprite number into the A register and store it in memory at `$00`. Finally, call the routine.

```asm
LDX #$0C                        ; Begin at the last slot and search backward
LDA #$0E                        ; Load the brown "used" block sprite number
STA $00                         ; Store it in memory at the address the routine will use for comparison
%UberRoutine(FindVanillaSprite) ; Call the routine
```

If the sprite is found, FindVanillaSprite will output the slot that the sprite occupies and store it in X. If the sprite is not found, the carry bit will be set.

```asm
%UberRoutine(FindVanillaSprite) ; Call the routine
BCS .no_sprite_found            ; Branch to logic to handle the sprite not being found

; Perform logic based on the sprite's known slot, such as changing its Y position
; (this is just an example; you can do anything you want with it)

LDA $00D8,x  ; Load the sprite's current Y pixel position (low byte)
ADC #$04     ; Add 4 pixels
STA $00D8,x  ; Store it back
```

**Note:** The use of `,x` in the `LDA` and `STA` instructions. The sprite slot acts as a memory address offset, which combines with the base address (`$00D8`) to describe the full address in memory. In other words, if the brown "used" block occupies the 4th slot, you would add `#$03` (0-indexed) to `$00D8` to retrieve or modify its data.
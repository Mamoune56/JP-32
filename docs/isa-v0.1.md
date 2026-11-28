# JP-32 ISA v0.1 (draft)

## Predicate field (every instruction, bits [31:28])
- bit 3: enable (0 = always run, ignore the rest)
- bit 2: invert (run when the flag is 0)
- bits 1:0: select p0..p3

## Opcode
- 6 bits at [27:22]

## Formats
R: pred4 | op6 | rd4 | rs1 4 | rs2 4 | func5 | reserved5 (must be 0)
I: pred4 | op6 | rd4 | rs1 4 | imm14
U: pred4 | op6 | rd4 | imm18
B: pred4 | op6 | offset22 (counted in instructions)

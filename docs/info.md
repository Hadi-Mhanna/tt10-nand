

## How it works

A NAND gate takes two inputs, A and B, and produces one output, Y.

The NAND gate performs an AND operation on the two inputs and then inverts the result.

The Boolean expression is:

Y = ~(A & B)

The output Y is HIGH (1) whenever at least one of the inputs is LOW (0). The output is LOW (0) only when both inputs are HIGH (1).

The inputs A and B are connected to ui_in[0] and ui_in[1], respectively. The output Y is connected to uo_out[0].

## How to test

The NAND gate is tested using a Cocotb testbench.

The testbench applies all four possible combinations of inputs A and B and checks whether the output matches the expected NAND gate truth table.

| A | B | Expected Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

If all four tests pass, the NAND gate is functioning correctly.

## External hardware

No external hardware is required.

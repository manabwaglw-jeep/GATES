# GATES

Proteus logic gate circuit simulation (`gates.DSN`) implementing an **XOR gate** using `NOT`, `AND`, and `OR` gates.

## Circuit Diagram

![XOR Gate Circuit Schematic](xor_gate.png)

## How It Works

The circuit builds an **XOR** function from basic logic gates:

$$Y = (\overline{A} \cdot B) + (A \cdot \overline{B}) = A \oplus B$$

- **Inputs:** Two logic toggle inputs (`A` and `B`)
- **Logic stages:**
  - Two `NOT` gates and two `AND` gates (`AND`, `U4`) compute $\overline{A} \cdot B$ and $A \cdot \overline{B}$
  - `U5` (`OR`) combines both terms
- **Output:** Drives `D2` (`LED-BIRG`) through current-limiting resistor `R1` (`220` Ω) to ground

## Truth Table

| A | B | Output LED (`D2`) |
|---|---|-------------------|
| 0 | 0 | OFF (0) |
| 0 | 1 | ON (1) |
| 1 | 0 | ON (1) |
| 1 | 1 | OFF (0) |

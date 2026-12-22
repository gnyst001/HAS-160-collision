# A Collision for 61-Step HAS-160

We have found a collision for **HAS-160 reduced to 61 steps**. Two distinct 192-byte messages, starting from the standard HAS-160 initial value, produce the same full 160-bit output. Their digests also remain equal after standard HAS-160 length padding.

Each compression in this reduced-step variant executes steps **1–61** (0-indexed **0–60**), including the common prefix block and the padding block. The standard HAS-160 message schedule, round constants, shift amounts, Boolean functions, and five-word modular feed-forward (TTAS.KO-12.0011/R2) are retained unchanged.

The two colliding messages share a common first block, `M0`, and differ in the second and third blocks, `(M1, M2)` and `(M1', M2')`:

```text
CV0  = C61(IV,  M0)
CV1  = C61(CV0, M1),   CV1' = C61(CV0, M1')   with M1 != M1', CV1 != CV1'
hash = C61(CV1, M2)  = C61(CV1', M2')          with M2 != M2'
```

The table below gives the standard IV, the message blocks, the intermediate chaining values, and the common 160-bit output. Red hexadecimal digits identify differences between `M1` and `M1'`, `CV1` and `CV1'`, and `M2` and `M2'`. The `hash` row is the three-block feed-forward output before padding; the common padded digest is shown below the table.

![A colliding message pair for 61-step HAS-160](collision_table.png)

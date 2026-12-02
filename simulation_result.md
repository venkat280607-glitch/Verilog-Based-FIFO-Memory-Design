# Simulation and Verification

## Test Scenarios

1. Reset Operation
2. FIFO Write Operation
3. FIFO Read Operation
4. Empty Flag Verification
5. Full Flag Verification

## Expected Results

| Operation | Expected Behavior |
|---|---|
| Reset | FIFO becomes empty |
| Write | Data stored in memory |
| Read | Data retrieved in FIFO order |
| Empty | High when count is zero |
| Full | High when count reaches 16 |

## Verification Status

Testbench created successfully.

Simulation execution is pending.

## Conclusion

The 16x8 Synchronous FIFO design
is implemented using Verilog HDL.

# Digital Combination Lock (CS330) - Logisim Evolution

Open `Digital_Combination_Lock.circ`; the main circuit is `Main_Lock`.

## Operating it
1. **Load the code:** set `CODE1/2/3_SWITCHES` (decimal 0-9), then toggle `LOAD_CODE` 0->1->0. The code lives in three 4-bit rising-edge registers and only changes on the next LOAD_CODE.
2. **Enter digits:** set `INPUT_DIGIT`, then toggle `ENTER` 0->1->0 (one rising edge = one submission).
3. **Reset:** toggle `RESET` 0->1->0. It clears the FSM and attempt counter asynchronously (does not clear the stored code).
4. Outputs: `UNLOCKED_LED` (green LED) and `LOCKED_OUT_LED` (red LED).

## Design
- `Code_Storage`: 3 x 4-bit registers, LOAD_CODE is the clock of all three.
- `Code_Comparator`: 4-bit mux picks CODE1/2/3 by POSITION, 4-bit comparator checks equality. MATCH is also forced to 0 for digits 10-15 and for POSITION 11.
- `Lock_FSM`: 3-bit STATE register (000 DIGIT1, 001 DIGIT2, 010 DIGIT3, 011 UNLOCKED, 100 LOCKED_OUT), clocked by ENTER, async-cleared by RESET. POSITION = STATE[1:0].
- `Attempt_Counter`: 2-bit counter of wrong entries, clocked by ENTER, cleared only by RESET; correct digits do not clear it. Freezes once locked out or unlocked.
- `Main_Lock`: wires everything with labeled tunnels.

## Differences from the written interface (extra pins)
- `Lock_FSM` has extra inputs `LOCKOUT` (blocks the unlock transition) and `LOCKOUT_NEXT`.
- `Attempt_Counter` has extra input `UNLOCKED` (freeze) and extra output `LOCKOUT_NEXT` ("this ENTER makes the 3rd wrong entry"), so the FSM enters LOCKED_OUT on the same ENTER edge.
- Button debouncing is done by using ENTER/LOAD_CODE directly as clock edges; a held button cannot submit twice. Real-hardware contact bounce is not modelled.

## Verification actually performed
Using the real Logisim Evolution 3.9.0 simulation engine (headless Java harness), `test_vectors.txt` (270 rows) was applied to `Main_Lock` with code 2-5-8: 540 output checks, 0 failures. Cases: unlock; wrong digit 1/2/3; 2 wrong + right + wrong -> lockout; exactly 3 wrong; entries ignored after lockout/unlock; reset from both states and counter clearing; switches changed without LOAD_CODE; digits 10-15 invalid (including code 12-5-8); held ENTER; ENTER while RESET held. The file also loads without errors in 5.0.0, but the simulation run was only done on 3.9.0. I did not use the Logisim GUI, so visual layout is unchecked.

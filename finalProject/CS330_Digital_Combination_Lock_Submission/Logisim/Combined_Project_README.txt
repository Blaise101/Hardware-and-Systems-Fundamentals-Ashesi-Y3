# Combined Digital Hardware Project

This single Logisim Evolution project contains the combination-lock work and the additional circuits from the partner's ZIP.

## Main circuit
Open `Combined_Digital_Combination_Lock.circ` and select `Main_Lock` as the main circuit.

`Main_Lock` is our complete digital combination-lock implementation:
- `Code_Storage`
- `Code_Comparator`
- `Lock_FSM`
- `Attempt_Counter`

The stored code is loaded separately from the Enter-Digit button. The attempt counter is designed to count incorrect digit submissions and clear only on Reset.

## Partner's combination-lock circuits retained
- `NextState`
- `AttemptCounter`
- `LockFSM`
- `TestBench`

The partner's `TestBench` remains available for comparison and testing; it accepts Code1, Code2, and Code3 as external inputs.

## Partner's other circuits retained
- `Binary_to_Gray`
- `Gray_to_Binary`
- `BCD_to_7_segment`
- `BCD_Display`
- `Bank`
- `Activator`
- `Product`
- `Dispenser`
- `Vending`
- `Main`

All 19 circuit definitions are in the same editable project. `Main_Lock` is selected as the startup/main circuit; the other circuits remain available in the circuit navigation panel.

Note: The project has been structurally merged and its XML/subcircuit references checked. It has not been independently run through Logisim Evolution simulation in this environment, so please open it and run the test cases before submitting.

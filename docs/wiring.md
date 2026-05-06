# mini4 wiring

This wiring matches the current ZMK config for `mini4_left` and `mini4_right`.

Use the same wiring on both halves.

## Safety rules

- Do not connect switch matrix wires to `RAW`, `VCC`, `B+`, `B-`, or `GND`.
- Do not connect LiPo battery wires until USB firmware flashing and switch testing are done.
- Only use a single-cell 3.7 V rechargeable LiPo battery with nice!nano.
- Battery red wire goes to `B+`; battery black wire goes to `B-`.
- If using a JST connector or power switch PCB, verify polarity with a multimeter before plugging in the battery.
- Never short `B+`/`RAW`/`VCC` to `GND`.

## Firmware pin map

| Function | ZMK pin | nRF52840 GPIO | Common nice!nano/Pro Micro label |
| --- | --- | --- | --- |
| row0 | `&pro_micro 1` | `P0.06` | `D1` |
| row1 | `&pro_micro 0` | `P0.08` | `D0` |
| col0 | `&pro_micro 2` | `P0.17` | `D2` |
| col1 | `&pro_micro 3` | `P0.20` | `D3` |
| left encoder A | `&pro_micro 4` | `P0.22` | `D4` |
| left encoder B | `&pro_micro 5` | `P0.24` | `D5` |

## Electrical schematic, one half

Diode direction is `COL2ROW`.

The diode cathode side is the side with the stripe.

```text
                 col0 / D2 / P0.17        col1 / D3 / P0.20
                        |                         |
                        |                         |
row0 / D1 / P0.06 --K D0 A-- SW0 --+  --K D1 A-- SW1 --+
                                    |                    |
                                    +--------------------+  row0 bus

row1 / D0 / P0.08 --K D2 A-- SW2 --+  --K D3 A-- SW3 --+
                                    |                    |
                                    +--------------------+  row1 bus

col0 connects to the SW0/SW2 column-side switch legs.
col1 connects to the SW1/SW3 column-side switch legs.
```

Equivalent per-switch wiring:

```text
column pin -> switch -> diode A/anode -> diode K/cathode stripe -> row pin
```

## Physical wiring, left half

```text
nice!nano v2 left

D1 / P0.06 / row0  ------------------- diode stripe of L_SW0 and L_SW1
D0 / P0.08 / row1  ------------------- diode stripe of L_SW2 and L_SW3
D2 / P0.17 / col0  ------------------- one switch leg of L_SW0 and L_SW2
D3 / P0.20 / col1  ------------------- one switch leg of L_SW1 and L_SW3
D4 / P0.22 / encoder A --------------- EC11 A
D5 / P0.24 / encoder B --------------- EC11 B
GND ----------------------------------- EC11 C/common

L_SW0 other leg -> diode anode -> diode stripe -> row0
L_SW1 other leg -> diode anode -> diode stripe -> row0
L_SW2 other leg -> diode anode -> diode stripe -> row1
L_SW3 other leg -> diode anode -> diode stripe -> row1
```

Logical key positions:

```text
L_SW0 L_SW1 | R_SW0 R_SW1
L_SW2 L_SW3 | R_SW2 R_SW3
```

Left key outputs:

```text
Q W
A S
```

Left encoder rotation:

```text
clockwise: volume up
counter-clockwise: volume down
```

## Physical wiring, right half

Wire the right half switch matrix exactly the same as the left half. Do not add an encoder to the right half for this firmware. The firmware applies `col-offset = <2>` to place it on the right side.

```text
nice!nano v2 right

D1 / P0.06 / row0  ------------------- diode stripe of R_SW0 and R_SW1
D0 / P0.08 / row1  ------------------- diode stripe of R_SW2 and R_SW3
D2 / P0.17 / col0  ------------------- one switch leg of R_SW0 and R_SW2
D3 / P0.20 / col1  ------------------- one switch leg of R_SW1 and R_SW3

R_SW0 other leg -> diode anode -> diode stripe -> row0
R_SW1 other leg -> diode anode -> diode stripe -> row0
R_SW2 other leg -> diode anode -> diode stripe -> row1
R_SW3 other leg -> diode anode -> diode stripe -> row1
```

Right key outputs:

```text
E R
D F
```

## Power wiring

For the first test, use USB only.

After firmware and switch matrix tests pass, add one LiPo battery per half.

```text
LiPo red wire    -> nice!nano B+
LiPo black wire  -> nice!nano B-
```

Recommended with a power switch:

```text
LiPo red wire    -> switch input
switch output    -> nice!nano B+
LiPo black wire  -> nice!nano B-
```

Keep the switch on the battery positive side only. Do not switch matrix GPIO lines.

## Pre-power checklist

Before plugging USB or battery in, check with a multimeter:

- `B+` is not shorted to `B-`.
- `RAW` is not shorted to `GND`.
- `VCC` is not shorted to `GND`.
- No matrix pin is shorted to `B+`, `RAW`, or `VCC`.
- Each key only connects one row to one column when pressed.
- Diode stripe sides are connected to row pins.

## Test order

1. Flash firmware over USB with no battery connected.
2. Test each half over USB or BLE with tweezers/switches.
3. Confirm each key produces the expected output.
4. Disconnect USB.
5. Verify battery polarity again.
6. Connect the LiPo battery.

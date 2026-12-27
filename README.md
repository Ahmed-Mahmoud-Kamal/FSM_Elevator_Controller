# FSM Elevator Controller

A VHDL controller for a 10-floor elevator, built as a digital design lab project. It stores several floor requests at once and finishes those in its current direction before turning around.

Built by [Ahmed Mahmoud Kamal](https://github.com/Ahmed-Mahmoud-Kamal) and [A-Elbana](https://github.com/A-Elbana). The project is also in [A-Elbana's repository](https://github.com/A-Elbana/FSM_Elevator_Controller).

## How it works

The controller has three main parts:

- **Request resolver:** stores the requested floors and picks the next one. It chooses the nearest request in the current direction. If there are none, it chooses the nearest remaining request.
- **Unit control:** a state machine that moves the elevator and opens the door.
- **Timer:** allows one step every 2 seconds, so the elevator takes 2 seconds per floor.

```mermaid
stateDiagram-v2
    [*] --> STOP
    STOP --> UP: target is above
    STOP --> DOWN: target is below
    UP --> STOP: arriving at target
    DOWN --> STOP: arriving at target
```

The door is open only in `STOP`, so it is never open while the elevator is moving.

## Inputs and outputs

| Signal | Direction | Purpose |
|---|---|---|
| `clk` | in | Clock |
| `RESET_N` | in | Reset, active low |
| `sw3`–`sw0` | in | Requested floor in binary, 0 to 9 |
| `confirm_input` | in | Adds the selected floor to the requests, active low |
| `mv_up`, `mv_dn` | out | Elevator is moving up or down |
| `door_open` | out | Door is open |
| `HEX0` | out | Current floor |
| `HEX3` | out | Floor selected on the switches |
| `HEX4` | out | Target floor |

The `num_of_floors` generic sets the number of floors, with a default of 10.

## Simulate it

You need ModelSim. Open it in the project folder and run these commands in its console:

```tcl
vlib work
vcom ssd.vhdl elevator_ctrl.vhdl
do elevator_ctrl_tb.do
```

The script compiles the testbench, opens the waveform and runs the simulation. The testbench adds requests while the elevator is moving, and the elevator stops at the floors in this order:

**4 → 5 → 6 → 8 → 2 → 0 → 4**

It serves every request on the way up to floor 8 before turning around for floors 2 and 0. The testbench doesn't check results automatically, so use the waveform to confirm them.

## Run it on an FPGA

The code uses a very small `CLK_FREQ` to keep simulations short. For a board with a 50 MHz clock, change this line in `elevator_ctrl.vhdl` before synthesis:

```vhdl
constant CLK_FREQ : integer := 50000000;
```

Pin assignments are not included.

## Known limitations

- Reset clears the requests and stops the elevator, but keeps the current floor.
- Switch values above 9 are not checked, so use only 0 to 9.

## Project files

| Path | Contents |
|---|---|
| `elevator_ctrl.vhdl` | Elevator controller |
| `ssd.vhdl` | Seven-segment display decoder |
| `elevator_ctrl_tb.vhdl` | Testbench |
| `elevator_ctrl_tb.do` | ModelSim script |
| `Requirement.pdf` | Lab brief |
| `Lab5/` | Smaller VHDL exercises from the lab |

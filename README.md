# Automatic Bottle Filling and Batch Control – Siemens PLC

## Overview

This project implements an automatic bottle-filling and batch-control sequence using Siemens TIA Portal and Ladder Logic.

The system transports bottles to a filling station, stops each bottle at the correct position, applies a stationary delay, fills the bottle for a defined time, counts successfully filled bottles, and automatically stops the process when a batch of five bottles has been completed.

The project also includes operator Start/Stop control, status indications, positive-edge detection, batch reset logic, and interrupted-fill protection.

An important part of the project was commissioning-style testing. During testing, an interrupted filling sequence was identified as a potential source of bottle overfilling. Additional logic was therefore implemented to prevent an interrupted bottle from automatically restarting its filling cycle.

The complete sequence was tested using Siemens PLCSIM.

---

## System Functions

The PLC program performs the following functions:

* Detects bottles entering the process.
* Starts the automatic batch from a momentary Start push button.
* Uses positive-edge detection to generate a one-scan Start command.
* Latches automatic operation so the operator does not need to hold Start.
* Transports bottles using the conveyor.
* Detects a bottle reaching the filling position.
* Stops the conveyor when a new bottle arrives at the filling station.
* Holds the bottle stationary for 1 second before filling.
* Opens the filling valve for 4 seconds.
* Closes the filling valve after the filling period is completed.
* Restarts the conveyor after successful filling.
* Counts only successfully filled bottles.
* Completes the batch automatically after five bottles.
* Prevents automatic restart after batch completion.
* Requires an operator Reset before another completed batch can begin.
* Stops the conveyor and closes the filling valve immediately when Stop is pressed.
* Prevents interrupted fills from being counted.
* Detects an interrupted filling operation.
* Prevents an interrupted bottle from automatically restarting its fill.
* Requires the interrupted bottle to be removed before automatic operation can restart.
* Provides Ready, Running, Filling, Stop, and Batch Complete indications.

---

## Software and Platform

* Siemens TIA Portal V19
* Ladder Logic (LAD)
* Siemens PLCSIM
* IEC TON timers
* IEC CTU counter
* SR memory instructions
* Positive-edge detection

---

## PLC Inputs

| Address  | Tag                       | Data Type | Description                                      |
| -------- | ------------------------- | --------- | ------------------------------------------------ |
| `%I10.0` | `Start_PB`                | Bool      | Starts the automatic bottle-filling batch        |
| `%I10.1` | `Stop_PB`                 | Bool      | Stops automatic operation                        |
| `%I10.2` | `Reset_PB`                | Bool      | Resets a completed batch                         |
| `%I10.3` | `Bottle_Entry_Sensor`     | Bool      | Detects a bottle available at the conveyor entry |
| `%I10.4` | `Filling_Position_Sensor` | Bool      | Detects a bottle at the filling station          |

---

## PLC Outputs

| Address | Tag                   | Data Type | Description                                            |
| ------- | --------------------- | --------- | ------------------------------------------------------ |
| `%Q4.0` | `Conveyor_Motor`      | Bool      | Controls the conveyor motor                            |
| `%Q4.1` | `Filling_Valve`       | Bool      | Controls bottle filling                                |
| `%Q4.2` | `Ready_Lamp`          | Bool      | Indicates that the system is available for a new batch |
| `%Q4.3` | `Running_Lamp`        | Bool      | Indicates conveyor operation                           |
| `%Q4.4` | `Filling_Lamp`        | Bool      | Indicates that a bottle is currently being filled      |
| `%Q4.5` | `Stop_Lamp`           | Bool      | Indicates that the Stop push button is active          |
| `%Q4.6` | `Batch_Complete_Lamp` | Bool      | Indicates completion of the five-bottle batch          |

---

## Internal Memory

| Address | Tag                    | Data Type | Function                                                                |
| ------- | ---------------------- | --------- | ----------------------------------------------------------------------- |
| `%M0.0` | `Automatic_Running`    | Bool      | Indicates that the automatic batch sequence is active                   |
| `%M0.1` | `Conveyor_Running`     | Bool      | Stores the internal conveyor-running state                              |
| `%M0.2` | `Bottle_Waiting`       | Bool      | Indicates that a bottle is stationary before filling                    |
| `%M0.3` | `Filling_In_Progress`  | Bool      | Indicates an active filling operation                                   |
| `%M0.4` | `Batch_Completed`      | Bool      | Stores the completed-batch state                                        |
| `%M0.5` | `Start_Pulse`          | Bool      | One-scan pulse generated from the Start push button                     |
| `%M0.6` | `Start_Edge_Memory`    | Bool      | Memory used for Start positive-edge detection                           |
| `%M0.7` | `Filling_output`       | Bool      | Filling timer completion signal                                         |
| `%M1.0` | `stationary_output`    | Bool      | Stationary timer completion signal                                      |
| `%M1.1` | `Bottle_Arrival_Pulse` | Bool      | One-scan pulse generated when a new bottle reaches the filling position |
| `%M1.2` | `Bottle_Edge_Memory`   | Bool      | Memory used for bottle-arrival edge detection                           |
| `%M1.3` | `Fill_Interrupted`     | Bool      | Stores an interrupted-fill condition                                    |

---

## Timers and Counter

### Stationary Timer

An IEC TON timer provides the required stationary delay before filling.

Preset time:

`T#1s`

The timer operates while `Bottle_Waiting` is active.

### Filling Timer

An IEC TON timer controls the bottle filling duration.

Preset time:

`T#4s`

The timer operates while the filling valve is open.

### Bottle Counter

An IEC CTU counter records successfully completed bottle fills.

Preset value:

`5 bottles`

A bottle is counted only when the complete 4-second filling period has finished.

---

## Operating Sequence

1. A bottle becomes available at the conveyor entry.
2. The Ready lamp indicates that the machine is available.
3. The operator presses the Start push button.
4. Positive-edge detection generates a one-scan `Start_Pulse`.
5. `Automatic_Running` is latched.
6. The conveyor starts transporting the bottle.
7. The bottle reaches the filling-position sensor.
8. A one-scan `Bottle_Arrival_Pulse` is generated.
9. The conveyor stops.
10. `Bottle_Waiting` becomes active.
11. The bottle remains stationary for 1 second.
12. The stationary timer completes.
13. `Bottle_Waiting` is cleared.
14. `Filling_In_Progress` becomes active.
15. The filling valve opens.
16. The bottle is filled for 4 seconds.
17. The filling timer completes.
18. The filling valve closes.
19. The successfully filled bottle is counted.
20. The conveyor restarts and transports the filled bottle away.
21. The sequence repeats for the next bottle.
22. When the counter reaches five bottles, `Batch_Completed` becomes active.
23. Automatic operation stops.
24. The conveyor remains stopped.
25. The filling valve remains closed.
26. The Batch Complete lamp remains ON.
27. Start commands are blocked until the operator resets the completed batch.
28. After Reset, the counter returns to zero and a new batch can be started.

---

## PLC Program Structure

### Network 1 – Start Pulse Generation

Detects the positive edge of `Start_PB` and generates a one-scan `Start_Pulse`.

This prevents a continuously held Start push button from repeatedly generating new start commands.

### Network 2 – Automatic Running Control

Controls the latched `Automatic_Running` state.

Automatic operation can begin only when:

* a valid Start pulse is received,
* Stop is not active,
* the previous batch is not completed, and
* no interrupted-fill condition is active.

Stop or Batch Completed terminates automatic operation.

### Network 3 – Bottle Arrival Pulse Detection

Detects the transition of `Filling_Position_Sensor` from FALSE to TRUE and generates a one-scan `Bottle_Arrival_Pulse`.

This ensures that a bottle is detected only once even if it remains in front of the filling-position sensor during the waiting and filling stages.

### Network 4 – Conveyor Sequence Control

Controls the internal `Conveyor_Running` state.

The conveyor operates during automatic bottle transport and stops when:

* Stop is pressed,
* the batch is completed,
* a new bottle reaches the filling position,
* a bottle is in the stationary waiting stage, or
* filling is in progress.

After filling finishes, the conveyor is allowed to transport the filled bottle away.

### Network 5 – Conveyor Motor Output

The physical `Conveyor_Motor` output follows the internal `Conveyor_Running` state.

This separates the control state from the physical output.

### Network 6 – Bottle Waiting State Control

Latches `Bottle_Waiting` when a new bottle arrives at the filling station during automatic operation.

The waiting state remains active until:

* the stationary timer finishes, or
* Stop is pressed.

### Network 7 – Interrupted Fill Detection

Detects when Stop is pressed while `Filling_In_Progress` is active.

The resulting `Fill_Interrupted` state remains latched while the interrupted bottle remains at the filling station.

Automatic restart is blocked until the bottle has been removed and the filling-position sensor returns to FALSE.

### Network 8 – Bottle Stationary Delay Timer

Provides the required 1-second stationary period before filling begins.

The timer operates only while `Bottle_Waiting` is active.

### Network 9 – Filling Sequence Control

Controls `Filling_In_Progress` and the filling valve.

Filling begins after the stationary delay has completed and automatic operation remains active.

Filling ends when:

* the 4-second filling period is completed,
* Stop is pressed, or
* the batch is completed.

### Network 10 – Bottle Filling Timer

Times the required 4-second filling period.

Its completion signal represents a successfully completed fill and is used by the bottle counter.

### Network 11 – Completed Bottle Counter

Counts one bottle each time a full filling period is successfully completed.

Interrupted fills are not counted.

The counter preset value is five bottles.

The counter can only be reset after the batch has completed and the operator presses Reset.

### Network 12 – Batch Completion Control

Latches `Batch_Completed` when the bottle counter reaches five.

The completed state remains active until the operator presses Reset.

### Network 13 – Batch Complete Indication

The Batch Complete lamp follows the `Batch_Completed` state.

### Network 14 – Ready Indication

The Ready lamp indicates that:

* automatic operation is not active,
* a bottle is available at the entry,
* the conveyor is stopped,
* no bottle is waiting,
* filling is not active,
* the previous batch is not completed, and
* Stop is not active.

### Network 15 – Conveyor Running Indication

The Running lamp follows the internal `Conveyor_Running` state.

### Network 16 – Bottle Filling Indication

The Filling lamp follows `Filling_In_Progress`.

### Network 17 – Stop Push Button Indication

The Stop lamp turns ON while `Stop_PB` is active.

This indication represents the operator Stop command and is not intended as a general machine-stopped indication.

---

## Interrupted Fill Protection

During commissioning, an important process-recovery condition was identified.

In the initial sequence, pressing Stop during filling correctly:

* closed the filling valve,
* cancelled the filling timer,
* stopped automatic operation, and
* prevented the interrupted bottle from being counted.

However, when automatic operation was restarted with the partially filled bottle still at the filling station, the machine could begin a new complete filling cycle for the same bottle.

This could result in an overfilled bottle.

### Corrective Action

A latched internal state named `Fill_Interrupted` was introduced.

The state becomes active when:

* `Stop_PB` is pressed while
* `Filling_In_Progress` is active.

When `Fill_Interrupted` is active:

* a new automatic Start command is blocked,
* the interrupted bottle must be removed from the filling station, and
* the filling-position sensor must return to FALSE before automatic operation can restart.

This ensures that partially filled bottles cannot automatically enter another full filling cycle.

---

## PLC Scan Order Consideration

During implementation of the interrupted-fill protection, PLC network execution order became important.

Originally, the filling-control network reset `Filling_In_Progress` before the interrupted-fill network evaluated the Stop condition.

Because PLC networks execute sequentially, by the time the interruption logic was evaluated, `Filling_In_Progress` had already become FALSE.

The interrupted-fill detection network was therefore placed before the filling-control network.

This allows the PLC to first record:

`Stop pressed while filling`

before the filling state is cleared.

This commissioning issue demonstrates the importance of PLC scan-cycle and network-execution order when designing sequence logic.

---

## Functional Testing

The program was tested using Siemens PLCSIM.

The following operating conditions were verified:

| Test | Condition                                     | Expected Result                                                          | Result |
| ---- | --------------------------------------------- | ------------------------------------------------------------------------ | ------ |
| 1    | PLC startup                                   | Conveyor OFF, valve closed, counter at 0                                 | PASS   |
| 2    | Valid Start command                           | Automatic operation latches and conveyor starts                          | PASS   |
| 3    | Bottle reaches filling position               | Conveyor stops and waiting state activates                               | PASS   |
| 4    | Stationary delay completes                    | Filling sequence begins after 1 second                                   | PASS   |
| 5    | Full filling period completes                 | Valve closes after 4 seconds and bottle is counted                       | PASS   |
| 6    | Five bottles completed                        | Batch completes and machine stops                                        | PASS   |
| 7    | Start pressed while Batch Completed is active | New batch does not start                                                 | PASS   |
| 8    | Reset after completed batch                   | Counter returns to 0 and Batch Completed clears                          | PASS   |
| 9    | Reset pressed during incomplete batch         | Bottle count remains unchanged                                           | PASS   |
| 10   | Stop during conveyor transport                | Conveyor stops immediately                                               | PASS   |
| 11   | Stop during stationary waiting                | Waiting sequence is cancelled                                            | PASS   |
| 12   | Stop during filling                           | Valve closes immediately and bottle is not counted                       | PASS   |
| 13   | Start button held continuously                | Only one Start pulse is generated                                        | PASS   |
| 14   | Position sensor remains TRUE after filling    | Filled bottle can still leave the station                                | PASS   |
| 15   | Consecutive bottle cycles                     | Each completed bottle increments the counter once                        | PASS   |
| 16   | Restart attempted after interrupted fill      | Automatic Start remains blocked while interrupted bottle remains present | PASS   |
| 17   | Interrupted bottle removed                    | Fill Interrupted clears and automatic operation can restart              | PASS   |

---

## Engineering Considerations

The program separates machine-level and process-level states.

`Automatic_Running` represents the overall automatic batch state, while:

* `Conveyor_Running`
* `Bottle_Waiting`
* `Filling_In_Progress`

represent individual stages within the bottle-processing sequence.

Positive-edge detection is used for both the Start push button and bottle-position sensor to convert continuously active field signals into one-scan events.

The physical conveyor output is driven from an internal conveyor state rather than being used directly as process memory.

Successfully filled bottles are counted from the completed filling-timer event rather than from bottle detection or filling start. This prevents interrupted fills from increasing the batch count.

The Reset command is permitted to reset the bottle counter only after batch completion, preventing accidental loss of an unfinished batch count.

Interrupted-fill protection provides a controlled recovery method for partially filled bottles.

---

## Screenshots

### PLC Tags

![PLC Tags](Screenshots/plc-tags.png)

### Start and Automatic Control

![Start and Automatic Control](Screenshots/start-automatic-control.png)

### Bottle Arrival Pulse Detection

![Bottle Arrival Pulse Detection](Screenshots/bottle-arrival-pulse.png)

### Conveyor Sequence Control

![Conveyor Sequence Control](Screenshots/conveyor-sequence-control.png)

### Bottle Waiting and Stationary Timer

![Bottle Waiting Timer](Screenshots/bottle-waiting-timer.png)

### Filling Control

![Filling Control](Screenshots/filling-control.png)

### Interrupted Fill Protection

![Interrupted Fill Protection](Screenshots/interrupted-fill-protection.png)

### Bottle Counter and Batch Completion

![Bottle Counter and Batch Completion](Screenshots/bottle-counter-batch-completion.png)

### Status Indications

![Status Indications](Screenshots/status-indications.png)

---

## Project Files

```text
plc-automatic-bottle-filling-batch-control/
│
├── README.md
├── AutomaticBottleFillingBatchControl.zap19
│
├── Screenshots/
│   ├── plc-tags.png
│   ├── start-automatic-control.png
│   ├── bottle-arrival-pulse.png
│   ├── conveyor-sequence-control.png
│   ├── bottle-waiting-timer.png
│   ├── filling-control.png
│   ├── interrupted-fill-protection.png
│   ├── bottle-counter-batch-completion.png
│   └── status-indications.png
│
└── Documentation/
    └── Test_Report.md
```

---

## Learning Outcomes

This project demonstrates practical experience with:

* PLC sequence design
* Ladder Logic programming
* Automatic batch control
* Conveyor control
* Sensor-based machine sequencing
* SR memory instructions
* IEC TON timers
* IEC CTU counters
* Positive-edge detection
* Internal process-state management
* PLC scan-cycle reasoning
* Network execution-order considerations
* Timed bottle filling
* Batch counting
* Operator Start/Stop/Reset control
* Status indication
* Interrupted-process recovery
* Prevention of false bottle counting
* Prevention of bottle overfilling after interrupted operation
* Functional testing using PLCSIM
* Commissioning-style fault investigation
* PLC program documentation

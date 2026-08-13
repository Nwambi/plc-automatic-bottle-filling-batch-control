
# Functional Test Report

## Project

**Automatic Bottle Filling and Batch Control – Siemens PLC**

---

## 1. Test Environment

* Siemens TIA Portal V19
* Ladder Logic (LAD)
* Siemens PLCSIM
* Simulated digital inputs and outputs
* Stationary delay: `T#1s`
* Filling duration: `T#4s`
* Batch quantity: `5 bottles`

---

## 2. Test Objective

The purpose of this test was to verify the complete operating sequence, batch-control behavior, operator controls, and recovery behavior of the automatic bottle-filling system.

Testing covered:

* automatic startup,
* conveyor operation,
* bottle-position detection,
* stationary delay,
* timed filling,
* bottle counting,
* batch completion,
* batch reset,
* Stop operation,
* interrupted filling,
* prevention of false bottle counting,
* held Start-button behavior,
* sensor edge detection,
* interrupted-fill recovery, and
* PLC scan-order behavior.

---

# Functional Tests

## Test 1 – PLC Startup

### Initial Conditions

* `Start_PB = FALSE`
* `Stop_PB = FALSE`
* `Reset_PB = FALSE`
* `Bottle_Entry_Sensor = FALSE`
* `Filling_Position_Sensor = FALSE`
* Bottle counter CV = 0

### Expected Result

* Conveyor motor OFF.
* Filling valve CLOSED.
* Running lamp OFF.
* Filling lamp OFF.
* Batch Complete lamp OFF.
* Bottle counter remains at 0.

### Actual Result

The PLC remained in the expected idle startup state.

**Result: PASS**

---

## Test 2 – Valid Automatic Start

### Test Action

A bottle was made available and the Start push button was pressed once and released.

### Expected Result

* A one-scan `Start_Pulse` is generated.
* `Automatic_Running` becomes TRUE.
* Conveyor starts.
* Running indication becomes active.
* Automatic operation remains active after Start is released.

### Actual Result

Automatic operation latched correctly and the conveyor continued operating after Start was released.

**Result: PASS**

---

## Test 3 – Bottle Arrival at Filling Position

### Test Action

While the conveyor was running, `Filling_Position_Sensor` was activated.

### Expected Result

* A one-scan `Bottle_Arrival_Pulse` is generated.
* Conveyor stops.
* `Bottle_Waiting` becomes TRUE.
* Filling valve remains closed.

### Actual Result

The conveyor stopped correctly and the bottle entered the waiting state.

**Result: PASS**

---

## Test 4 – Stationary Delay

### Test Action

The bottle remained at the filling position while `Bottle_Waiting` was active.

### Expected Result

* Stationary timer begins.
* Bottle remains stationary for 1 second.
* Filling does not begin before the delay completes.
* After 1 second, `stationary_output` becomes TRUE.

### Actual Result

The bottle remained stationary for the required delay and filling started only after the timer completed.

**Result: PASS**

---

## Test 5 – Timed Bottle Filling

### Test Action

Allow the filling sequence to continue after completion of the stationary delay.

### Expected Result

* `Filling_In_Progress` becomes TRUE.
* Filling valve opens.
* Filling lamp turns ON.
* Filling timer counts for 4 seconds.
* Valve closes after the full filling period.

### Actual Result

The filling valve remained open for the required 4-second period and closed after timer completion.

**Result: PASS**

---

## Test 6 – Successful Bottle Counting

### Test Action

Allow one complete bottle-filling cycle to finish.

### Expected Result

* `Filling_output` becomes TRUE after the complete 4-second fill.
* Bottle counter increases by exactly 1.
* Conveyor restarts after filling.
* Filled bottle can leave the station.

### Actual Result

The bottle counter increased by one and the conveyor restarted correctly.

**Result: PASS**

---

## Test 7 – Multiple Consecutive Bottles

### Test Action

Repeat the normal transport, waiting, and filling sequence for several bottles.

### Expected Result

Each successfully completed bottle increases the counter by exactly one.

### Actual Result

Each bottle was counted once with no duplicate counts.

**Result: PASS**

---

## Test 8 – Five-Bottle Batch Completion

### Test Action

Allow five bottles to successfully complete the filling sequence.

### Expected Result

When counter CV reaches 5:

* `Batch_Completed` becomes TRUE.
* `Automatic_Running` becomes FALSE.
* Conveyor stops.
* Filling valve remains closed.
* Batch Complete lamp turns ON.
* No sixth bottle is processed automatically.

### Actual Result

The machine stopped at the required batch quantity and the Batch Complete state remained active.

**Result: PASS**

---

## Test 9 – Start Attempt While Batch Is Completed

### Test Action

Press Start while:

`Batch_Completed = TRUE`

### Expected Result

A new automatic batch must not start.

### Actual Result

Start was blocked while the completed-batch state remained active.

**Result: PASS**

---

## Test 10 – Reset Completed Batch

### Test Action

Press Reset after five bottles have completed the batch.

### Expected Result

* Bottle counter returns to 0.
* `Batch_Completed` clears.
* Batch Complete lamp turns OFF.
* Machine becomes available for another batch.

### Actual Result

The counter and completed-batch state reset correctly.

**Result: PASS**

---

## Test 11 – Reset During an Incomplete Batch

### Test Action

Allow the counter to reach a value below 5 and press Reset.

Example:

`Bottle_Counter.CV = 3`

### Expected Result

The counter must not reset because the current batch has not been completed.

### Actual Result

The count remained unchanged.

**Result: PASS**

---

## Test 12 – Stop During Conveyor Transport

### Test Action

Press Stop while the conveyor is transporting a bottle.

### Expected Result

* `Automatic_Running` becomes FALSE.
* `Conveyor_Running` becomes FALSE.
* Conveyor motor stops immediately.

### Actual Result

The conveyor stopped immediately.

**Result: PASS**

---

## Test 13 – Stop During Stationary Waiting

### Test Action

Press Stop while `Bottle_Waiting` is active and before the stationary timer completes.

### Expected Result

* Automatic operation stops.
* Conveyor remains stopped.
* Waiting state is cancelled.
* Filling valve remains closed.

### Actual Result

The waiting sequence was interrupted and filling did not begin.

**Result: PASS**

---

## Test 14 – Stop During Bottle Filling

### Test Action

Begin a normal bottle fill and press Stop before the 4-second filling period completes.

### Observed Signals

* `Filling_Valve = FALSE`
* `Filling_In_Progress = FALSE`
* `Filling_output = FALSE`
* Bottle counter unchanged
* `Automatic_Running = FALSE`

### Expected Result

* Filling valve closes immediately.
* Filling timer resets.
* Interrupted bottle is not counted.
* Automatic operation stops.

### Actual Result

The filling operation stopped immediately and the interrupted bottle was not counted.

**Result: PASS**

---

# Commissioning Issue 1 – Interrupted Bottle Restart

## Initial Behavior

During interrupted-fill testing, Stop was pressed before completion of the 4-second filling period.

The valve closed correctly and the bottle was not counted.

However, when Start was pressed again while the partially filled bottle remained at the filling position, the machine began another complete filling cycle.

This could cause the bottle to receive more product than intended.

**Initial Result: FAIL**

---

## Corrective Action

A new internal state was introduced:

`Fill_Interrupted`

The state is activated when:

* `Stop_PB = TRUE`
* while `Filling_In_Progress = TRUE`

The state remains active while the interrupted bottle remains at the filling position.

While `Fill_Interrupted = TRUE`:

* automatic Start is blocked,
* the bottle cannot automatically restart filling.

The state clears only when:

`Filling_Position_Sensor = FALSE`

indicating that the interrupted bottle has been manually removed.

---

# Commissioning Issue 2 – PLC Network Execution Order

During the first implementation of `Fill_Interrupted`, the interruption condition was not being stored.

The filling-control network executed first and reset:

`Filling_In_Progress = FALSE`

when Stop was pressed.

The interrupted-fill detection network executed later in the PLC scan and therefore no longer saw:

`Stop_PB = TRUE AND Filling_In_Progress = TRUE`

The `Fill_Interrupted` state was therefore not set.

## Corrective Action

The Interrupted Fill Detection network was moved before the Filling Sequence Control network.

The PLC now performs the sequence in this order:

1. Detect Stop while filling.
2. Latch `Fill_Interrupted`.
3. Reset `Filling_In_Progress`.
4. Close the filling valve.
5. Stop automatic operation.

This ensures that the interrupted condition is stored before the filling state is cleared.

---

## Test 15 – Interrupted Fill Protection Retest

### Test Action

1. Start normal filling.
2. Press Stop before 4 seconds.
3. Leave the bottle at the filling position.
4. Release Stop.
5. Press Start again.

### Expected Result

* `Fill_Interrupted = TRUE`.
* Automatic operation remains OFF.
* Filling does not restart.
* Conveyor does not restart the automatic process.

### Actual Result

Automatic Start remained blocked while the interrupted bottle remained present.

**Retest Result: PASS**

---

## Test 16 – Interrupted Bottle Removal

### Test Action

After an interrupted fill, manually remove the bottle by setting:

`Filling_Position_Sensor = FALSE`

### Expected Result

* `Fill_Interrupted` clears.
* Machine becomes available for a valid new automatic Start command.

### Actual Result

The interrupted state cleared and automatic operation could be restarted normally.

**Result: PASS**

---

## Test 17 – Start Button Held Continuously

### Test Action

Press Start and keep `Start_PB = TRUE` throughout the automatic sequence.

### Expected Result

* `Start_Pulse` becomes TRUE for only one PLC scan.
* Holding Start does not repeatedly generate Start commands.
* Automatic sequence continues normally.

### Actual Result

Only one Start event was generated and the sequence operated normally.

**Result: PASS**

---

## Test 18 – Filling Position Sensor Remains TRUE After Filling

### Test Action

Keep `Filling_Position_Sensor = TRUE` after the full filling period completes.

### Expected Result

The filled bottle must still be allowed to leave the filling station.

The continuously active sensor must not trigger another filling cycle for the same bottle.

### Actual Result

The conveyor restarted correctly and the bottle was able to leave without immediately beginning another filling sequence.

**Result: PASS**

---

# Test Summary

| Test | Description                                  | Result |
| ---- | -------------------------------------------- | ------ |
| 1    | PLC startup                                  | PASS   |
| 2    | Valid automatic Start                        | PASS   |
| 3    | Bottle arrival at filling position           | PASS   |
| 4    | 1-second stationary delay                    | PASS   |
| 5    | 4-second bottle filling                      | PASS   |
| 6    | Successful bottle counting                   | PASS   |
| 7    | Consecutive bottle processing                | PASS   |
| 8    | Five-bottle batch completion                 | PASS   |
| 9    | Start blocked after batch completion         | PASS   |
| 10   | Completed batch reset                        | PASS   |
| 11   | Reset blocked during incomplete batch        | PASS   |
| 12   | Stop during conveyor transport               | PASS   |
| 13   | Stop during stationary waiting               | PASS   |
| 14   | Stop during bottle filling                   | PASS   |
| 15   | Interrupted-fill protection retest           | PASS   |
| 16   | Interrupted bottle removal                   | PASS   |
| 17   | Held Start-button test                       | PASS   |
| 18   | Position sensor remains active after filling | PASS   |

---

# Final Test Status

The automatic bottle-filling and batch-control system successfully passed the normal operating, abnormal-condition, recovery, and commissioning tests after implementation of the identified corrective actions.

The final program provides:

* automatic bottle sequencing,
* controlled stationary delay,
* timed filling,
* successful-fill counting,
* five-bottle batch control,
* protected batch reset,
* immediate Stop response,
* prevention of false bottle counting,
* interrupted-fill detection,
* controlled recovery from partially filled bottles,
* positive-edge Start control, and
* protection against sequence errors caused by continuously active sensors.

**FINAL PROJECT TEST STATUS: PASS**

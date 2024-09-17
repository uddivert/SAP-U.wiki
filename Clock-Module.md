# Clock Timer Module

The clock timer is the clock that will be used to sync the different modules of the SAP-U CPU


## Astable Mode Model

This is a model of the 555 timer using comparators, resistors, and an SR Latch.

### Comparator
If V+ > V- the comparator outputs a high voltage and if V+ < V- then the comparator outputs a low voltage.

### NPN Transistor
Discharges the capacitor when Q is high, and is connected to ground when Q is low.

### SR Latch
S-R latches i.e., Set-Reset latches are the simplest form of latches and are implemented using two inputs: S (Set) and R (Reset). The S input sets the output to 1, while the R input resets the output to 0. When both S and R inputs are at 1, the latch is said to be in an “undefined” state. They are also known as preset and clear states. The SR latch forms the basic building blocks of all other types of flip-flops.

|S  |R  |Q | Q'| 
|--|--|--|--|
|0  |0  |prior latch value |prior latch value |
|0  |1  |0 |1 |
|1  |0  |1 |0 |
|1  |1  |undefined |undefined |


![555 Timer](./include/555Timer/astable555TimerDiagram.png)


# Clock Timer Module

The clock timer is the clock that will be used to sync the different modules of the SAP-U CPU

## Astable Mode Model

This is a model of the 555 timer using comparators, resistors, and an SR Latch.

![555 Timer](./include/555Timer/astable555TimerDiagram.png)

A description of the different components and what purposes they serve can be found below.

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

## Square Wave Generation

This is an annotated version of the circuit roughly depicted what is occuring when the circuit is first powered on.

![555 Timer on Start](./include/555Timer/astable555TimerDiagram-WithVoltage_onInit.png)

When the circuit first turns on the capacitor starts out as an open, meaning that the leftmost 5V line, is actually 0V. As a result, the top comparator has an outputs a *LOW* and the bottom comparator outputs a *HIGH*, which in turn sets the Q to hold a value of 1 and Q' to 0.

The capacitor continues to charge from 0V to 5V. As it does so, the bottom comparator eventually outputs a *LOW*, however as the SR Latch retains memory until it is reset, the output of Q remains high. 

However, at some point the capacitor is charged to a value higher than 3.3V which changes the output of the top comparator. 

![555 Timer Peak](./include/555Timer/astable555TimerDiagram-WithVoltage_peak.png)

When the capacitor is charged to a value higher than 3.3V, The top comparator is outputs a *HIGH* while the bottom comparator outputs a *LOW*

This activates the reset in the SR latch. Additionally, since Q' is set to *HIGH*, there is a voltage difference greater than .7V between pins 1 and 2 of the capacitor. This activates the discharge transistor, as it draws current fromt he capacitor towards ground, discharging the capacitor.

The SR latch holds this value of zero. This continues until the capacitor's voltage reaches >1.67V where it begins to charge again. The capacitors charging and discharging results in the output Q having created a square wave. 

![Square Wave Generation](./include/555Timer/SquareWaveGenerator.png)

### Astable Mode Characteristics

By looking at the [LM555 Datasheet] (./include/555Timer/lm555_Datasheet.pdf) we can derive many characteristics of our clock. For our diagram, the RA is the 1K resistor and RB is the 100K resitor

The charge time (output high) is given by:

$t_1 = 0.693 (R_A + R_B) C$

And the discharge time (output low) by:

$t_2 = 0.693 (R_B) C$

Thus the total period is:

$T = t_1 + t_2 = 0.693 (R_A + 2R_B) C$

The frequency of oscillation is:

$f = \frac{1}{T} = \frac{1.44}{(R_A + 2R_B)C}$

The duty cycle is:

$D = \frac{R_B}{R_A + R_B}$

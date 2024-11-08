
# Clock Timer Module

The clock timer is the clock that will be used to sync the different modules of the SAP-U CPU

## Astable Mode 

A 555 Timer can be used to create an oscillating clock.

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

## Monostable Mode

For debugging purposes, the CPU will have a method to generate a clock tick on the push of a button. The monostable mode of a 555 timer acts as a pulse generator. When a voltage is applied a pulse created. By creating a resonable size pulse, the circuit will debounce any noise from the button press and generate a single clock.

This circuit depicts the configuration of a 555 timer in a monostable configuration.

![Monostable 555 timer](./include/555Timer/debouncer555TimerDiagram.png)

The initial state of the circuit, is difficult to find. The circuit initializes with the reset initialized, and no output.

![Monostable 555 on init](./include/555Timer/debouncer555TimerDiagram_onInit.png)

When upon pushing the switch, comparator 2 outputs a high. This turns on the LED, disables the discharge transistor subcircuit, and begins charging the capacitor. When the button is unpressed, Q's voltage remains high, as the SR latch retains the output.

![Monostable 555 on push](./include/555Timer/debouncer555TimerDiagram-WithVoltage_onPush1.png)

When the capacitor charges to a voltage of 3.3V, the top comparator outputs a reset, setting the output to 0V, and enabling the discharge circuit, discharging the capacitor.

![Monostable 555 on push 2](./include/555Timer/debouncer555TimerDiagram-WithVoltage_onPush2.png)

## Bistable Mode

To allow our clock to switch from freestanding monostable clock, to a manual clock, the circuit needs to be able to switch between the two modes. This circuit is using a SPDT switch, to switch between the two clocks. However, the switch needs to be debounced, the same way the push button needed to be debounced. 

While the debouncing circuit can be done using the monostable mode of a 555 timer, this circuit will debounce using the SR latch inside of the 555 timer. 

By hooking up the set to one throw and reset to the other throw of the switch, an elegent debounced switch will be created with Q and Q' being the debounced outputs. Since the SR latch retains memory, voltage spikes in the set and reset pins will not change the outputs of the circuit.

Let us further examine the bistable mode. W

![Bistable diagram](./include/555Timer/bistable555TimerDiagram.png)

We are using a break before make circuit.This means that there are three states of the circuit:

1. The circuit is switched to the left terminal. During this state Q is LOW and Q' is HIGH
![Bistable connection 1](./include/555Timer/bistable555TimerDiagram-switch_position_1.png)
2. The circuit is transitioning between the left and the right terminal. During this state the latch preserves the output state and keeps the value to what was set previously.![Bistable transition](./include/555Timer/bistable555TimerDiagram-switch_position_1-2.png)
3. The circuit is switched to the left terminal. During this state Q is HIGH and Q' is LOW 
![Bistable connection 2](./include/555Timer/bistable555TimerDiagram-switch_position_2.png)

Note that this debounced circuit does not get affected by the invalid state of both set and reset having a HIGH value applied to them.

## Logic

We have two states, the monostable state and the astable state, and upon using the value of the bistable state, we would like to be able to select which clock to use between the two of them. Additionally, we would like to add a halt line that will stop the clock. This will be used later as a software interrupt

A truth table for this can be constructed

| Astable | Select | Manual Pulse | Halt | Y |
|---------|--------|--------------|------|---|
|    0    |   0    |      0       |  0   | 0 |
|    0    |   0    |      0       |  1   | 0 |
|    0    |   0    |      1       |  0   | 0 |
|    0    |   0    |      1       |  1   | 0 |
|    0    |   1    |      0       |  0   | 0 |
|    0    |   1    |      0       |  1   | 0 |
|    0    |   1    |      1       |  0   | 1 |
|    0    |   1    |      1       |  1   | 0 |
|    1    |   0    |      0       |  0   | 1 |
|    1    |   0    |      0       |  1   | 0 |
|    1    |   0    |      1       |  0   | 1 |
|    1    |   0    |      1       |  1   | 0 |
|    1    |   1    |      0       |  0   | 0 |
|    1    |   1    |      0       |  1   | 0 |
|    1    |   1    |      1       |  0   | 1 |
|    1    |   1    |      1       |  1   | 0 |

In sum of products form, this truth table can be represent with this equation

$Y = \text{Select} \cdot \text{Manual Pulse} \cdot \overline{\text{Halt}} + \text{Astable} \cdot \overline{\text{Select}} \cdot \overline{\text{Halt}}$

References
- Ben Eater.  Astable 555 timer - 8-bit computer clock - part 1 . Retrieved from https://youtu.be/kRlSFm519Bo?si=XD417lxAupJH6TGh
- Ben Eater.  Monostable 555 timer - 8-bit computer clock - part 2 . Retrieved from https://youtu.be/81BgFhm2vz8?si=_IT1O-pS5MFC7If8
- Ben Eater.  Monostable 555 timer - 8-bit computer clock - part 3 . Retrieved from https://youtu.be/WCwJNnx36Rk?si=WNkDdc_Ro8JUbo82
- Ben Eater. Clock logic - 8-bit computer clock - part 4  Retrieved from https://youtu.be/SmQ5K7UQPMM?si=Uzo3-C4FuD9jof3r
- Texas Instruments. LM5554  Retrieved from https://www.ti.com/lit/ds/symlink/lm555.pdf
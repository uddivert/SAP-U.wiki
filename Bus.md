
# Registers and Bus


## Registers

Registers are a fundamental building block of any computer

TODO:  Properly list all registers

The registers in this computer are:
- A
- B
- Instruction

Registers stores data and interfaces it to the bus

## Bus

A Bus is a collection of wires that are a common connection between different components on the computer. For example, register A can put 8 bits of data onto the bus. On the the next clock cycle, the display module can read the data on the bus and put it onto its display.

TODO: show diagram of bus connected to modules. Show control lines load, enable, and clock

## Tristate Buffer

The Tri-state Buffer is used in many electronic and microprocessor circuits as they allow multiple logic devices to be connected to the same wire or bus without damage or loss of data. For example, suppose we have a data line or data bus with some memory, peripherals, I/O or a CPU connected to it. Each of these devices is capable of sending or receiving data to each other onto this single data bus at the same time creating what is called a contention.

Contention occurs when multiple devices are connected together because some want to drive their output high and some low. If these devices start to send or receive data at the same time a short circuit may occur when one device outputs to the bus a logic “1”, the supply voltage, while another is set at logic level “0” or ground, resulting in a short circuit condition and possibly damage to the devices as well as loss of data.

Digital information is sent over these data buses or data highways either serially, one bit at a time, or it may be up to eight (or more) wires together in a parallel form such as in a microprocessor data bus allowing multiple tri-state buffers to be connected to the same data highway without damage or loss of data as shown.

![Tristate logic](./include/tristate/tristate.png)

References

- Electronics Tutorials. Tri-state buffer. Retrieved from https://www.electronics-tutorials.ws/logic/logic_9.html
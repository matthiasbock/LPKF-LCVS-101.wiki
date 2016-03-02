The spindle is driven by an inverter with three half-H bridge output stages with a common power supply.

A 10uH choke connects the half-H bridge outputs to the connectors for the spindle, to decrease and delay the current inflow into the spindle.

The half-H bridges have a high side and a low side:
Both sides are switched by the N-channel MOSFET BUZ21, driven by one CD40106/HEF40106 hex inverter with Schmitt trigger each. The inverters receive the switching signal via 6N136 optocouplers on both high side and low side.

The BUZ21 requires 3V and tolerates up to 20V at the Gate (between Gate and Source), at least 100V between Drain and Source, a continuous Drain-Source current of 21A and a pulsed current of up to 84A. The on-resistance is 0.065R.

A 10uF capacitor buffer and a 12V Zener diode protect each hex inverter.
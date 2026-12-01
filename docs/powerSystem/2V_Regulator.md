# 3.3V REFERNCE Voltage Regulation Circuit

![3.3V Regulator Schematic](../../media/schematics/2v-regulator/2v-regulator.png)

## 1. Overview : LMZ10501

we do not need to yk pull up EN it is handeled internally

| Pin | Name | Function |
|---|---|---|
| 8 | VREF | Provides an internal 2.35V reference voltage. |
| 2 | VCON | Receives a control voltage that determines the desired output voltage. |
| 3 | FB | Senses the actual output voltage. |

### Step A: VREF Provides 2.35V

The LMZ10501 internally generates a reference voltage:

$$
V_{REF}=2.35V
$$

This is **not the output voltage**. It is a stable reference used to establish the output voltage setting.

### Step B: RT1 and RB1 Form a Voltage Divider

Looking at the connections:

- **RT1** connects VREF to VCON.
- **RB1** connects VCON to GND.

These two resistors form a voltage divider.

Remember the voltage-divider equation:

$$
V_{CON}=V_{REF}\times\frac{R_B}{R_T+R_B}
$$

Substituting Green Ye's values:

$$
V_{CON}=2.35\times\frac{115k\Omega}{223k\Omega+115k\Omega}
$$

Therefore:

$$
\boxed{V_{CON}\approx0.8V}
$$

### Step C: The LMZ10501 Converts the Control Voltage into an Output Target

The datasheet specifies:

$$
V_{OUT}=2.5\times V_{CON}
$$

Substituting the calculated control voltage:

$$
V_{OUT}=2.5\times0.8
$$

Therefore:

$$
\boxed{V_{OUT}\approx2V}
$$

And that's how Green Ye configured the LMZ10501 to produce a 2V output!

**Key takeaway:** The resistor divider establishes the target voltage, and the internal control circuitry regulates the actual output to that target.

## components

| Component | Value | Purpose | Explanation |
|:---|---:|:---|:---|
| LMZ10501 | 2V Buck Converter | Voltage regulation | Converts the incoming 5V supply into a regulated 2V output using high-frequency switching. |
| RT1 | 223kΩ | Upper voltage-divider resistor | Connects VREF to VCON and helps establish the control voltage used to set the output voltage. |
| RB1 | 115kΩ | Lower voltage-divider resistor | Connects VCON to GND and determines the voltage-divider ratio. |
| CVC1 | 470pF | VCON noise filtering | Filters high-frequency noise at the VCON control input to maintain a stable output-voltage setting. |
| C_5V_1 | 100µF | Input bulk capacitor | Provides local energy storage and helps reduce input voltage fluctuations. |
| C_5V_2 | 0.1µF | Input bypass capacitor | Provides high-frequency bypassing on the incoming 5V supply. |
| C_3.3V_4 | 47µF | Output capacitor | Provides output energy storage and helps maintain voltage stability during load changes. |
| C_3.3V_3 | 0.1µF | Output bypass capacitor | Provides additional high-frequency bypassing on the 2V output. |
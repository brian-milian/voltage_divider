# Voltage Divider
A recommended operating voltage across R1 (3kΩ resistor) would be 19.3649V. At this operating voltage, R1 would operate at a safe power dissipation of 125mW. 125mW is 50% of the power rating for R1.

# IMPORTANT
Theoretically, you can operate this circuit at any input voltage between 0V and 250V (voltage limit for all components in this circuit). However, each component has its own power rating limit, current rating limit, and other parameter limits.
<br>
<br>Depending on the real-life use case for this circuit, it might not be ideal or safe to operate the circuit at 250V because of the limitations that each component in the circuit has. As we increase the input voltage of the circuit, each component yields closer to the operating limit of its individual parameters.

## Adding a load to the output terminal block connector (J2)
Feel free to add the output load of your choosing, just make sure to refer to the datasheets and links for each component below for safe operating of the components and the circuit.
<br>

## Component Datasheets
| Component | Datasheet | Product Page |
|-----------|-----------|--------------|
| 3 kΩ Resistor (R1) | [PDF](datasheets/3k_ohm_resistor_datasheet.pdf) | [LCSC](https://www.lcsc.com/product-detail/C410637.html?s_z=n_q_C410637&globalKeyword=C410637) |
| 1 kΩ Resistor (R2) | [PDF](datasheets/1k_ohm_resistor_datasheet.pdf) | [LCSC](https://www.lcsc.com/product-detail/C410696.html?s_z=n_q_C410696&globalKeyword=C410696) |
| Input/Output Terminal Block Connector (J1, J2) | [PDF](datasheets/input_and_output_connector_datasheet.pdf) | [LCSC](https://www.lcsc.com/product-detail/C474881.html?s_z=n_q_C474881&globalKeyword=C474881) |

## Examples of Voltage Divider with different loads
| Load Configuration | Load Resistance | Circuit Analysis |
|--------------------|-----------------|------------------|
| No Load (Open Circuit) | ∞ Ω | [PDF](examples/no_load.pdf) |
| 4 kΩ Load | 4 kΩ | [PDF](examples/4k_ohm_load.pdf) |
| 1 kΩ Load | 1 kΩ | [PDF](examples/1k_ohm_load.pdf) |
| Parallel Wire (Short Circuit) | 0 Ω | [PDF](examples/parallel_wire.pdf) |
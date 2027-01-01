# Voltage Divider PCB – Revision 1.0

## Project Overview

This project documents the electrical analysis, design, and manufacturing preparation of a resistive voltage divider printed circuit board (PCB) using a 3 kΩ resistor (R1) and a 1 kΩ resistor (R2).

The primary electrical objective was to investigate how different external load resistances affect the input voltage, output voltage, current distribution, and power dissipation of a voltage divider while maintaining a constant theoretical power dissipation of **125 mW in R1**, equivalent to 50% of its rated power of 250 mW.

Rather than designing the circuit to produce a specific output voltage or operate at a predetermined input voltage, I calculated the input voltage required to reach the 125 mW design target for R1 under four loading conditions:

- No load (open circuit)
- 4 kΩ resistive load
- 1 kΩ resistive load
- Output short circuit (ideal wire)

This allowed me to study voltage division, current division, series and parallel resistance, Kirchhoff's Laws, and power conservation while observing how the output voltage changes as the load resistance changes.

The second objective was to gain hands-on experience with the PCB development process, from circuit analysis, component selection, schematic capture, and footprint modification to PCB layout, design verification, generation of fabrication and assembly files, and mechanical documentation using EasyEDA and FreeCAD.

The electrical analysis, PCB design, and pre-manufacturing checks have been completed. Physical fabrication, manual component assembly, and experimental electrical validation are the remaining stages.

<p align="center">
  <img src="images/diagonal_view.png" width="500" alt="Voltage Divider PCB">
</p>

## Project Status

- [x] Electrical circuit analysis
- [x] Component selection
- [x] Schematic design
- [x] Footprint verification and modification
- [x] PCB layout and routing
- [x] Schematic design rule check (DRC)
- [x] PCB design rule check (DRC)
- [x] PCB design for manufacturing (PCB DFM) analysis
- [x] SMT DFM / component assembly analysis
- [x] Bill of Materials (BOM) and Component Placement List (CPL) generation
- [x] Manufacturing file generation
- [x] 3D PCB model export
- [x] Mechanical assembly drawing
- [ ] Physical PCB fabrication
- [ ] Component assembly and soldering
- [ ] Electrical testing and validation

## Software and Tools

| Software | Application |
|---|---|
| EasyEDA | Schematic design, component selection, footprint modification, PCB layout, and manufacturing file generation |
| JLCDFM | PCB fabrication and component assembly manufacturability analysis |
| FreeCAD | 3D model inspection and mechanical assembly drawing |
| Visual Studio Code | Project documentation |
| GitHub | Version control and project repository |

## Electrical Specifications

| Parameter | Value |
|---|---|
| R1 Resistance | 3 kΩ |
| R2 Resistance | 1 kΩ |
| Resistor Tolerance | ±1% |
| Resistor Power Rating | 250 mW |
| Target Maximum Resistor Power for Circuit Analysis | 125 mW |
| Power Dissipation Target for R1 in All Four Scenarios | 125 mW |
| Calculated R1 Current at Target Power (Nominal) | 6.4550 mA |
| Input Voltage for Circuit Analysis | Load-dependent; calculated separately for each scenario |
| Power Derating Target | 50% |
| Conservative Input Limit Across All Four Load Conditions (Calculated) | 19 V DC |
| Component Mounting | Through-Hole Technology (THT) |

## Operating Limits

Both PCB resistors are rated at 250 mW. A 50% power derating target was selected, corresponding to a maximum target dissipation of 125 mW per resistor. R1 is the limiting resistor for all four ideal resistive load configurations because it carries the total circuit current and has a higher resistance than either R2 or the equivalent output resistance.

The analysis therefore begins with R1's target power, rather than an assumed input voltage. At the calculated boundary in each scenario, R1 dissipates 125 mW; below that boundary, its power dissipation is lower.

The maximum voltage across R1 at this power dissipation is calculated using the following equation:

$$
V_{R1} = \sqrt{P_{R1}R_1}
$$

$$
V_{R1} = \sqrt{(0.125)(3000)}
$$

$$
V_{R1} \approx 19.3649\text{ V}
$$

The following document contains my calculations for determining the maximum theoretical voltage across R1 at 250mW. Although, in this project we focus on keeping R1's power dissipation limit at 125mW.

- [R1 Voltage Limit Calculations (PDF)](supporting_files/voltage_limit_for_R1.pdf)

The corresponding current through R1 is obtained from the Ohm's Law equation:

$$
V_{R1} = I_{R1} R_{eq}
$$

After determining the voltage across R1 and the equivalent resistance of the circuit, we obtained the current using Ohm's Law and algebraic manipulation.

Since R1 is in series with the output network, its current is also the total circuit current. To maintain the same power dissipation in R1 for every load configuration, the total current remains constant at this theoretical value, while the required input voltage changes:

$$
V_{in} = I_{R1}(R_1 + R_{eq})
$$

Here, $R_{eq}$ is the equivalent resistance of R2 in parallel with the external load.

Under an output short-circuit condition, the entire input voltage appears across R1. Therefore, R1 reaches the selected power dissipation limit of 125 mW at an input voltage of approximately 19.3649 V, assuming nominal resistance values.

### Calculated Input Voltage Limits

| Load Configuration | Calculated Input Voltage at R1 Power = 125 mW |
|---|---:|
| No Load (Open Circuit) | 25.8199 V |
| 4 kΩ Load | 24.5289 V |
| 1 kΩ Load | 22.5924 V |
| Output Short Circuit | 19.3649 V |

The four input voltages above are scenario-specific theoretical limits, not four fixed supply ratings. The lowest limit occurs under an ideal output short circuit, so 19 V DC is a rounded-down conservative input target across all four configurations based on nominal resistance values. It is not the input voltage used to derive the four analysis results, nor is it a physically validated operating rating.

> [!IMPORTANT]
> A component's maximum voltage rating does not represent the maximum safe operating voltage of the entire circuit. Power dissipation, current ratings, component tolerances, temperature, and other operating conditions must also be considered.
>
> The operating limits presented in this project are calculated design targets and have not yet been validated through physical testing.

## Output Load Considerations

Connecting a resistive load to the output terminal block connector (J2) places the load resistance in parallel with R2.

The equivalent parallel resistance is calculated using:

$$
R_{eq} = \frac{R_2R_L}{R_2+R_L}
$$

The loaded output voltage is calculated using:

$$
V_{out} = V_{in}\frac{R_{eq}}{R_1+R_{eq}}
$$

At a **fixed input voltage**, as the load resistance decreases:

- The equivalent parallel resistance decreases.
- The total circuit resistance decreases.
- The total circuit current increases.
- The voltage drop across R1 increases.
- The output voltage decreases.
- The power dissipated by R1 increases.

In the four analyzed scenarios, however, I intentionally adjusted the input voltage in the calculations to keep R1's current and power dissipation constant. As the load resistance decreases, the required input voltage decreases, the output voltage decreases, and the current is redistributed between R2 and the external load.

The output voltage is dependent on the connected load resistance. Therefore, this voltage divider is not a regulated power supply.

## Component Datasheets

| Component | Datasheet | Product Page |
|---|---|---|
| 3 kΩ Resistor (R1) | [PDF](datasheets/3k_ohm_resistor_datasheet.pdf) | [LCSC](https://www.lcsc.com/product-detail/C410637.html) |
| 1 kΩ Resistor (R2) | [PDF](datasheets/1k_ohm_resistor_datasheet.pdf) | [LCSC](https://www.lcsc.com/product-detail/C410696.html) |
| Input/Output Terminal Block Connector (J1, J2) | [PDF](datasheets/input_and_output_connector_datasheet.pdf) | [LCSC](https://www.lcsc.com/product-detail/C474881.html) |

Additional supplier references: [Component product links](links.txt).

## Circuit Analysis for Different Loads

I performed circuit analysis for four different load configurations using the same 125 mW power dissipation target for R1. For each scenario, I calculated the voltage across R1 and the current through it, determined the equivalent circuit resistance, solved for the required input voltage, and calculated the individual resistor voltages, currents, and power dissipation. I used Kirchhoff's Voltage Law, Kirchhoff's Current Law, and conservation of energy to verify the results as applicable.

The external load is represented as R3 in the handwritten calculations and as $R_L$ in this README. It is connected externally across J2 and is not a component mounted on the PCB.

### Circuit Analysis Calculations

| Load Configuration | Load Resistance | Circuit Analysis |
|---|---|---|
| No Load (Open Circuit) | ∞ Ω | [PDF](examples/no_load.pdf) |
| 4 kΩ Load | 4 kΩ | [PDF](examples/4k_ohm_load.pdf) |
| 1 kΩ Load | 1 kΩ | [PDF](examples/1k_ohm_load.pdf) |
| Output Short Circuit | 0 Ω | [PDF](examples/parallel_wire.pdf) |

### Comparison of Calculated Results at 125 mW Dissipated by R1

| Load Configuration | Equivalent Output Resistance | Total Resistance | Required Input Voltage | Output Voltage | Total Current | R1 Power Dissipation |
|---|---:|---:|---:|---:|---:|---:|
| No Load (Open Circuit) | 1.0 kΩ | 4.0 kΩ | 25.8199 V | 6.4550 V | 6.4550 mA | 125 mW |
| 4 kΩ Load | 800 Ω | 3.8 kΩ | 24.5289 V | 5.1640 V | 6.4550 mA | 125 mW |
| 1 kΩ Load | 500 Ω | 3.5 kΩ | 22.5924 V | 3.2275 V | 6.4550 mA | 125 mW |
| Output Short Circuit | 0 Ω | 3.0 kΩ | 19.3649 V | 0 V | 6.4550 mA | 125 mW |

### Current and Power Distribution

| Load Configuration | Current Through R2 | Current Through External Load | R2 Power Dissipation | External Load Power Dissipation |
|---|---:|---:|---:|---:|
| No Load (Open Circuit) | 6.4550 mA | 0 mA | 41.6667 mW | 0 mW |
| 4 kΩ Load | 5.1640 mA | 1.2910 mA | 26.6667 mW | 6.6667 mW |
| 1 kΩ Load | 3.2275 mA | 3.2275 mA | 10.4167 mW | 10.4167 mW |
| Output Short Circuit | 0 mA | 6.4550 mA | 0 mW | 0 mW (ideal wire) |

These results illustrate the following:

- With no load connected, R1 and R2 carry the same current and the voltage divider produces its highest output voltage among the four calculated scenarios.
- With a 4 kΩ external load, R2 and the load share the same voltage but carry different currents because their resistance values differ.
- With a 1 kΩ external load, the current divides equally between R2 and the external load because both resistances are equal.
- With an ideal short circuit at J2, the output voltage is zero and all of the output-network current passes through the short, bypassing R2.
- R1 remains at the same theoretical power dissipation in all four scenarios because its voltage drop and current remain constant. The other circuit values change as the external load changes.

All results are theoretical calculations based on nominal component values, using unrounded intermediate values. Small rounding differences may appear in the linked handwritten calculations.

## Schematic Design

I designed the schematic in EasyEDA using two resistors and two terminal block connectors, then transferred the circuit connectivity to the PCB layout for placement and routing.

- J1: Input voltage and ground connection.
- J2: Output voltage and ground connection.
- R1: 3 kΩ resistor.
- R2: 1 kΩ resistor.

<p align="center">
  <img src="images/schematic_drawing.png" width="650" alt="Voltage Divider Schematic">
</p>

<p align="center">
  <img src="images/zoomed_in_schematic_drawing.png" width="500" alt="Close-up of the Voltage Divider Schematic">
</p>

## PCB Layout and Routing

The PCB layout was designed using through-hole component footprints and copper traces to implement the electrical connections defined in the schematic.

I selected components using manufacturer datasheets and supplier part numbers. I reviewed their footprints against the corresponding dimensions, lead spacing, and drill hole requirements.

The resistor footprints were modified to provide a 10.16 mm lead spacing and sufficient space for bending the through-hole leads without placing unnecessary mechanical stress on the resistor bodies. The plated drill hole dimensions were also reviewed for component lead clearance and soldering.

### Terminal Block Footprint Modification

As part of the footprint verification and modification process, I performed dimensional calculations to determine new plated through-hole dimensions for the input and output terminal block connectors (J1 and J2).

These calculations involved determining the appropriate inner hole diameter, hole radius, and annular ring dimensions for both round and square copper pads.

The objective was to provide sufficient clearance for the component leads while maintaining adequate copper surrounding the drilled holes for soldering and manufacturability.

- [Through-Hole and Annular Ring Design Calculations (PDF)](supporting_files/round_and_square_annular_pad_ring_update.pdf)

### Footprint Specifications

| Parameter | Value |
|---|---|
| Resistor Lead Spacing | 10.16 mm |
| Resistor Drill Hole Diameter | 0.9 mm |
| Resistor Pad Diameter | 1.6 mm |
| Terminal Block Lead Spacing | 5.0 mm |
| Terminal Block Drill Hole Diameter | 1.3 mm |
| Nominal PCB Thickness | 1.6 mm |

### PCB Routing

<p align="center">
  <img src="images/pcb_routing.png" width="600" alt="PCB Layout and Routing">
</p>

> [!NOTE]
> The current Revision 1.0 layout and 3D views show a silkscreen label of 12 V at J1. This is an existing board marking, not the calculated input voltage for the four scenarios or a requirement of the resistive circuit. The schematic identifies this connection as VIN. Updating the silkscreen to VIN before fabrication would better reflect the variable-input analysis.

## PCB Design Verification

I completed schematic design rule checks, PCB design rule checks, and both PCB and SMT design for manufacturing analyses to learn how a PCB design is reviewed before fabrication and assembly.

### Schematic Design Rule Check (DRC)

The schematic DRC identifies potential electrical connectivity issues, missing connections, and schematic design rule violations.

The final schematic DRC log records zero fatal errors, zero errors, and one warning regarding differences between component attributes and supplier part definitions. The footprint modifications were intentional; the accompanying warning explanation documents the resistor footprint rationale. The warning is not a failed electrical connectivity check.

### PCB Design Rule Check (DRC)

The PCB DRC evaluates physical design rules, including trace clearances, pad spacing, drill hole dimensions, and routing connectivity.

The final PCB DRC screenshot shows zero listed violations.

### Design for Manufacturing (DFM)

The PCB DFM analysis evaluates whether the PCB design meets manufacturing requirements and identifies potential fabrication issues involving copper layers, solder mask, silkscreen, drill holes, and other board features.

### SMT Design for Manufacturing (DFM)

Although all four components on this PCB are through-hole components, I also performed the SMT DFM / component assembly analysis in JLCDFM as part of learning the workflow used to prepare designs for manufacturer-assisted assembly. This included reviewing component placement, spacing, alignment, lead-to-hole clearance, and other assembly-related checks where applicable.

The original design was reviewed and corrected during the pre-manufacturing process. The screenshots and final report document these checks and revisions. These software-based checks assess design manufacturability but do not replace physical fabrication or electrical validation.

- [Original silkscreen](images/old_silkscreen.png)
- [Initial assembly check – warning 1](images/warning1.png)
- [Initial assembly check – warning 2](images/warning2.png)
- [Corrected assembly check](images/corrected1.png)

### Verification Documents

| Verification | Purpose | Results |
|---|---|---|
| Schematic DRC | Identifies potential schematic design issues | [Results](pcb_checks/schematic_design_rule_check/schematic_design_rule_check.png) |
| Schematic DRC Log | Documents schematic warnings and errors | [TXT](pcb_checks/schematic_design_rule_check/schDrcLog_2026-12-31.txt) |
| Warning Explanation | Explains schematic warnings | [TXT](pcb_checks/schematic_design_rule_check/warning_explanation.txt) |
| PCB DRC | Checks physical PCB design rules | [Results](pcb_checks/pcb_design_rule_check.png) |
| PCB DFM and SMT DFM Analysis | Evaluates PCB fabrication and component assembly manufacturability | [PDF](pcb_checks/DFM%20analysis%20report_JLCDFM_Gerber_Voltage-Divider_Rev1.0_2026-12-31.zip.pdf) |

## PCB Manufacturing and Assembly Files

I generated the following files to prepare the voltage divider PCB for fabrication and assembly. I chose to practice generating documentation for both bare-board fabrication and manufacturer-assisted assembly, even though I intend to assemble this particular PCB myself.

### Gerber and NC Drill Files

Gerber files describe the geometry of the individual PCB layers, including copper traces, pads, solder mask, silkscreen, and the board outline.

NC (Numerical Control) drill files specify the locations and diameters of the holes that must be drilled into the PCB during fabrication.

The copper Gerber layers define the copper pads surrounding the component holes, while the NC drill files provide the drilling information.

Both file types are included in the Gerber ZIP package, including the plated through-hole NC drill file for the resistors and terminal blocks.

### Bill of Materials (BOM)

The BOM contains information about the components required to assemble the PCB, including component designators, values, quantities, footprints, and part numbers.

The BOM assists with component purchasing, identification, and assembly preparation.

### Component Placement List (CPL)

The CPL contains the position, rotation, and board side of each component to assist with PCB assembly.

CPL files are commonly used for automated component placement. Additional assembly instructions may be required for through-hole components depending on the manufacturer's assembly process.

### Manufacturing Documents

| Document | Description | File |
|---|---|---|
| Gerber and NC Drill Files | PCB fabrication and drilling information | [ZIP](manufacturing/Gerber_Voltage-Divider_Rev1.0_2026-12-31.zip) |
| Bill of Materials (BOM) | Component identification and purchasing | [XLSX](manufacturing/BOM_Voltage%20Divider.xlsx) |
| Component Placement List (CPL) | Component positions and orientations | [XLSX](manufacturing/CPL_Voltage_Divider_Rev1_0_2026_12_30.xlsx) |
| Mechanical Assembly Drawing | Physical dimensions and assembly reference | [PDF](manufacturing/Voltage-Divider-PCB_Mechanical-Assembly-Drawing.pdf) |

### Planned Fabrication and Assembly Approach

For this personal project, I intend to order the bare PCB and purchase the through-hole components separately, then solder the components myself to reduce assembly costs and gain hands-on experience.

I generated the BOM, CPL, and assembly verification documentation to learn how to prepare a design for professional PCB assembly if a future project or employer required it. Manufacturer-assisted through-hole assembly may require additional process-specific documentation or instructions.

## Mechanical Design and 3D Model

I exported the PCB from EasyEDA as a STEP model and imported it into FreeCAD to inspect the assembled board geometry and create a dimensional mechanical assembly drawing.

The mechanical drawing documents the physical dimensions of the assembled PCB and includes orthographic and isometric views.

### Mechanical Drawing Specifications

| Parameter | Value |
|---|---|
| Drawing Number | VD-PCB-001 |
| Revision | 1.0 |
| Drawing Scale | 2:1 |
| Projection Method | Third-Angle Projection |
| Dimension Units | Millimeters (mm) |
| Drawing Sheet Size | ANSI A |
| Number of Sheets | 1 |

### Mechanical Documents

| Document | Description | File |
|---|---|---|
| 3D PCB Model | Transferable 3D CAD model | [STEP](supporting_files/3D_Voltage-Divider_Rev1.0_2026-12-31.step) |
| Mechanical Assembly Drawing | Dimensional engineering drawing | [PDF](manufacturing/Voltage-Divider-PCB_Mechanical-Assembly-Drawing.pdf) |

### 3D PCB Views

#### Top View

<p align="center">
  <img src="images/top_view.png" width="500" alt="Top View">
</p>

#### Bottom View

<p align="center">
  <img src="images/bottom_view.png" width="500" alt="Bottom View">
</p>

#### Isometric View

<p align="center">
  <img src="images/diagonal_view.png" width="500" alt="Isometric View">
</p>

## Physical Testing and Validation

Physical PCB fabrication, component assembly, and electrical testing have not yet been completed.

After receiving the bare PCB and manually soldering the through-hole components, I plan to test the assembled circuit using a current-limited DC power supply and a digital multimeter.

The planned testing procedure includes:

- Visually inspecting the manufactured PCB.
- Verifying electrical continuity.
- Checking for unintended short circuits.
- Measuring component resistance values before assembly.
- Measuring the unloaded output voltage.
- Measuring the output voltage under different resistive loads.
- Measuring the input voltage and the voltage drop across R1, then calculating R1's experimental power dissipation using the measured resistance and voltage drop.
- Starting at low input voltages and comparing results with theoretical predictions before approaching any calculated power boundary. The scenario-specific limits are analysis results, not validated test setpoints.
- Comparing measured results against theoretical calculations.
- Documenting measurement errors and potential sources of variation.

### Calculated vs. Measured Results

The calculated values below correspond to the nominal 125 mW target for R1. Measurements remain pending. Experimental comparisons will use the actual applied input voltage and measured component resistances; testing does not require reaching the theoretical boundary.

| Load Configuration | Calculated Input Voltage Limit | Calculated Output Voltage | Measured Input Voltage | Measured Output Voltage | Calculated R1 Power | Experimental R1 Power |
|---|---:|---:|---:|---:|---:|---:|
| No Load (Open Circuit) | 25.8199 V | 6.4550 V | Pending | Pending | 125 mW | Pending |
| 4 kΩ Load | 24.5289 V | 5.1640 V | Pending | Pending | 125 mW | Pending |
| 1 kΩ Load | 22.5924 V | 3.2275 V | Pending | Pending | 125 mW | Pending |
| Output Short Circuit | 19.3649 V | 0.0000 V | Pending | Pending | 125 mW | Pending |

## Engineering Skills Developed

- DC circuit analysis
- Ohm's Law and Kirchhoff's Laws
- Voltage and current division
- Series and parallel resistance calculations
- Load analysis
- Power dissipation and component derating
- Component selection
- Datasheet interpretation
- Schematic design
- PCB footprint verification and modification
- Through-hole and annular ring dimensional calculations
- PCB layout and routing
- Schematic and PCB design rule checks
- PCB and SMT design for manufacturing analysis
- Gerber and NC drill file generation
- Bill of Materials documentation
- Component Placement List documentation
- Mechanical CAD and engineering drawings
- Engineering documentation and revision control

## Lessons Learned

This project demonstrates that designing a PCB involves more than creating a functional electrical schematic.

Component ratings, physical dimensions, footprint accuracy, drill hole diameters, manufacturing requirements, and mechanical documentation must also be considered.

The project also demonstrates the importance of understanding how an external load affects the behavior of a voltage divider and why individual component ratings must be evaluated together when determining circuit operating limits.

One of the most important findings was that keeping R1 at the same power dissipation does not require the same input voltage for every load. Because R1 carries the total circuit current, maintaining 125 mW of dissipation in it fixes its theoretical voltage drop and current. Connecting a load changes the equivalent output resistance, so the required input voltage and the resulting output voltage change. The calculations also demonstrated how parallel branches share voltage while dividing current according to their resistance values.

I also learned how component lead dimensions influence the selection of plated through-hole diameters and how the relationship between drill hole dimensions and copper pad dimensions determines the available annular ring. These considerations are important for component installation, soldering, and PCB manufacturability.

I learned how to translate circuit calculations into a PCB design, verify component footprints, use DRC and DFM tools, and prepare the fabrication, assembly, and mechanical documentation needed for a hardware project.

Physical fabrication and electrical testing will be the next steps toward completing the engineering design lifecycle.
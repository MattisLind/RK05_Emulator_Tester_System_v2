# HP 7900A adapter wiring using the original HP cable

Created: 10 November 2026

Draft schematic added: 30 November 2026

**Use the original HP double-ended controller plug and cable unchanged. Connect its single drive-end connector, P3, to the new active adapter.** The adapter connects to the RK05 emulator bus, preferably through an existing M993GW/A4 paddle and its two 40-pin ribbon connectors for the mockup.

The intended finished board combines the active adapter and paddle so it plugs directly into the emulator's female edge connector. The ribbon-connected mockup below remains the development arrangement. Both use the same proposed emulator signal allocation; the combined board's contact geometry and mating orientation still need verification.

```mermaid
flowchart LR
    C1[HP interface card 1] --- P1[Cable plug P1]
    C2[HP interface card 2] --- P2[Cable plug P2]
    P1 --- H[Original HP cable and card-to-card links]
    P2 --- H
    H --- P3[Single drive-end connector P3]
    P3 --- AD[New active HP adapter]
    AD --- R[Two ribbon connectors]
    R --- PA[Existing M993GW / A4 paddle]
    PA --- E[RK05 emulator with HP FPGA build]
```

The HP cable retains all controller-card interconnections. P1/P2 contacts in the tables below are tracing references, not instructions to modify those plugs. The emulator-side assignments are proposed allocations for the HP FPGA build, consistent with the earlier feasibility study. They do not describe the behavior of the stock RK05 bitstream.

## Schematic completion status

The [KiCad draft](../Schematics/HP7900A_Adapter/HP7900A_Adapter.kicad_sch) and [PDF drawing](../Schematics/HP7900A_Adapter/HP7900A_Adapter.pdf) capture the MC34063ABN regulator, SN75110AN transmitter, SN75107AN receiver, HP termination, and connectors. The draft uses through-hole parts for hand assembly. JP1 provides a manual transmitter inhibit for bench testing. Automatic supply and reset qualification, final footprint selection, and electrical validation remain open.

| Circuit block | Already established | Work needed to complete the schematic |
| --- | --- | --- |
| Connectors and signal routing | The schematic maps P3 and both emulator edge sections. The tables below identify corresponding FPGA and prototype ribbon pins. | Measure both mating edges and verify contact faces, pitch, thickness, keys, insertion depth, and clearances. Use the original P3 plug or A17 and the M993GW artwork to build the footprints. |
| Controller-to-emulator logic | Thirteen command/select/address lines use existing emulator input paths with two socketed termination networks. | Fix the plug-in carriers' dimensions and check temperature rise, controller sink current, and the input buffers' voltage limits and thresholds. |
| Emulator-to-controller logic | Nine status/sector lines use existing open-collector outputs. | Verify the populated SN7545x variant, inversion, controller-side bias, sink current, and release behavior. Establish which existing controller components supply termination before adding any adapter loads. |
| Shared FM data pair | P3-Y and P3-Z/22 connect to the SN75107A and SN75110A. Four shunts enable the two 562 Ω and two 75 Ω termination resistors. | Verify polarity, bias, loading, and pulse-width distortion through the controller, cable, and emulator. |
| Transmitter inhibition | RK J1-11 carries the active-low enable. A pull-up, the ACT gate, and JP1 provide the manual inhibit. | Add automatic rail and reset qualification and check that the sender stays disabled through startup, reset, and programming. |
| Power and grounding | The A2 contacts supply +5 V to the adapter. The MC34063ABN produces −5 V. The ribbon mockup needs a separate power connection. | Verify edge current and voltage drop, select L1/C1/C2 parts and footprints, check converter regulation and ripple, and settle the shield bond. |
| Measurement access | The development plan calls for independent electrical checks. | Add labeled test points for Data 1, Data 2, receiver output, sender input, effective sender enable, supply rails, and adjacent ground. |

### Reference circuit to develop

Use the original HP current-mode interface as the reference. The supplied drive manual's figure 5-34, printed page 5-45 / PDF page 81, shows U31 (SN75109) transmitting and U41 (SN75107) receiving on the shared pair, with positive and negative supplies. The adapter's first circuit review should compare those exact connections with the controller's Interface 2 circuit, including enable timing and data polarity.

Use the original HP interface family: an SN75107 receiver (or its SN75107A replacement) and an SN75109 driver, with SN75110/SN75110A as a driver option to check against the HP circuit. SN75110 is a transmitter, not a receiver. TI identifies SN75107A as a replacement for SN75107. SN75110A has nominal 12 mA output current; the related SN75112 is 27 mA, so these drivers cannot be treated as interchangeable part numbers merely because they share a pinout. Sources: [TI receiver datasheet](https://www.ti.com/lit/ds/symlink/sn75107a.pdf), [TI driver datasheet](https://www.ti.com/lit/ds/symlink/sn75112.pdf).

Review the captured IC pin connections against the ordered parts. The first prototype can use a defined external +5 V / ground / −5 V bench supply to validate the interface independently of the onboard converter. Inhibit transmission until both rails are valid.

Do not infer driver polarity from its Y/Z pin names or from P3's contact letters. Trace a controller-generated write pulse through the receiver to `HP_FM_RX_N`, then trace a generated read pulse from `HP_FM_TX_N` back to the controller receiver. Record any required inversion in both the schematic and HP RTL interface definition. Check receiver output levels against the existing emulator input buffer and add level conditioning if required.

### Termination values and power budget

The supplied drive manual's figure 5-49, printed page 5-59 / PDF page 95, confirms these networks at the HP drive end:

| Network | Quantity for one terminated adapter | Connection at each signal | Calculated unloaded DC behavior at +5 V |
| --- | --- | --- | --- |
| Command/select/address termination | 13 | 316 ohms to +5 V; 750 ohms to signal ground | Approximately 3.52 V released; 222 ohms Thevenin resistance. At a 0.4 V asserted level, the controller must sink about 14.0 mA per line. |
| FM data termination | 2, one per conductor | 562 ohms to +5 V; 75 ohms to signal ground | Approximately 0.589 V with both senders disabled; 66.2 ohms Thevenin resistance per conductor. |

These calculated values describe the individual drive-end resistor networks only. The actual pair voltage and current also depend on the controller-end components, the active driver, and any other connected units. Complete that network audit before fixing the differential driver or treating these as final fitted values. Begin with one emulated drive at the cable end; multi-drive termination needs its own review.

At a line voltage near ground, each 316 Ω pull-up dissipates about 79 mW. Thirteen such pull-ups draw about 206 mA from +5 V before the data networks or active circuitry are counted. At +5.25 V and the low limit of 1% resistors, RN1 can dissipate about 1.15 W total with all lines grounded. Allow for this load and check temperature rise in the actual carrier and enclosure.

#### Socketed command termination

RN1 and RN2 use 7.62 mm row spacing and 2.54 mm pin spacing. Each plug uses one resistor from each of pins 1–13 to common pin 16. The two groups of 13 pins follow the command-signal table below in order. Leave pins 14 and 15 unused on the adapter. Fit both networks at the last drive or remove both to omit command termination. Mark the value and pin 1 on each carrier and on the adapter.

The Bourns 4114R-2 has 13 resistors and common on pin 14. The 4116R-2 has 15 resistors and common on pin 16, which fits this design with two unused branches. Its package is rated 2.25 W at 70 °C, with 125 mW per bussed resistor at 70 °C. Neither exact value appears in Bourns' popular-values table and no TME stock was verified for the molded arrays. The stocked 4116R-1 family uses eight isolated resistors. [Bourns 4100R datasheet](https://www.tme.eu/Document/245ce79a741c534e9269f93a09ce9d3a/1214.pdf)

For hand assembly, use two small through-hole plug-in carriers. TME listed stock for the following parts. Allow room for the carriers to extend beyond the sockets so the axial resistors have clearance and airflow.

| Quantity | Part | TME listing |
| --- | --- | --- |
| 13 | Yageo MF0207FTE52-316R, 316 Ω, 1%, 0.6 W axial | [TME MF0207FTE-316R](https://www.tme.eu/en/details/mf0207fte-316r/tht-resistors/yageo/mf0207fte52-316r/) |
| 13 | Yageo MF0207FTE52-750R, 750 Ω, 1%, 0.6 W axial | [TME MF0207FTE-750R](https://www.tme.eu/de/details/mf0207fte-750r/tht-widerstaende/yageo/mf0207fte52-750r/) |
| 2 | Connfly DS1009-16AT1NX-0A2, DIP-16 socket | [TME ICVT-16P](https://www.tme.eu/en/details/icvt-16p/standard-dip-sockets/connfly/ds1009-16at1nx-0a2/) |

Use DIP-compatible plug pins for the carriers and verify their fit with the selected socket. The schematic includes the main-board footprints. The carrier outline, pin hardware, and temperature rise still need to be checked.

#### FM termination shunts

R33/R35 are 562 Ω axial pull-ups and R34/R36 are 75 Ω axial pull-downs. JP2 and JP3 switch the Data 1 branches. JP4 and JP5 switch the Data 2 branches. Close all four 2.54 mm shunts for drive-end FM termination or open all four to remove it. JP1 independently arms the transmitter.

### Supply requirements for the HP interface family

Provide regulated **+5 V and -5 V relative to signal ground**. The commercial parts' recommended ranges are +4.75 to +5.25 V and -5.25 to -4.75 V. Include DC accuracy, ripple, and wiring drop in these limits at the IC pins. The negative supply is required for both the receiver and driver. Sources: TI receiver datasheet, page 4; TI driver datasheet, page 4; [original TI SN75109/SN75110 specifications](https://www.bitsavers.org/components/ti/_dataBooks/1974_TI_The_Interface_Data_Book_for_Design_Engineers_Second_Edition.pdf), printed pages 4-16 and 4-17.

| Device, one complete dual-channel package | +5 V supply current, typical / tabulated maximum | -5 V supply current magnitude, typical / tabulated maximum |
| --- | --- | --- |
| SN75107A receiver | 18 / 30 mA | 8.4 / 15 mA |
| SN75109 driver, enabled | 18 / 30 mA | 18 / 30 mA |
| SN75110 or SN75110A driver, enabled | 23 / 35 mA | 34 / 50 mA |

The receiver figures are specified with outputs high at 25 degrees C; the driver figures use the enabled test conditions in the respective datasheets. They establish a design budget, not a guarantee for all board loads or temperatures. The receiver budget uses the published SN75107A data; check the exact legacy part's specification if fitting an original SN75107. Reserve the whole-package budget even when using only one channel, and treat the unused channels as specified by the manufacturer.

Using SN75110/A plus SN75107A gives 65 mA on each rail from the tabulated maxima. With SN75109, the corresponding totals are 60 mA on +5 V and 45 mA on -5 V. The +5 V rail also supplies the approximately 206 mA logic-termination allowance above, the two data termination networks, and local control logic. Allow approximately 0.3 A on +5 V before negative-rail conversion and design margin; the exact data-network and control-logic loads remain part of the circuit audit.

**Supply design target:** for a bench prototype, provide +5 V rated at least 0.5 A and -5 V rated at least 0.1 A. For the finished adapter, a +5 V input rated at 1 A with an onboard **regulated -5 V converter rated at least 100 mA** gives useful margin. This is an adapter-only allowance; add the emulator's own demand if sharing a source. The converter needs to hold the specified negative voltage at startup, idle, and the full load, rather than merely producing nominal -5 V with no load. At 65 mA output and an assumed 80% efficiency, it adds about 81 mA to a +5 V input; the 100 mA output rating corresponds to about 125 mA input at that efficiency, plus any additional quiescent load not included in the efficiency assumption.

The existing [v3 emulator power-supply schematic](../Schematics/RK05_Emulator_Power_Supply_v3.pdf) shows +5 V distribution and no -5 V rail. The [v2 r03 main-board schematic](../Schematics/RK05_Emulator-Tester_Main_Board_v2_r03.pdf), sheets 2 and 5, connects **contact A2 on JA7, JB7, JA8, and JB8 to +5 V**. In this document's emulator-contact notation these are **A-A2 and B-A2** for either bus slot. Ground contacts are also available; no -5 V supply is shown on the edge connectors.

A direct plug-in adapter can therefore obtain +5 V from those edge contacts and generate -5 V locally, after checking source capacity, voltage drop, and contact current ratings. The existing [M993GW v3 paddle schematic](../Schematics/RK05_Adapter_Board_M993GW_v3.pdf) leaves A2 unconnected in both sections, so its two ribbon headers do not carry this +5 V supply. The ribbon-connected prototype still needs a separate power connection or a deliberately modified paddle. HP P3 supplies no allocated power. The earlier requirement for a separate +5 V lead applies to the unmodified paddle prototype, rather than to the intended direct plug-in board.

In the 14-pin DIP/SOIC pinouts checked, both ICs use pin 14 for +5 V and pin 7 for ground. The receiver's -5 V is pin 13; the driver's -5 V is pin 11. Verify the exact ordered packages when capturing the symbols. Start with a 100 nF ceramic bypass from each supply pin to ground at each IC; add local bulk capacitance and converter capacitors according to the selected converter's requirements. Keep converter switching currents away from the differential pair and receiver return.

### Negative supply converter recommendation

**Preferred through-hole prototype: ST MC34063ABN in DIP-8, wired as an inverting buck-boost.** It uses the IC's internal switch, one power inductor, a Schottky diode, and ordinary through-hole passives. Start from ST's Figure 17 and use the −5 V component values below. Figure 17 itself is a −12 V / 100 mA example. [ST datasheet, Figure 17 and Table 12](https://www.st.com/resource/en/datasheet/mc34063ab.pdf)

| Part | Starting value for +4.75 to +5.25 V in, −5 V at 100 mA out |
| --- | --- |
| Main inductor L1 | 120 µH power inductor, saturation current at least 1.2 A |
| Rectifier D1 | 1N5819 axial Schottky, or the equivalent in the reference circuit |
| Peak-current resistor | 0.39 Ω, 1%, ½ W |
| Timing capacitor | 1.5 nF C0G |
| Feedback divider | 1.00 kΩ from pin 5 to −5 V and 3.00 kΩ from pin 5 to system ground, both 0.1% |
| Input and output capacitors | 100 µF input and 1000 µF low-ESR output, both rated at least 16 V. The output capacitor's positive lead goes to system ground. |

Pin 4, the regulator's local ground, goes to the negative output as drawn in Figure 17. System ground is the emulator's 0 V. The divider sets the nominal output to −1.25 × (1 + 3.00 / 1.00) = −5.00 V.

Allowing 1.3 V for switch saturation, 0.3 V for current sensing and 0.5 V for the diode, ST's discontinuous-mode equations give an estimated 0.55 A peak switch current at 100 mA output and +4.75 V input. The 0.39 Ω resistor gives an estimated 0.64–0.90 A current-limit threshold using the datasheet's 250–350 mV sense range at 25 °C. These values are for a bench prototype. Check startup, inductor current and ripple across the input range, at idle and at 100 mA. Leave space for an output filter if ripple at the HP receiver requires it. The scope check at the interface ICs should include transmitter switching and confirm that the negative rail stays within −5.25 to −4.75 V in operation.

### Through-hole module alternative

The RECOM RSO-0505S is a regulated, isolated 5 V / 200 mA single-output module in a SIP8 package with 2.54 mm pin spacing. Its 4.5–9 V input range covers the emulator supply. RECOM specifies a 75% rating below 5 V input, giving 150 mA of output capacity before any temperature derating. [RECOM datasheet](https://g.recomcdn.com/media/Datasheet/pdf/.fZTRwgCZ/.td83b6ebb3e53f991f35a/Datasheet-18/RSO.pdf)

Connect pin 2 (+VIN) to the edge connector's +5 V. Connect pin 1 (−VIN) and pin 6 (+VOUT) to signal ground. The isolated output then puts pin 7 (−VOUT) at −5 V relative to signal ground. Leave CTRL (pin 3) open for normal operation and leave pins 5 and 8 unconnected. Reserve a footprint for a 220-ohm, ¼ W preload across the output for standalone testing or if the finished circuit can draw less than the specified 20 mA minimum. This resistor draws about 23 mA at −5 V, so a 100 mA external load plus the preload stays below the 150 mA input-derated rating.

RECOM lists output accuracy as ±2% typical and ripple/noise as 50 mV peak-to-peak. Bench-check the assembled circuit at +4.75 and +5.25 V input, from idle to 100 mA external load. Check startup and ripple at the HP IC pins against their −5.25 to −4.75 V operating range before connecting the controller.

### Earlier surface-mount alternative

The TI TPS63700DRCR is an inductor-based inverting regulator in a 3 mm by 3 mm VSON-10 package. Its 2.7–5.5 V input range covers the emulator's +4.75 to +5.25 V rail. TI provides a −5 V application circuit and load-step results from 45 to 150 mA. [TI application circuit and component guidance](https://www.ti.com/document-viewer/TPS63700/datasheet/application_and_implementation) · [Electrical limits](https://www.ti.com/document-viewer/TPS63700/datasheet/specifications)

The initial component choices are a 4.7 microhenry inductor, a Schottky diode, ceramic input/output capacitors, and a 150-kilohm / 619-kilohm feedback divider (R2 / R3 in the TI drawing). Use 0.1% divider resistors to retain voltage-tolerance margin; check the inductor rating against the maximum switch-current limit, and size the capacitors for effective capacitance at their operating voltage. The datasheet includes additional compensation, filtering, and feed-forward components which must also be captured.

Calculated nominal output is -5.006 V. Combining the specified reference and feedback-voltage limits with 0.1% divider tolerances gives a static range of approximately -5.189 to -4.819 V, before ripple, transients, and board voltage drops. Check the completed circuit at the interface IC pins over +4.75 to +5.25 V input and 0-100 mA load, including startup and transmitter switching. This candidate has not been built or simulated here.

A simple capacitive inverter can deliver the current but does not automatically provide the required voltage tolerance:

| Capacitive option checked | Assessment for this adapter |
| --- | --- |
| [TI LM2776DBVR](https://www.ti.com/lit/ds/symlink/lm2776.pdf) | A 200-mA inverter using three external capacitors. Its output tracks the negative of its input, with a load-dependent loss. Using about 2.2 ohms from its typical room-temperature curve near +5 V, a 100-mA load gives about -4.78 V from +5.0 V, or -4.53 V from +4.75 V. These are illustrative calculations, not guaranteed limits; it cannot meet the full input-range requirement as a simple 1:1 inverter. |
| [LT1054 regulated negative doubler](https://www.analog.com/media/en/technical-documentation/data-sheets/LT1054-1054L.pdf), page 10 | An inductor-free route is possible, but the explicit 100-mA regulated doubler uses two LT1054 ICs and additional diodes/capacitors. Its output accuracy and temperature behavior would also need checking. The basic one-IC inverter loses too much voltage at 100 mA from +5 V. |


### Required transmitter states

`HP_TX_ENABLE_N` names the proposed bus-level request; the selected driver may need the opposite enable polarity. Derive the effective driver enable from that request, valid supplies, and the local force-disable control. Pull the open-collector request toward its inactive state on the adapter and check the connected emulator's power-off behavior.

| Condition | Required differential sender state |
| --- | --- |
| Emulator disconnected, request released, or FPGA configuring/resetting | Disabled |
| Adapter supplies invalid or local force-disable selected | Disabled |
| Selected HP read with an asserted request and valid supplies | Enabled throughout the read, including gaps between pulses |
| HP write, deselection, or idle | Disabled |

The HP FPGA build must qualify the request with selected/read state and explicitly release it during reset. Keep the local force-disable selected during initial circuit tests and while loading or verifying the FPGA image. Check the state with the actual main board: an inactive-state pull-up alone does not establish correct behavior during every power sequence.

### Schematic review milestone

- [x] Capture the 48-contact HP drive edge, emulator edge contacts and mapped nets, and check the schematic netlist against the contact plan.
- [ ] Confirm the physical mating parts, keying, clearance, and edge footprint.
- [ ] Audit the controller and drive termination together; calculate worst-case current, voltages, and resistor dissipation.
- [x] Capture the SN75110A/SN75107A front end, MC34063ABN supply, decoupling and manual transmitter inhibit.
- [x] Capture socketed 316 Ω and 750 Ω command termination and four FM termination shunts. Verify the schematic connections with ERC and a netlist check.
- [ ] Set the carrier dimensions and check part clearance, attachment, and dissipation. Finalize the remaining power footprints and scope test points.
- [ ] Verify polarity and logic thresholds. Add automatic rail and reset qualification for the transmitter.
- [ ] Add scope access and any measured need for pulse shaping; verify that the nominal 60 ns pulses are preserved at the receiving end.
- [ ] Review the schematic and run electrical-rule checks before PCB layout. Then validate both data directions and the disabled state on a prototype.

## Connector names and source references

- **HP P1:** cable plug on Disc Interface 1, part 13210-60004 in the supplied October 1974 manual.
- **HP P2:** cable plug on Disc Interface 2, part 13210-60000.
- **HP P3:** the single drive-end plug of cable 13210-60003. This is the adapter's HP connection.
- **RK J1/J2:** the two 40-pin ribbon headers on the M993GW/A4 paddle, as named in its schematic. These are unrelated to the HP card connectors called J1.
- **A-K1, B-H1, etc.:** emulator bus contact names: A/B identifies the two portions of the paddle; the following name is its contact label. For example, A-K1 corresponds to main-board JA7/JA8 contact K1, and B-H1 to JB7/JB8 contact H1. The two main-board bus slots are electrically equivalent.
- **FPGA pin:** U1 iCE40HX1K TQ144 package pin, verified against the released PCF.

The controller schematics also use **P1 for the computer backplane connector**. HP P1/P2 in this document always mean the cable plugs in table 5-4, which mate with the cards' J1 connectors, not the computer backplane.

Sources checked:

1. [Supplied HP 13210A manual](../Requirements/13210-90003_Oct74_7900intf.pdf): table 5-4, printed page 5-11 / PDF page 42; Interface 1 schematic, PDF pages 34–35; Interface 2 schematic, PDF pages 38–41.
2. [M993GW v3 schematic](../Schematics/RK05_Adapter_Board_M993GW_v3.pdf): signal-to-ribbon and paddle contact assignments.
3. [Main board v2 r03 schematic](../Schematics/RK05_Emulator-Tester_Main_Board_v2_r03.pdf): sheets 1, 2, and 5, including the fifth sector-counter output.
4. [Released FPGA archive](../Source_Code/FPGA_Emulator/Verilog_RK05_Emulator_v2-8.zip): `iCE_em_v2-8/RK05_Emulator_v2-8.pcf`.
5. [Emulator setup instructions](../Setting%20up%20the%20emulator.pdf): either bus slot accepts the A4 paddle; component side faces up. Use the actual connector key/contact markings to establish the mating view.

A machine-readable version of the signal allocation is [HP7900A_Adapter_Pin_Map.csv](HP7900A_Adapter_Pin_Map.csv). The original connector pin assignments and the proposed reassignment are distinct: HP P3 and existing RK/FPGA pin locations come from the documents; their connection to one another is the new design proposed here.

## Controller to emulator: direct logic signals

These thirteen signals connect from P3 to the existing emulator input paths. Provide the appropriate HP end-of-line termination on the adapter. They do not need differential transceivers.

| HP signal | HP cable P1 | HP cable P2 | **HP P3** | Emulator contact | **RK ribbon** | Existing FPGA port | U1 pin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Outbus 0 | 18 | V | **2** | A-K1 | **J2-20** | `BUS_CYL_ADD_L[0]` | 136 |
| Outbus 1 | 19 | W | **A** | A-D1 | **J2-4** | `BUS_CYL_ADD_L[1]` | 122 |
| Outbus 2 | 20 | X | **S** | A-L1 | **J2-24** | `BUS_CYL_ADD_L[2]` | 137 |
| Outbus 3 | 21 | Y | **3** | A-C1 | **J2-2** | `BUS_CYL_ADD_L[3]` | 121 |
| Outbus 4 | — | 18 | **H** | A-F1 | **J2-8** | `BUS_CYL_ADD_L[4]` | 129 |
| Outbus 5 | 22 | Z | **J** | A-J1 | **J2-16** | `BUS_CYL_ADD_L[5]` | 135 |
| Outbus 6 | 23 | AA | **K** | A-E1 | **J2-6** | `BUS_CYL_ADD_L[6]` | 128 |
| Outbus 7 | 24 | BB | **D** | A-H1 | **J2-12** | `BUS_CYL_ADD_L[7]` | 134 |
| Select 1 / DS0 | T | — | **F** | A-J2 | **J2-18** | `BUS_SEL_DR_L[0]` | 101 |
| Select 2 / DS1 | S | — | **E** | A-K2 | **J2-22** | `BUS_SEL_DR_L[1]` | 102 |
| Set Cylinder | — | 19 | **C** | B-H1 | **J1-5** | `BUS_STROBE_L` | 88 |
| Set Head and Sector | — | 17 | **B** | B-M2 | **J1-21** | `BUS_HEAD_SELECT_L` | 93 |
| Control | 13 | P | **1** | B-R1 | **J1-31** | `BUS_RD_GATE_L` | 90 |

Where both P1 and P2 are listed, the original cable already connects both contacts to the same P3 net. These are multiplexed/shared controller nets, not two extra adapter inputs. The FPGA receives only the one signal at P3. HP head and sector selection is latched from Outbus; no separate additional head-address wire is required.

The intended HP aliases are `HP_OUTBUS_N[7:0]`, `HP_SELECT_N[1:0]`, `HP_SET_CYLINDER_N`, `HP_SET_HEAD_N`, and `HP_CONTROL_N`. Existing FPGA port names can remain for the pin constraints while the HP RTL uses those aliases internally. Preserve HP active-low logic through the non-inverting input buffers.

## Emulator to controller: direct logic signals

These nine signals use existing bus output drivers. Each Inbus line carries status or attention according to the HP query; it is no longer a sector-counter output in the HP build.

| HP signal | HP cable P1 | **HP P3** | Emulator contact | **RK ribbon** | Existing FPGA port | U1 pin |
| --- | --- | --- | --- | --- | --- | --- |
| Inbus 0 | 4 | **V** | B-L1 | **J1-15** | `BUS_SEC_CNTR_L[0]` | 79 |
| Inbus 1 | 5 | **W** | A-P2 | **J2-32** | `BUS_SEC_CNTR_L[1]` | 52 |
| Inbus 2 | H | **T** | B-K2 | **J1-13** | `BUS_SEC_CNTR_L[2]` | 63 |
| Inbus 3 | 8 | **U** | B-J1 | **J1-9** | `BUS_SEC_CNTR_L[3]` | 81 |
| Inbus 4 | 10 | **R** | A-B1 | **J2-1** | `BUS_SEC_CNTR_L[4]` | 73 |
| Drive Ready | M | **X** | B-N1 | **J1-23** | `BUS_FILE_READY_L` | 62 |
| Access Ready | N | **P** | A-H2 | **J2-14** | `BUS_RWS_RDY_L` | 107 |
| Sector Pulse | V | **M** | B-N2 | **J1-25** | `BUS_SEC_PLS_L` | 64 |
| Sector Compare | U | **N** | A-R2 | **J2-34** | `BUS_ADDRESS_ACCEPTED_L` | 106 |

The intended aliases are `HP_INBUS_N[4:0]`, `HP_DRIVE_READY_N`, `HP_ACCESS_READY_N`, `HP_SECTOR_PULSE_N`, and `HP_SECTOR_COMPARE_N`.

For the SN75451 devices shown in the schematic, tied logic inputs give a low bus output when the FPGA output is low; a high FPGA output releases it. Other SN7545x variants can change this relationship, as the source comments acknowledge. Confirm the populated driver family before fixing the HP output equations. The HP controller already has receiving-end bias/termination on these lines; account for that rather than indiscriminately adding another full terminator.

**Inbus 4 uses RK J2 pin 1.** RK J1 pin 2 is a different net, the tester's fifth-sector input. They must not be confused.

## Bidirectional FM pair and adapter logic

Keep the HP pair names **Data 1** and **Data 2** until the differential circuit's polarity is established; the cable table alone does not define a modern transceiver's A/B or +/− convention.

| HP data conductor | Origin on HP interface 2 | **HP P3** | Adapter connection |
| --- | --- | --- | --- |
| Data 1 | P2-21 | **Y** | One conductor of both differential receiver input and differential sender output |
| Data 2 | P2-20 | **Z and 22** | Other conductor of both differential receiver input and differential sender output |

**P3-22 is tied to P3-Z in the HP cable; it is not ground.** Maintain that net and verify continuity. These contacts go only to the compatible differential front end, never directly to RK logic inputs or outputs.

The adapter's three single-ended logic connections are:

| Adapter function | Emulator contact | **RK ribbon** | Existing FPGA port | U1 pin | Proposed HP alias |
| --- | --- | --- | --- | --- | --- |
| Receiver output to emulator | A-F2 | **J2-10** | `BUS_WT_DATA_CLK_L` | 99 | `HP_FM_RX_N` |
| Sender pulse input from emulator | B-S2 | **J1-37** | `BUS_RD_DATA_L` | 58 | `HP_FM_TX_N` |
| Sender enable from emulator | B-K1 | **J1-11** | `BUS_WT_CHK_L` | 80 | `HP_TX_ENABLE_N` |

```text
HP P3-Y  ----+---- receiver input 1
            +---- sender output 1

HP P3-Z  ---+---- receiver input 2
HP P3-22 ---+---- sender output 2

receiver logic output ---------- RK J2-10 ---> FPGA pin 99
sender logic pulse input <------ RK J1-37 <--- FPGA pin 58
sender enable interface <------- RK J1-11 <--- FPGA pin 80
```

The KiCad draft uses SN75110A channel 1 and SN75107A channel 1. The data pair follows the drive A10 schematic, Figure 5-34. Data 1 goes to the transmitter's 1Z and receiver's 1B, and Data 2 goes to 1Y and 1A. Check end-to-end pulse polarity with the actual controller. The transmitter uses the CD74ACT02E to translate the active-low request into an active-high enable. Keep JP1 open during initial power-up, reset and programming. The HP FPGA must assert the request throughout a selected read and release it for writes and deselection. It can ignore receiver echo during reads.

## HP drive edge and original cable

J1 represents the male PCB edge that mates directly with female P3 on the HP 13210-60003 cable. It uses the original 24 contact positions per face. Table 5-4 of the [13210A manual](../Requirements/13210-90003_Oct74_7900intf.pdf#page=42) identifies the two contact banks as `1–24` and `A–BB`. The KiCad symbol uses these labels as pin IDs. Its columns show the electrical assignments. Determine the physical face and direction from the actual cable or drive board before making the edge footprint.

The [7900A drive manual](../Requirements/07900-90002_7900A_Disc_Drive_Operating_and_Service_Manual_Oct74.pdf), §2-15 and Figure 5-13, places the controller cable at the A17 interface extender. The rear deck parts list identifies the extender PCB as HP **07900-80015**. For the drive's internal XA17 receptacle, HP lists **1251-2025**, Cinch **252-24-30-340**, a 48-contact card-edge socket. The [Cinch 252-series catalog data](https://ftpmirror.your.org/pub/misc/bitsavers/pdf/alliedElectronics/catalogs/1976_Allied_Electronics_Catalog.pdf) give **0.156 in (3.9624 mm) contact spacing** and nominal **1/16 in (1.59 mm) board thickness**. That is a starting point for the cable-facing geometry. At that pitch, the first-to-last contact center span would be 91.14 mm. Before assigning a PCB footprint, measure that span, board thickness, key position and width, insertion depth, pad dimensions, and hood clearance on the original P3 plug or A17 mating edge. Record which face carries contact 1 and which carries A.

P3 carries **24 distinct signals**. The 13 controller outputs, nine emulator outputs, and two FM conductors use 25 contacts because Data 2 appears at both `22` and `Z`. The 18 returns and two shield contacts bring the total to **45 wired contacts**. Contacts `23`, `L`, and `AA` are unconnected. The original cable and its P1/P2 controller end can be reused intact.

## Every P3 contact, including returns and unused positions

The following transcription is from the supplied cable table. It uses contact labels, not an assumed front-view drawing.

| Numeric contact | Function | Lettered contact | Function |
| --- | --- | --- | --- |
| 1 | Control | A | Outbus 1 |
| 2 | Outbus 0 | B | Set Head and Sector |
| 3 | Outbus 3 | C | Set Cylinder |
| 4 | Common | D | Outbus 7 |
| 5 | Common | E | Select 2 / DS1 |
| 6 | Common | F | Select 1 / DS0 |
| 7 | Common | H | Outbus 4 |
| 8 | Common | J | Outbus 5 |
| 9 | Common | K | Outbus 6 |
| 10 | Common | L | Not connected |
| 11 | Common | M | Sector Pulse |
| 12 | Common | N | Sector Compare |
| 13 | Common | P | Access Ready |
| 14 | Common | R | Inbus 4 |
| 15 | Common | S | Outbus 2 |
| 16 | Common | T | Inbus 2 |
| 17 | Common | U | Inbus 3 |
| 18 | Common | V | Inbus 0 |
| 19 | Common | W | Inbus 1 |
| 20 | Common | X | Drive Ready |
| 21 | Common | Y | Data 1 |
| 22 | Data 2, tied to Z | Z | Data 2, tied to 22 |
| 23 | Not connected | AA | Not connected |
| 24 | Shield | BB | Shield |

Connect **P3 contacts 4–21** to adapter signal ground and emulator signal ground. Use the available return contacts to keep the signal paths short. Preserve the cable's shield connection at **24/BB** and determine the appropriate enclosure/chassis bond on the mockup; keep shield and signal-common labels distinct in the drawing.

At the M993GW headers, ground is available at **RK J1 even pins 4–38** and **RK J2 odd pins 3–39**. RK J2-1 is Inbus 4 in this design, and RK J1-2 is the separate tester input: neither is a ground contact. The two 40-pin headers provide no adapter power supply. Power the active adapter from a defined local supply with a common signal-ground return; do not obtain power from a guessed HP contact.

Leave unused RK signal contacts unwired on the adapter, with the HP FPGA build ignoring those inputs. Do not add the DEC M930 terminator by default: the HP input termination and the short single-ended adapter paths need a deliberate termination arrangement, rather than an additional unexamined DEC load.

## Source discrepancies and mockup verification

The October 1974 table lists P1-J as connected to P3-U, while its P3-U row lists only P1-8. The controller schematic identifies Inbus 3 at Interface 1 J1-8. The proposed adapter uses the unambiguous **P3-U Inbus 3** net and does not require changing P1-J. Record actual cable continuity if this comes up during diagnosis; retaining the real cable avoids having to resolve that discrepancy to construct a new controller-side harness.

The HP controller drawings' references to the original drive's internal A17J1 contacts are a different numbering context from cable P3. Use P3 labels at the actual mating connector. Likewise, RK ribbon pin numbers above are those of the M993GW **v3** headers, not the Berg letter labels or the tester A6 adapter, whose wiring differs.

Before applying power, continuity-check the P3-to-RK wiring against these tables, establish the actual connector mating view, verify the data-pair duplicate contact, and check for signal-to-ground shorts. Identify the M993GW header pin-1 markings; J1 mostly carries signals on odd pins, while J2 mostly carries them on even pins. Then use an input/output test bitstream to verify each assigned path and the sender-disabled state before enabling normal HP operation. This pin allocation has been checked against the documents and PCF, but has not been electrically tested on the mockup.

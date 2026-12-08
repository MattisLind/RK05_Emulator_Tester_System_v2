# RK05 Emulator/Tester System v2

![Finished Emulator](https://github.com/user-attachments/assets/a5d5110d-fa6c-41bd-b9b7-0f5a37e94339)

The RK05 Emulator/Tester v2 system consists of a main unit, cables, a terminator, and a power supply. Version 2 supports drives with up to 32 sectors per track. The DEC RK05 supports up to 16 sectors, while some members of the Diablo Series 30 family support up to 32.

The main unit can function as an RK05 disk drive emulator or an RK05 disk drive tester, depending on the Raspberry Pi Pico firmware and FPGA configuration. The RK05 emulator functions have been rigorously tested. The tester has been used to test the emulator; full drive tester functionality remains incomplete.

For RK05 operation, the main unit uses the same cables and terminators as a real RK05 disk drive.

## HP 7900A emulation in development

The project is being extended to emulate an **HP 7900A disc drive connected to an HP 13210A controller**, reusing the existing emulator main board, FPGA, SDRAM, Pico, and SD storage where electrical testing and FPGA resource checks permit.

The target is one complete drive with both its fixed disc and removable cartridge: 203 cylinders, four heads, 24 sectors per track, and 128 sixteen-bit data words per sector. Its 2.5 Mbit/s FM interface requires an active electrical adapter and dedicated HP FPGA/Pico support.

**Status as of 30 November 2026.** The draft adapter schematic captures the through-hole −5 V regulator, HP transceiver, socketed command termination, four FM termination shunts, and the 48-contact drive edge for the original HP cable. Board layout, bench validation, and HP firmware remain open.

### Planned hardware connection

The original HP cable's dual P1/P2 plug connects to the controller. Its female P3 drive plug slips directly onto the adapter's HP-compatible PCB edge.

```mermaid
flowchart LR
    C[HP 13210A controller cards] <--> D[Original dual plug P1/P2 and HP cable]
    D <--> P[Drive-end P3 connector]
    P <--> A[Active HP adapter]
    A <--> E[RK05 emulator with HP FPGA/Pico support]
```

The intended finished adapter plugs into the emulator's female edge connector. The documented prototype uses an existing M993GW/A4 paddle in that socket and two 40-pin ribbon cables to a separate active adapter. The draft schematic maps the direct plug-in board's contacts. The edge footprint and mechanical fit still need verification.

The adapter converts the HP bidirectional differential data pair and routes command, status, and FM logic through the emulator's existing bus buffers to the FPGA. The Pico uses the existing SPI, command interrupt, and reset connections to the FPGA for control and image handling. See the [FPGA and Pico signal allocation](design_notes/HP7900A_Development_Plan.md#fpga-and-pico-signal-allocation).

The emulator edge connector provides +5 V on contact A2 of each A/B section. The direct plug-in adapter can use that supply, subject to a current-budget check, and generate the required -5 V locally. The existing M993GW paddle leaves those power contacts unconnected, so the ribbon-connected prototype needs a separate power connection.

### Work remaining

| Area | Current state and next work |
| --- | --- |
| Electrical interface | Review FM polarity, loading, logic levels, and −5 V regulation. Add automatic transmitter inhibition during power-up and reset, and scope test points. |
| Adapter board | Verify the geometry of both mating edges, define their footprints and the board outline, and reserve clearance for the plug-in resistor carriers. |
| FPGA | Implement HP commands/status, four-head addressing, sector comparison, and 2.5 Mbit/s FM receive/transmit timing; verify fit and timing. |
| Pico and images | Keep Pico 1 for initial bring-up. Define the HP SPI registers and SDRAM addressing for both firmware and FPGA, and add HP image handling for all four heads and 24 sectors. Pico 2 is an optional module upgrade. |
| Validation | Test the adapter's electrical paths, run HP selection/seek/read/write diagnostics, verify SD save/reload, and demonstrate an operating-system boot. |

The next hardware milestone is a bench check of the adapter's supply, data pulse polarity and timing, and transmitter inhibit during power sequencing.

### Design documents

- [HP 7900A / 13210A compatibility feasibility study](design_notes/HP7900A_13210_Feasibility_Study.md)
- [HP adapter wiring and schematic completion checklist](design_notes/HP7900A_Adapter_Wiring.md)
- [Draft adapter schematic (KiCad)](Schematics/HP7900A_Adapter/HP7900A_Adapter.kicad_sch) and [PDF drawing](Schematics/HP7900A_Adapter/HP7900A_Adapter.pdf)
- [Machine-readable adapter pin map](design_notes/HP7900A_Adapter_Pin_Map.csv)
- [Development and diagnostic plan](design_notes/HP7900A_Development_Plan.md)
- [HP 13210A interface manual](Requirements/13210-90003_Oct74_7900intf.pdf)
- [HP 7900A drive operating and service manual](Requirements/07900-90002_7900A_Disc_Drive_Operating_and_Service_Manual_Oct74.pdf)

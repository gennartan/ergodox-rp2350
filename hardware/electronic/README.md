# Electronic Hardware

This folder contains the KiCad projects and production outputs for the
electronic part of the ErgoDox Custom split keyboard.

The RP2350 is clearly overkill for a keyboard controller. It was chosen
intentionally as part of the project goal: learning more about KiCad, PCB
design, and electronic development in general, rather than optimizing for the
simplest possible keyboard hardware.

The keyboard is built as two independent halves:

- `LeftHand`: PCB and schematic for the left half.
- `RightHand`: PCB and schematic for the right half.
- `ErgoDoxCustom`: shared/root KiCad project files used by the design.
- `production/v1`: generated fabrication outputs for the first hardware
  revision, split by hand.

Each hand scans its local switches and exposes the split communication
connector. The firmware selects whether the build represents the left or right
hand, then labels key events before sending them to the keyboard runtime.

## Split Structure

The keyboard uses one USB-connected half and one secondary half. Since each half
has USB capabilities, each hand can act as the master (and this can optimize
cable management).

The USB-connected half enumerates as the USB HID keyboard. It handles its own
key events locally and receives key events from the other half over UART.

The secondary half scans its local keys and forwards raw key events over the
split UART link. It does not need to enumerate as a USB keyboard during normal
operation.

Both halves therefore need:

- local key switch inputs;
- power rails for the controller and peripherals;
- UART TX/RX wiring between the two halves;
- a common ground between the two halves.

### Split UART assembly

The split USB-C port `J2` carries UART on the cable's D− and D+ conductors.
Populate two 220 Ω 0805 resistors per PCB (1%, LCSC C17557). Use the matching KiCad 10 assembly
variant for both BOM and component position exports, with DNP parts excluded.

| PCB | Assembly variant | Fit | J2 D− | J2 D+ |
| --- | --- | --- | --- | --- |
| `LeftHand`, `ErgoDoxCustom` | `LeftHand` | R91, R92 | RX (R91) | TX (R92) |
| `RightHand` | `RightHand` | R93, R94 | TX (R93) | RX (R94) |

The default variant leaves all four links unpopulated. Fit only one pair per
board. To swap a board's UART assignment, remove its fitted pair before
installing the other pair.

Each UART signal passes through 440 Ω in total, one resistor at each end.
These resistors limit data-line contention. J2 still connects directly to
shared VBUS and can backfeed a USB port. Use J2 only between keyboard halves.

## Connector ESD protection

Fit eight [TI TPD1E05U06DPYR](https://www.ti.com/lit/ds/symlink/tpd1e05u06.pdf)
devices per hand (LCSC C436349, DPY package). Check polarity in the assembly
preview. Pin 1 connects to the protected line and pin 2 connects to ground.

| Port | D+ | D− | CC1 | CC2 | Power |
| --- | --- | --- | --- | --- | --- |
| J1 host | U6 | U7 | U8 | U9 | U10 on local USB_IN |
| J2 split | U11 | U12 | Unused | Unused | U13 on shared VBUS |

These devices clamp electrostatic transients. They cannot block sustained
overvoltage or reverse current, or limit inrush when connecting a second hand.

## Local host power detection

The shared power schematic senses J1 `USB_IN` before U5 and D15. Q1
(2N7002, C8545) has its source grounded and its gate pulled down by
R101 (10 kΩ, C25744). R102 (4.7 kΩ, C25900) pulls the drain up to
3.3 V. The drain drives `VBUS_N` on U1 pin 54 (GPIO43).

Enable `CONFIG_ERGODOX_VBUS_DETECT=y` in the firmware for **both**
hands only after fitting the detector. Leave it disabled on earlier
boards. At boot the firmware waits 50 ms for C25 to discharge through
R101, then reads GPIO43 without internal pulls. A low level selects USB
and split RX even if enumeration takes longer than 1.5 s. A high level
selects split TX and skips USB, including the configurator boot chord.

Connect J2 before power and use one J1 host at a time. To change hands,
power down and restart the pair. This detector senses supply presence
at boot. It cannot detect a data-only switch that maintains VBUS.

For bring-up, check both feed directions with a current-limited supply.
On the powered J1 side expect about 5 V at Q1 gate and near 0 V at the
drain. On the split-powered side expect a discharged gate and about
3.3 V at the drain. Check the inactive side after warm-up for leakage
through D15 and U5. Confirm that GPIO43 stays high there during a reset.

## Cherry MX switch clearance

The shared hot-swap footprint defines a 16.10 mm square courtyard centered on
the switch stem, with 0.25 mm clearance on each side of the 15.60 mm housing.
Place the hot-swap footprint on the back of the PCB so the housing courtyard
appears on the front and the socket courtyard appears on the back.

Run KiCad DRC after placement. Front-side components overlapping the switch
housing courtyard are errors. Components require courtyards for this check.
The bare mounting-hole footprint (H99) is exempt from the courtyard requirement.

## Left Hand

The left-hand hardware lives in:

- `LeftHand.kicad_pro`
- `LeftHand.kicad_sch`
- `LeftHand.kicad_pcb`
- `production/v1/LeftHand`

The left and right hands each provide key inputs, controller power, USB, and
UART split communication.

## Right Hand

The right-hand hardware lives in:

- `RightHand.kicad_pro`
- `RightHand.kicad_sch`
- `RightHand.kicad_pcb`
- `production/v1/RightHand`

The right hand is the matching half of the split keyboard. In the current
firmware layout it can also act as the USB-connected half, receiving split
events from the other side and sending the final HID report to the host.

## Changes Since v1

- The split USB-C connector (`J2`) uses `VBUS` on all layouts. The left-hand
  and generic layouts previously connected its power pads to `+3.3V`.
- The indicator LED circuit was removed from the shared schematic and the
  right-hand PCB while the driver is redesigned. The four former LED GPIOs
  are marked unconnected in the schematic.

## Production Notes

The v1 production files were prepared for JLCPCB assembly. The component
references in the BOM are therefore aligned with JLCPCB/LCSC part references,
which makes the files easier to reuse or audit when preparing another order.

As a rough reference point, producing five assembled left-hand PCBs was
estimated at about 90 EUR for this revision (5 parts ordered) excluding
the cherry-mx switch to buy separately.

Before ordering boards, regenerate and review the production files for both
hands:

- BOM CSV;
- component positions CSV;
- designators CSV;
- IPC netlist;
- fabrication ZIP.

Keep the production output grouped by hardware revision so that each ordered
PCB set can be traced back to the exact KiCad state used to generate it.

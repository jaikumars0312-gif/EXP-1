## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name: | jaikumar saravanan  | **Reg. No.: 26016813 |  |
|---|---|---|---|
| **Date: 3/12/2026 | | **Batch: 26ODJ121 | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1401" height="1600" alt="kvl" src="https://github.com/user-attachments/assets/c8b1f0ef-fd3d-431c-8b48-8d35c0bc26b2" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1384" height="1534" alt="kcl" src="https://github.com/user-attachments/assets/5e94fdd3-44dc-41db-b774-39f1f7739799" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d4a0eb7f-1c48-421c-a8b5-ba25093f2145" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation


<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/847a0d78-d281-4016-8eb0-f195c76a7d0f" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1508" height="970" alt="kvl table" src="https://github.com/user-attachments/assets/a9de095d-2108-4eb8-bc9a-2b1ccf00c2cc" />


### B. KCL – Current measurements

<img width="1280" height="656" alt="kcl table" src="https://github.com/user-attachments/assets/23a8a023-562a-4d6c-90bd-263a83814b0d" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.



<img width="1408" height="1348" alt="cal 1" src="https://github.com/user-attachments/assets/dfa17ce8-c8c5-47da-8ac4-1e5ea07b3dd0" /><img width="1462" height="678" alt="WhatsApp Image 2026-12-05 at 7 22 25 PM (1)" src="https://github.com/user-attachments/assets/cf16a3f8-dce6-4877-b1af-322cdd936d9c" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="1004" height="1334" alt="cal2" src="https://github.com/user-attachments/assets/6a32332e-b7bc-47ba-940a-6e0c27de788a" />

<img width="1256" height="1500" alt="WhatsApp Image 2026-12-05 at 7 27 01 PM (1)" src="https://github.com/user-attachments/assets/d98d4cca-0d91-4674-9b8b-ad753bad7eeb" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

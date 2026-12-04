## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |  | **Reg. No.:** |  |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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
<img width="1600" height="1434" alt="WhatsApp Image 2026-12-02 at 9 22 05 AM" src="https://github.com/user-attachments/assets/92657b66-c651-46e6-9119-46750df70bb5" />


### B. KCL circuit diagram

<img width="1600" height="1517" alt="WhatsApp Image 2026-12-02 at 9 22 06 AM" src="https://github.com/user-attachments/assets/63a6068b-b93b-4c61-b12d-1fcf5b21ba89" />


## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1042" height="480" alt="Screenshot 2026-12-04 124714" src="https://github.com/user-attachments/assets/d9865bbe-a34e-47c6-b6a8-f63401429fd8" />


### B. KCL simulation


## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1600" height="664" alt="WhatsApp Image 2026-12-02 at 9 22 06 AM (1)" src="https://github.com/user-attachments/assets/8de4f10f-b3f0-492a-acbe-3797ba854b3b" />

### B. KCL – Current measurements
<img width="1600" height="724" alt="WhatsApp Image 2026-12-02 at 9 22 06 AM (2)" src="https://github.com/user-attachments/assets/f3f2ce08-27df-41f1-b127-3cb29ae55c24" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 59 58 PM" src="https://github.com/user-attachments/assets/9d643310-2a06-4b38-9f6a-cc467fd9d3d4" />


### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 7 59 58 PM (1)" src="https://github.com/user-attachments/assets/f59fb6f1-d9fe-4064-8f0e-080f1ab6935b" />

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.

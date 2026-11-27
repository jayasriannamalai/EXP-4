# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| JAYASRI A| | 26014582| |
|---|---|---|---|
| 27.11.2026 | | 26ODJ084 | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter
<img width="913" height="528" alt="image" src="https://github.com/user-attachments/assets/7c5794ce-fb09-4222-bc58-2975c40aef12" />

*[ Insert the half wave rectifier without filter circuit diagram here ]*

**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter
<img width="881" height="520" alt="image" src="https://github.com/user-attachments/assets/09c89ad4-2caa-48f8-9f1f-dfebee115963" />

*[ Insert the half wave rectifier with filter circuit diagram here ]*

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter
<img width="967" height="559" alt="image" src="https://github.com/user-attachments/assets/a709cfe0-85ac-4d86-a42d-fe1ab7a66823" />

*[ Insert the full wave bridge rectifier without filter circuit diagram here ]*

**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter
<img width="850" height="501" alt="image" src="https://github.com/user-attachments/assets/3ac8f27b-a6d2-40dc-af25-2af156c57e7b" />

*[ Insert the full wave bridge rectifier with filter circuit diagram here ]*

**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform
<img width="1057" height="512" alt="image" src="https://github.com/user-attachments/assets/057030b2-b59b-4279-b9a0-62965bda58fb" />
<img width="1600" height="781" alt="image" src="https://github.com/user-attachments/assets/638f6dd8-e61c-425d-b9df-d066098b9024" />

*[ Paste the Proteus half wave rectifier without filter waveform screenshot here ]*

**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform
<img width="868" height="488" alt="image" src="https://github.com/user-attachments/assets/4bf0cc35-02a3-4c04-838f-9df7fece883a" />
<img width="1592" height="760" alt="image" src="https://github.com/user-attachments/assets/8a676c17-6eff-42ef-83a5-afb968563bda" />

*[ Paste the Proteus half wave rectifier with filter waveform screenshot here ]*

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="906" height="498" alt="image" src="https://github.com/user-attachments/assets/91e1b7e9-1a2b-42c9-abd2-2993d60ecca3" />
<img width="750" height="396" alt="image" src="https://github.com/user-attachments/assets/35c105ed-6fbb-49ab-856b-0cc4c94d50f7" />

*[ Paste the Proteus full wave bridge rectifier without filter waveform screenshot here ]*

**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="905" height="530" alt="image" src="https://github.com/user-attachments/assets/f8ca5e24-9d39-476c-973f-27ddbec2c710" />
<img width="757" height="406" alt="image" src="https://github.com/user-attachments/assets/a1c40616-aaca-4df2-aeab-5337b6f3a3a2" />

*[ Paste the Proteus full wave bridge rectifier with filter waveform screenshot here ]*

**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.

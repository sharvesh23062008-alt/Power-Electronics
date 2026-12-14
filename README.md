
# Experiment 4: Half-Wave and Full-Wave Rectifiers and Zener Diode Voltage Regulator

## Aim:
1. To construct and study the characteristics of half-wave and full-wave rectifiers with and without filters.
2. To calculate the ripple factor and rectification efficiency of half-wave and full-wave rectifiers.
3. To implement a voltage regulator using a Zener diode for variable load conditions and verify its voltage regulation.

## Apparatus Required:

| Sl. No. | Apparatus | Specification | Quantity |
|---|---|---|---|
| 1 | Regulated Power Supply | (0-30)V | 1 no. |
| 2 | Step-down Transformer | As per circuit requirement | 1 no. |
| 3 | Diodes | 1N4007 | 4 nos. |
| 4 | Zener Diode | As per circuit requirement | 1 no. |
| 5 | Resistors | As per circuit diagram | Few |
| 6 | Capacitors | As per circuit diagram | Few |
| 7 | Ammeter | Suitable range | 1 no. |
| 8 | Voltmeter | Suitable range | 1 no. |
| 9 | CRO / DSO | Suitable range | 1 no. |
| 10 | Breadboard | - | 1 no. |
| 11 | Connecting Wires | - | Few |

## Procedure:

### A. Half-Wave Rectifier Without Filter

1. Connect the circuit as per the half-wave rectifier circuit diagram without a filter capacitor.
2. Switch ON the AC supply and apply the required input voltage.
3. Observe the input and output waveforms using CRO/DSO.
4. Measure the DC output voltage and load current.
5. Calculate the ripple factor and rectification efficiency.
6. Record the observed values in the tabular column.

### B. Half-Wave Rectifier With Filter

1. Connect a capacitor across the load resistor as shown in the circuit diagram.
2. Switch ON the supply and apply the required input voltage.
3. Observe the output waveform using CRO/DSO.
4. Measure the DC output voltage and ripple voltage.
5. Calculate the ripple factor and efficiency.
6. Compare the results with the rectifier without a filter.

### C. Full-Wave Rectifier Without Filter

1. Connect the full-wave rectifier circuit using the required diodes.
2. Switch ON the AC supply and apply the required input voltage.
3. Observe the output waveform using CRO/DSO.
4. Measure the DC output voltage and load current.
5. Calculate the ripple factor and rectification efficiency.
6. Record the measured values.

### D. Full-Wave Rectifier With Filter

1. Connect a capacitor across the load resistor.
2. Switch ON the supply and apply the required input voltage.
3. Observe the filtered output waveform using CRO/DSO.
4. Measure the DC output voltage and ripple voltage.
5. Calculate the ripple factor and rectification efficiency.
6. Compare the results with the rectifier without a filter.

### E. Zener Diode Voltage Regulator for Variable Load

1. Connect the Zener diode voltage regulator circuit as per the circuit diagram.
2. Connect the Zener diode in reverse bias across the load resistor.
3. Switch ON the DC power supply and apply the required input voltage.
4. Measure the output voltage across the load resistor.
5. Vary the load resistance gradually and record the corresponding output voltage and load current.
6. Observe the voltage regulation characteristics under different load conditions.
7. Verify that the output voltage remains approximately constant within the Zener diode's regulation range.

## Formula Used:

### 1. Ripple Factor

Ripple factor is the ratio of the RMS value of the AC component to the DC component of the rectifier output.

\[
r = \frac{V_{AC(rms)}}{V_{DC}}
\]

### 2. Rectification Efficiency

\[
\eta = \frac{P_{DC}}{P_{AC}}\times 100
\]

Where,

\[
P_{DC}=V_{DC}\times I_{DC}
\]

\[
P_{AC}=V_{AC(rms)}\times I_{AC(rms)}
\]

### 3. Theoretical Ripple Factor

| Rectifier | Without Filter |
|---|---|
| Half-Wave Rectifier | 1.21 |
| Full-Wave Rectifier | 0.482 |

For capacitor filter circuits, approximate ripple factors are:

**Half-Wave Rectifier:**

\[
r \approx \frac{1}{2\sqrt{3}fR_LC}
\]

**Full-Wave Rectifier:**

\[
r \approx \frac{1}{4\sqrt{3}fR_LC}
\]

Where,

- \(f\) = Supply frequency
- \(R_L\) = Load resistance
- \(C\) = Filter capacitance

### 4. Theoretical Rectification Efficiency

| Rectifier | Maximum Efficiency |
|---|---|
| Half-Wave Rectifier | 40.6% |
| Full-Wave Rectifier | 81.2% |

### 5. Zener Diode Voltage Regulation

\[
V_{out}\approx V_Z
\]

\[
I_L=\frac{V_{out}}{R_L}
\]

\[
I_S=\frac{V_{in}-V_Z}{R_S}
\]

\[
I_Z=I_S-I_L
\]

Where,

- \(V_Z\) = Zener breakdown voltage
- \(V_{in}\) = Input voltage
- \(V_{out}\) = Output voltage
- \(R_S\) = Series resistance
- \(R_L\) = Load resistance
- \(I_Z\) = Zener current
- \(I_L\) = Load current



## Simulation and results:
## Half wave rectifier 
Circuit Diagram 
<img width="462" height="320" alt="Screenshot 2026-12-11 071112" src="https://github.com/user-attachments/assets/5c626466-eda0-4e5f-9e28-6c9e72570d68" />
Input 
<img width="1906" height="390" alt="Screenshot 2026-12-11 071103" src="https://github.com/user-attachments/assets/41aac5c4-3a43-4466-998f-8877e513452b" />
Output
<img width="1915" height="405" alt="image" src="https://github.com/user-attachments/assets/a089d4ce-a3f3-4450-8e2e-cd4be85d497b" />

## Full wave rectifier
Circuit Diagram
<img width="1542" height="707" alt="Screenshot 2026-12-12 065518" src="https://github.com/user-attachments/assets/8e9dcfbe-560b-4b00-8c42-f43d53fb730f" />
Input 
<img width="1895" height="386" alt="Screenshot 2026-12-12 065652" src="https://github.com/user-attachments/assets/870bf1c2-4c63-493a-850f-beaf56cc1e89" />
Output 
<img width="1903" height="417" alt="Screenshot 2026-12-12 065711" src="https://github.com/user-attachments/assets/07a00f56-bbd3-4c27-8848-ffc1bf99b911" />

## Result:

The half-wave and full-wave rectifier circuits were constructed and studied with and without filter capacitors. The output waveforms were observed, and the ripple factor and rectification efficiency were calculated. It was observed that the full-wave rectifier provides better rectification efficiency and lower ripple compared to the half-wave rectifier. The filter capacitor reduces the ripple content and produces a smoother DC output.

The Zener diode voltage regulator was implemented successfully for variable load conditions. It was observed that the output voltage remained approximately constant within the specified operating range, verifying the voltage regulation property of the Zener diode.

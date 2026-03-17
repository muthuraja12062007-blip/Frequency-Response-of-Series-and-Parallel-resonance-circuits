# Frequency-Response-of-Series-and-Parallel-resonance-circuits
AIM:
To study the behavior of series and parallel RLC circuits at resonance and to 
determine the resonant frequency, bandwidth and Q of the given RLC circuit using 
Multisim Simulator.



![WhatsApp Image 2026-03-17 at 8 28 08 PM](https://github.com/user-attachments/assets/5172a2da-a62e-4a27-877c-e4d321da7ae5)



THEORY:
A resonant circuit, also called a tuned circuit consists of L and C. Resonant circuits 
allow us to select a desired signal from the vast number of signals that are around us at 
any time. A network is in resonance, when the voltage and current are in phase and the 
input impedance of the network is purely resistive. Considering the Parallel RLC 
circuit, the steady-state admittance offered by the circuit is:
Y = 1/R + j(ωC-1/ωL)
Resonance occurs when the voltage and current at the input terminals are in phase. 
This corresponds to a purely real admittance, so that the necessary condition is given
by ωC-(1/ωL) = 0
The resonant condition may be achieved by adjusting L,C or ω . Keeping L and C 
constant, the resonant frequency ω0 is given by:
ω0 = 1/√LC
fo = 1/2π√LC
Frequency Response is a plot of output voltage or current of a resonance circuit as function of frequency. The response reaches a maximum value in the vicinity of the 
natural resonant frequency, and then drops again to zero as f becomes infinite .The frequency response is shown in figure 2.The two additional frequencies f 1 and f 2 are
also indicated which are called half power frequencies. These frequencies locate those 
points on the curve at which the voltage response is 1/√2 or 0.707 times the maximum 
value. They are used to measure the band-width of the response curve. This is called 
the half – power bandwidth of the resonant circuit and is defined as: ΒW =f2 - f1

CIRCUIT DIAGRAM:
![1](https://github.com/user-attachments/assets/72ec56d0-17c1-422c-a7f6-bd7067786f35)

MODEL GRAPH:
![2](https://github.com/user-attachments/assets/a5c171b3-3e62-4d90-9dad-25db1542b833)

TABULATION:
![3](https://github.com/user-attachments/assets/714c598c-1f17-405a-a9ef-db803043b1cb)

CALCULATION:
![4](https://github.com/user-attachments/assets/63344030-dada-42f9-8c0d-d035752eb635)

PROCEDURE:
1. Construct circuit shown in Figure 1on breadboard.
2. Connect CRO Ch1 to input and Ch2 to output.
3. Set the input voltage to 4Vp-p.
4. Vary the frequency from 500Hz to 3 KHz in small steps to get a maximum 
output voltage magnitude. The frequency at this maximum voltage Vm is the 
resonance frequency.
5. If Vcutoff = Vm/√2, vary the frequency again until the output voltage equals 
Vcutoff. This frequency is the cut-off frequency. There should be 2 cut-off 
frequencies on either side of resonant frequency.
6. Calculate the bandwidth by subtracting the 2 cut-off frequencies.
7. Calculate the Q factor
8. Repeat steps 1 through 7 for circuit shown in Figure 2.

![5](https://github.com/user-attachments/assets/42f37a0a-4481-4652-bef1-c8883349f024)

RESULT:
Thus the phenomenon of resonance in RLC circuit was studied and the following 
were determined using Multisim Simulator.







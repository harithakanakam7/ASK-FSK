

# ASK and FSK Modulation and Demodulation using Python

## Aim
To implement ASK (Amplitude Shift Keying) and FSK (Frequency Shift Keying) modulation and demodulation using Python in Google Colab and visualize the corresponding waveforms.

## Software Requirements
- Google Colab
- Python
- NumPy
- Matplotlib
- SciPy

## 1. Amplitude Shift Keying (ASK)

### Theory
Amplitude Shift Keying (ASK) is a digital modulation technique in which the amplitude of the carrier signal varies according to the binary input signal.

- Binary 1: Carrier signal is transmitted.
- Binary 0: Carrier signal is suppressed.

The message signal is multiplied with the carrier signal to produce the ASK modulated signal.

### Procedure
1. Generate a random binary message signal.
2. Generate a sinusoidal carrier signal.
3. Multiply the message signal with the carrier to obtain the ASK modulated signal.
4. Demodulate the signal by multiplying it with the carrier again.
5. Apply a Butterworth low-pass filter.
6. Recover the original bits using a threshold value.
7. Plot the message signal, carrier signal, ASK modulated signal, and decoded bits.


###Code
```import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, lfilter

# Butterworth low-pass filter for demodulation
def butter_lowpass_filter(data, cutoff, fs, order=5):
    nyquist = 0.5 * fs
    normal_cutoff = cutoff / nyquist
    b, a = butter(order, normal_cutoff, btype='low', analog=False)
    return lfilter(b, a, data)

# Parameters
fs = 1000
f_carrier = 50
bit_rate = 10
T = 1

t = np.linspace(0, T, int(fs * T), endpoint=False)

# Message signal (binary data)
bits = np.random.randint(0, 2, bit_rate)
bit_duration = fs // bit_rate
message_signal = np.repeat(bits, bit_duration)

# Carrier signal
carrier = np.sin(2 * np.pi * f_carrier * t)

# ASK Modulation
ask_signal = message_signal * carrier

# ASK Demodulation
demodulated = ask_signal * carrier
filtered_signal = butter_lowpass_filter(demodulated, f_carrier, fs)

decoded_bits = (filtered_signal[::bit_duration] > 0.25).astype(int)

# Plotting
plt.figure(figsize=(12, 8))

plt.subplot(4, 1, 1)
plt.plot(t, message_signal, label='Message Signal (Binary)', color='b')
plt.title('Message Signal')
plt.grid(True)

plt.subplot(4, 1, 2)
plt.plot(t, carrier, label='Carrier Signal', color='g')
plt.title('Carrier Signal')
plt.grid(True)

plt.subplot(4, 1, 3)
plt.plot(t, ask_signal, label='ASK Modulated Signal', color='r')
plt.title('ASK Modulated Signal')
plt.grid(True)

plt.subplot(4, 1, 4)
plt.step(np.arange(len(decoded_bits)), decoded_bits, label='Decoded Bits', color='r', marker='x')
plt.title('Decoded Bits')
plt.tight_layout()
plt.show()
```

### Output
<img width="1190" height="790" alt="image" src="https://github.com/user-attachments/assets/2dba310d-d06a-42fb-a943-df8b06fc167b" />


## 2. Frequency Shift Keying (FSK)

### Theory
Frequency Shift Keying (FSK) is a digital modulation technique in which the frequency of the carrier signal changes according to the binary input data.

- Binary 0 is represented by frequency f1 = 30 Hz.
- Binary 1 is represented by frequency f2 = 70 Hz.

The carrier frequency changes according to the input bit to generate the FSK modulated signal.

### Procedure
1. Generate a random binary message signal.
2. Generate two carrier signals with different frequencies.
3. Select the frequency according to the input bit.
4. Generate the FSK modulated signal.
5. Multiply the received signal with the reference carrier signals.
6. Apply low-pass filtering.
7. Compare the energy of both frequency components.
8. Recover the original bits based on the higher energy.
9. Plot the message signal, carrier signals, FSK modulated signal, and demodulated signal.


###Code
```

import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, lfilter

def butter_lowpass_filter(data, cutoff, fs, order=5):
    nyquist = 0.5 * fs
    normal_cutoff = cutoff / nyquist
    b, a = butter(order, normal_cutoff, btype='low', analog=False)
    return lfilter(b, a, data)

fs = 1000
f1 = 30
f2 = 70
bit_rate = 10
T = 1
t = np.linspace(0, T, int(fs * T), endpoint=False)

bits = np.random.randint(0, 2, bit_rate)
bit_duration = fs // bit_rate
message_signal = np.repeat(bits, bit_duration)

carrier_f1 = np.sin(2 * np.pi * f1 * t)
carrier_f2 = np.sin(2 * np.pi * f2 * t)

fsk_signal = np.zeros_like(t)
for i, bit in enumerate(bits):
    start = i * bit_duration
    end = start + bit_duration
    freq = f2 if bit else f1
    fsk_signal[start:end] = np.sin(2 * np.pi * freq * t[start:end])

ref_f1 = np.sin(2 * np.pi * f1 * t)
ref_f2 = np.sin(2 * np.pi * f2 * t)

corr_f1 = butter_lowpass_filter(fsk_signal * ref_f1, f2, fs)
corr_f2 = butter_lowpass_filter(fsk_signal * ref_f2, f2, fs)

decoded_bits = []
for i in range(bit_rate):
    start = i * bit_duration
    end = start + bit_duration
    energy_f1 = np.sum(corr_f1[start:end] ** 2)
    energy_f2 = np.sum(corr_f2[start:end] ** 2)
    decoded_bits.append(1 if energy_f2 > energy_f1 else 0)

decoded_bits = np.array(decoded_bits)
demodulated_signal = np.repeat(decoded_bits, bit_duration)

plt.figure(figsize=(12, 12))

plt.subplot(6, 1, 1)
plt.plot(t, message_signal, color='b')
plt.title('Message Signal')
plt.grid(True)

plt.subplot(6, 1, 2)
plt.plot(t, carrier_f1, color='g')
plt.title('Carrier Signal for bit = 0 (f1)')
plt.grid(True)

plt.subplot(6, 1, 3)
plt.plot(t, carrier_f2, color='r')
plt.title('Carrier Signal for bit = 1 (f2)')
plt.grid(True)

plt.subplot(6, 1, 4)
plt.plot(t, fsk_signal, color='m')
plt.title('FSK Modulated Signal')
plt.grid(True)

plt.subplot(6, 1, 5)
plt.plot(t, demodulated_signal, color='k')
plt.title('Final Demodulated Signal')
plt.grid(True)

plt.tight_layout()
plt.show()
```

### Output
<img width="1201" height="1012" alt="image" src="https://github.com/user-attachments/assets/533c06e1-7f0a-4704-bb22-213341f75a59" />



## Parameters Used

| Parameter | Value |
|---|---|
| Sampling Frequency | 1000 Hz |
| Duration | 1 second |
| Number of Bits | 10 |
| Bit Duration | 0.1 second |
| ASK Carrier Frequency | 50 Hz |
| FSK Frequency for Bit 0 | 30 Hz |
| FSK Frequency for Bit 1 | 70 Hz |

## Execution Platform
The programs were implemented and executed using Google Colab. NumPy was used for signal generation and numerical operations, Matplotlib for waveform visualization, and SciPy for filtering operations.

## Result
ASK and FSK modulation and demodulation were successfully implemented using Python in Google Colab. The modulated waveforms were generated and plotted, and the original binary data was recovered through demodulation.


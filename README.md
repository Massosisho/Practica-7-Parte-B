
## Overview

This project implements an audio capture and playback system using an ESP32, an INMP441 MEMS microphone and a MAX98357 I2S amplifier. The ESP32 records audio from the microphone through the I2S bus, stores the captured samples temporarily in memory and then reproduces the recorded message in a continuous loop through the speaker.

## Objective

The objective of this part of the practice is to understand how the ESP32 can work with I2S input and output devices at the same time. The INMP441 is used as the digital audio input device, while the MAX98357 is used as the digital audio output amplifier.

## Hardware Used

* ESP32 Espressif Dev Module
* INMP441 I2S MEMS microphone
* MAX98357 I2S audio amplifier
* Speaker
* Jumper wires
* USB cable
* Visual Studio Code with PlatformIO

## Wiring

### INMP441 Microphone

| INMP441 Pin | ESP32 Pin | Function          |
| ----------- | --------- | ----------------- |
| VDD         | 3V3       | Power supply      |
| GND         | GND       | Common ground     |
| SCK         | GPIO 32   | I2S bit clock     |
| WS          | GPIO 33   | I2S word select   |
| SD          | GPIO 34   | I2S audio data    |
| L/R         | 3V3       | Channel selection |

### MAX98357 Amplifier

| MAX98357 Pin | ESP32 Pin | Function         |
| ------------ | --------- | ---------------- |
| BCLK         | GPIO 26   | I2S bit clock    |
| LRC / LRCLK  | GPIO 25   | I2S word select  |
| DIN          | GPIO 22   | I2S audio data   |
| VIN          | 3V3 / 5V  | Power supply     |
| GND          | GND       | Common ground    |
| SD           | 3V3 / VIN | Amplifier enable |

## Software Description

The project is developed in C++ using the Arduino framework for ESP32 in PlatformIO. No external audio library is required for this part, since the ESP32 native I2S driver is used directly.

The program configures two I2S interfaces:

* One I2S interface in RX mode to receive audio from the INMP441 microphone.
* Another I2S interface in TX mode to send the recorded audio to the MAX98357 amplifier.

When the program starts, the serial monitor informs the user that the microphone capture process has started. After the recording period finishes, the program confirms that the message has been captured correctly and starts playing it repeatedly through the speaker.

## Serial Monitor Output

Expected output:

ESP32 - INMP441 + MAX98357
Recording from microphone and playback in loop
Microphone configured on right channel

Microphone capture started...
Speak now for 3 seconds.
Message captured successfully.
Samples recorded: 24000
Maximum level detected: XXXX
Playing recorded message in loop...

## How It Works

The INMP441 microphone captures sound and sends digital audio samples to the ESP32 through the I2S bus. The ESP32 reads these 32-bit samples, converts them to 16-bit audio data and stores them in memory.

Once the capture is complete, the ESP32 sends the stored samples to the MAX98357 using another I2S output interface. Since the recorded audio is mono, the same sample is sent to both left and right output channels.

The MAX98357 converts the digital I2S signal into analog audio and amplifies it so it can be reproduced through the connected speaker.

## Troubleshooting

If the detected audio level is 0, the ESP32 is not receiving data from the microphone. In that case, the INMP441 wiring should be checked carefully, especially the SD, SCK, WS, VDD and GND pins. The L/R pin must also match the channel configured in the code.

If the recording works but no sound is heard, the MAX98357 wiring should be checked. The SD pin of the amplifier must be connected to a HIGH level, otherwise the amplifier may remain disabled.

## Conclusion

This part of the practice demonstrates how the ESP32 can capture and reproduce audio using the I2S protocol. By combining an INMP441 microphone and a MAX98357 amplifier, the ESP32 is able to record a short audio message and play it back continuously, showing the complete process of digital audio input, storage and output.

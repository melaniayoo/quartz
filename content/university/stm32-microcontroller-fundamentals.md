---
title: STM32 Microcontroller Fundamentals
---

## What This Lab Is About

Lab B1 introduces embedded programming using the **NUCLEO-F401RE** board and **STM32CubeIDE**. Through six exercises, I used GPIO, timers, PWM, UART, and an ADC to control an LED and motor, communicate with a computer, and read a potentiometer.

I developed the programs on my MacBook using the Intel version of STM32CubeIDE 1.19.0. For serial communication, I used macOS Terminal instead of the lab computer(Window)’s PuTTY application.

## What I Learned

### GPIO — Blinking an LED

- The onboard **LD2 LED** is connected to **PA5**.
- A GPIO output can be set HIGH or LOW using `HAL_GPIO_WritePin()`.
- `HAL_Delay()` controls how long the LED stays on or off.
- The total on/off period determines the blinking frequency.
- Duty cycle describes the percentage of each period that the output is HIGH.

$$
f = \frac{1}{T_{\text{on}} + T_{\text{off}}}
$$

$$
D = \frac{T_{\text{on}}}{T_{\text{on}} + T_{\text{off}}}\times100\%
$$

With 250 ms on and 250 ms off, the LED blinks at **2 Hz with a 50% duty cycle**. With 10 ms on and 490 ms off, the frequency remains **2 Hz**, but the duty cycle becomes **2%**.

### Timers and PWM

I configured **TIM2 Channel 1** to generate PWM for LD2.

- The **prescaler (PSC)** divides the timer clock.
- The **auto-reload register (ARR)** determines the counter period.
- The **compare register (CCR)** controls the pulse width.
- Once started, the timer generates PWM without software repeatedly switching the GPIO.

$$
f_{\text{PWM}} =
\frac{f_{\text{timer}}}{(PSC+1)(ARR+1)}
$$

For the PWM configuration used in this lab:

$$
D \approx \frac{CCR}{ARR+1}\times100\%
$$

### Changing LED Brightness

I gradually increased and decreased the PWM compare value and observed LD2 brighten and fade.

A higher duty cycle means the LED receives power for a larger fraction of each period, making it appear brighter. At a sufficiently high PWM frequency, individual flashes are not visible.

PWM still switches between HIGH and LOW; it does not directly generate a continuously adjustable voltage.

### DC Motor Control

I connected the DC motor to an **L9110 motor controller** and used **TIM3 PWM outputs** to control it.

- The Nucleo provides the control signals.
- An external DC supply provides motor power through the controller.
- The motor connects between the controller’s two outputs.
- The supply ground and Nucleo ground must be connected to provide a common reference.
- Changing PWM duty cycle influences motor speed.
- Reversing the voltage across the motor changes its direction.

This showed why a motor needs a controller rather than being powered directly from a GPIO pin.
![Motor Control](./images/motor-control.jpeg)
![Circuit](./images/motor-control-circuit.jpeg)

### UART — Sending and Receiving Data

I configured **USART2 at 115200 baud** to communicate with my Mac.

In Part A, the Nucleo repeatedly transmitted `HELLO`, confirming that data could travel from the board to the computer.

In Part B, I used `HAL_UART_Receive_IT()` to receive one character at a time. When a character arrived, `HAL_UART_RxCpltCallback()` echoed it back and set a flag so the main loop could continue.

I tested the program by typing `3`, `2`, and `1` individually, without pressing Enter.

- UART settings must match at both ends.
- An interrupt triggers a callback when reception completes.
- The example uses interrupt-based reception, but the main loop still waits by repeatedly checking the flag.

### ADC — Reading a Potentiometer

I used a **10 kΩ potentiometer** to provide an adjustable analog voltage.

| Potentiometer terminal | Nucleo connection |
|---|---|
| One outer leg | 3.3V |
| Middle leg — wiper | PB1 / ADC1_IN9 / CN10 pin 24 |
| Other outer leg | GND |

The potentiometer acts as a voltage divider. Turning it changes the middle-leg voltage between approximately **0 V and 3.3 V**.

I configured the ADC for **8-bit resolution**, started a conversion, polled for completion, read the result, and transmitted it through UART.

An 8-bit ADC produces **256 possible codes**, ranging from **0 to 255**.

| Approximate voltage | Expected reading |
|---|---|
| 0 V | 0 |
| 1.65 V | 127–128 |
| 3.3 V | 255 |

The nominal voltage step for a 3.3 V range is:

$$
\Delta V = \frac{3.3}{256} \approx 12.9\text{ mV}
$$

The program reads the current position automatically. I must physically turn the potentiometer to obtain minimum, middle, and maximum readings.

![Potentiometer](./images/potentiometer.jpeg)

## Current Progress

- [x] Set up STM32CubeIDE on my MacBook
- [x] Programmed the Nucleo board through USB
- [x] Completed Exercise 1 — GPIO LED blinking
- [x] Completed Exercise 2 — Timer-based PWM
- [x] Completed Exercise 3 — LED fading
- [x] Completed Exercise 4 — DC motor control
- [x] Completed Exercise 5 — UART transmission and reception
- [x] Completed Exercise 6 — Potentiometer ADC readings

## Serial Communication on My Mac

Windows uses port names such as `COM3`. My Mac used a device path such as `/dev/cu.usbmodem1103`.

To list available ports:

    ls /dev/cu.*

To open the serial connection:

    screen /dev/cu.usbmodem1103 115200

The port name may change after reconnecting the board.

## Problems and Troubleshooting

### Serial Port Already in Use

When I tried to reconnect, Terminal displayed `[screen is terminating]`.

I checked which process was using the port:

    lsof /dev/cu.usbmodem1103

An earlier `screen` process was still holding the port open. Closing that process allowed me to reconnect.

### Unexpected Characters During UART Reception

The terminal displayed unexpected `A`, `B`, and `[` characters and extra prompts.

I discovered that scrolling in the active `screen` session sent escape-sequence characters to the board. The program received and echoed those bytes just like ordinary keyboard input.

When I stopped scrolling and typed only one character at a time, the output matched the manual and waited correctly for the next input.

## Main Takeaway

This lab helped me connect software instructions to physical circuit behaviour. I learned how a microcontroller generates digital signals, controls power through a driver, communicates with a computer, and measures analog inputs.

Troubleshooting required checking the code, wiring, peripheral settings, and terminal behaviour separately.
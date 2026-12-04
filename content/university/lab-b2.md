---
title: Lab B2
---

## Exercise 7: Using a Timer to Create PWM for driving a Servo Motor

### What I Set Up

I used **TIM2 Channel 1** on the NUCLEO-F401RE to drive a positional servo. With a **16 MHz timer clock**, `PSC = 15` gives a **1 µs tick** and `ARR = 19999` gives a **20 ms period (50 Hz)**.

In the main loop, I changed `CCR1` by **20 counts (20 µs)** every **500 ms** and reversed at **500** and **2500**. That sweeps the pulse width from **0.5 ms to 2.5 ms** and back. A **1.5 ms** pulse commands the centre position.

### Wiring and Scope Check

- **Signal:** Nucleo `TIM2_CH1` → CD74HCT541E pin **2** → pin **18** → servo **orange** wire. The buffer shifts the PWM from **3.3 V** to **5 V** logic levels.
- **Power:** External **+5 V** goes to buffer pin **20** and the servo **red** wire. Connect the supply ground, Nucleo GND, servo **brown** wire, and buffer pins **1, 10, and 19** to common ground. Keep the Nucleo’s +5 V rail separate.
- **Expected result:** At pin **18**, the scope should show **0–5 V** pulses with rising edges **20 ms** apart. The pulse width should grow, then shrink as the servo reverses. One full sweep takes about **100 s**.

> **Remember:** `ARR` sets how often the pulse repeats. `CCR1` sets how long it stays HIGH, which commands the servo angle.

## Exercise 8: CONNECTING A DISTANCE SENSOR

### Setup

The **HC-SR04** uses a short TRIG pulse to start a measurement. The width of its ECHO pulse represents the round-trip travel time of the sound.

- **TRIG** — Nucleo `PB8` (`D15`) sends an 11–12 µs HIGH pulse directly to the sensor.
- **ECHO** — Sensor ECHO → CD74HC4050E pin 3 → pin 2 → Nucleo `PA6` (`D12`, `TIM3_CH1`). The buffer shifts ECHO from 5 V to 3.3 V while preserving the pulse width.
- **Power** — Nucleo 5 V powers the sensor. Nucleo 3.3 V powers buffer pin 1. The sensor, buffer pin 8, and Nucleo share ground.

### Measuring Distance

TIM3 input capture records the rising and falling edges. The interrupt sets `hcsr04_Rx_flag` after both edges are captured. With a **1 µs timer tick**, the count difference is the ECHO width in microseconds. If the timer wraps, use `(ARR + 1 - rising_count) + falling_count`.

**Distance (cm) ≈ ECHO width (µs) ÷ 58.** The conversion accounts for sound travelling to the object and back.

### Result

The USART2 serial terminal showed a stable ECHO width of **729–730 µs**, corresponding to about **12.6 cm**. The program displayed **12 cm** because integer division discards the fractional part.

## Exercise 9: AN MCU INTERFACE FOR THE RPM SPEED SENSOR

### What I Set Up

I reused the DC motor test in `rpm_test` and added an optical speed sensor. A **20-slot wheel** passes through the sensor gap, producing **20 pulses per revolution**.

| Connection | Purpose |
|---|---|
| TIM3 CH1 on PA6 and CH3 on PB0 → L9110 inputs | Motor PWM control |
| External 6 V → L9110 supply | Motor power |
| Sensor VCC → Nucleo 3.3 V | Keeps the sensor output at 3.3 V logic levels |
| Sensor DO → PB2 (`RPM_TICK`) | Rising-edge EXTI2 input |
| Sensor AO | Unused |

The Nucleo, sensor, L9110, and external supply share ground. With the sensor powered at **3.3 V**, DO connects directly to PB2.

### Code and Motor Sequence

With a 16 MHz timer clock, TIM3 uses `PSC = 15` and `ARR = 1999` for **500 Hz PWM**. Compare values of 1200–1800 give **60–90% duty cycle**.

The motor ramps forward for 40 seconds, stops for 5 seconds, ramps in reverse for 40 seconds, then stops for 5 seconds and repeats. The EXTI2 interrupt calls `HAL_GPIO_EXTI_Callback()`, which checks `RPM_TICK_Pin` and increments the global `volatile uint32_t rpm_tick_count`. The main loop prints the cumulative count through **USART2 at 115200 baud**, approximately every 5 seconds.

### What I Observed

The count increased during rotation in both directions. During pauses, it changed only slightly, such as **22052 → 22067** and **44602 → 44612**, consistent with the wheel slowing down. Repeated **46462** readings indicated no new pulses were detected.

The printed value is an accumulated pulse count. To calculate speed over a measured interval:

$$
\text{RPM} = \frac{\Delta\text{ticks}\times60}{20\times\Delta t\text{ (seconds)}}
$$

> Keep interrupt callbacks brief. Count pulses in the callback and print or calculate results in the main loop.

## Exercise 10: DRIVING TWO BCD DIGITS TO THE TIMER BOARD

### What This Exercise Does

The Nucleo drives the timer board as a **two-digit display in LOAD mode**. An 8-bit counter cycles from **0 to 99**. Division and modulus separate the number into decimal digits:

```c
uint8_t tens = count / 10;
uint8_t ones = count % 10;

DIGITS_Display(tens, ones);
HAL_Delay(500);

count++;
if (count > 99) {
    count = 0;
}
```

The Learn function `DIGITS_Display()`, placed above `main()` in User Code Section 0, writes each digit's four bits to the GPIO pins. For example, **25** becomes **0010** for digit A and **0101** for digit B. Each BCD digit must be **0–9**.

### Wiring and Board Setup

| BCD bit | Nucleo pin | CD74HCT541E input → output |
|---|---|---|
| A0 | PB5 | 2 → 18 |
| A1 | PB6 | 3 → 17 |
| A2 | PB8 | 4 → 16 |
| A3 | PB9 | 5 → 15 |
| B0 | PC10 | 6 → 14 |
| B1 | PC11 | 7 → 13 |
| B2 | PC12 | 8 → 12 |
| B3 | PC13 | 9 → 11 |

The **CD74HCT541E**, powered at **5 V on pin 20**, translates the MCU's 3.3 V outputs to 5 V logic. Ground pins **1, 10, and 19** to enable its outputs and share ground with the Nucleo and timer board.

With power disconnected, remove the timer board's SIP resistor pack and use its socket for **GND and the eight BCD inputs**. Set **SW1–SW8 OFF** and **SW9 for LOAD mode**. Power the timer board through the lab-specified **J1 5 V input from Nucleo 5 V**, with its previous supply disconnected. PC13 is used as an output here, so avoid pressing the Nucleo USER button.

### Expected Result

The display should advance **00 → 01 → … → 99 → 00**, changing every **500 ms**. A complete cycle takes about **50 seconds**. The project uses the **16 MHz HSI clock**.

## Exercise 11: Adding GPIO Outputs for an External RGB LED

### Purpose

Control a common-cathode RGB LED using three GPIO outputs on the NUCLEO-F401RE and a CD74HCT541E buffer.

### Configuration and Wiring

I created the `RGB_Tests` project with a 16 MHz system clock. PA12 (`RED`), PA11 (`GRN`), and PA8 (`BLU`) were configured as push-pull outputs, initially LOW.

| GPIO | Buffer input → output | LED connection |
| --- | --- | --- |
| PA12 — RED | 2 → 18 | Resistor → pin 2, red anode |
| PA11 — GRN | 3 → 17 | Resistor → pin 1, green anode |
| PA8 — BLU | 4 → 16 | Resistor → pin 4, blue anode |

The buffer uses **Nucleo 5 V on pin 20**, with pins **1, 10, and 19 connected to GND**. The LED's common cathode, **pin 3**, also connects to GND. All grounds are shared.

Each colour has its own **1 kΩ series resistor** to limit current. The GPIO signals are 3.3 V; the buffer drives the LED anodes from its 5 V supply. For a chosen LED current, the resistor is calculated using:

$$R = \frac{V_{OH}-V_f}{I_f}$$

### Program and Result

In the `while (1)` loop, `HAL_GPIO_WritePin()` selects one colour at a time, and `HAL_Delay(1000)` holds each state for one second. Setting an output HIGH turns that colour on; setting all three LOW turns the LED off.

The LED repeatedly displayed red, blue, green, and then off. This confirmed that all three colours could be controlled. The observed colour order should match the GPIO sequence in the program; a different order indicates swapped colour connections.

### Key Takeaway

A common-cathode RGB LED uses active-HIGH control and needs a separate current-limiting resistor for each anode. The buffer supplies the LED drive current while the MCU provides the control signals.

## Exercise 12: Adding MCU Pins for Mode LED and User Push Button

### Purpose

Use the NUCLEO-F401RE's onboard green LD2 LED and blue B1 USER button as a GPIO output and input for the embedded project's mode interface.

### Configuration

| Component | MCU pin | Configuration |
| --- | --- | --- |
| LD2 green LED | PA5 | GPIO push-pull output, initially LOW |
| B1 USER button | PC13 | GPIO input, no internal pull-up or pull-down |

I used the 16 MHz HSI system clock and generated the initialization code in STM32CubeIDE. Both components are already connected on the Nucleo board, so no external wiring was needed.

### Code

Inside `while (1)`, I read B1 and updated LD2:

```c
if (HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin) == GPIO_PIN_RESET)
{
    HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);
}
else
{
    HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);
}
```

B1 is **active LOW**, so pressing it reads `GPIO_PIN_RESET`. LD2 is **active HIGH**, so writing `GPIO_PIN_SET` turns it on.

### Result

The green LED turned on while I held the blue USER button and turned off when I released it. This verified both GPIO configurations. The test follows the button state; a persistent mode change would require additional state and button-handling logic.

## Exercise 13: Adding a Timer for a Wall CLOCK

### Purpose

Use TIM5 interrupts on the NUCLEO-F401RE to maintain a software wall clock and display its time through USART2 at 115200 baud. No external circuit is required.

### Timer Configuration

Both versions use a **16 MHz timer clock**, Internal Clock, no timer channels, auto-reload preload enabled, and the **TIM5 global interrupt enabled** in NVIC.

| Setting | Part A: Real time | Part B: 300× scaled time |
| --- | --- | --- |
| Prescaler | `16000-1` | `16000-1` |
| Counter Period | `1000-1` | `200-1` |
| Interrupt interval | 1 real second | 0.2 real seconds |
| Each interrupt adds | 1 second | 1 simulated minute |
| Display | Hours:minutes:seconds | Hours:minutes |

The timer update interval is:

$$T = \frac{(PSC+1)(ARR+1)}{f_{TIM}}$$

For Part B, one simulated minute takes $60/300 = 0.2$ real seconds, so one simulated hour takes **12 real seconds**. These settings achieve the required rate without a fractional prescaler.

### Software

After peripheral initialization, I start TIM5 with:

```c
HAL_TIM_Base_Start_IT(&htim5);
```

`HAL_TIM_PeriodElapsedCallback()` checks that the interrupt came from TIM5, updates the clock variables, and sets an update flag. The shared variables and flag are declared `volatile`.

In Part A, seconds roll over at 60 and increment minutes; minutes roll over at 60 and increment hours. I set the flag every second to observe the clock while testing. Part B removes the seconds field and increments minutes directly, with hours wrapping at 24.

The main loop checks the flag, briefly disables interrupts to copy a consistent time and clear the flag, then calls `Display_Clock()`. This function uses `snprintf()` and `HAL_UART_Transmit()` to display the time. UART transmission stays outside the callback.

### Results and Troubleshooting

Part A displayed advancing seconds, including the rollover from `00:00:59` to `00:01:00`. Initially, nothing appeared because the **TIM5 global interrupt had not been enabled**. Enabling it allowed the callback to run.

Part B displayed hours and minutes under `CLOCK TIME (SCALED)`. Its final timer settings give five updates per real second. A timing check is to verify that one simulated hour passes in approximately 12 real seconds.

### Key Takeaway

Timer initialization, enabling the NVIC interrupt, and starting the timer in interrupt mode are all needed. Counting simulated minutes directly reduces Part B's interrupt rate from 300 interrupts per real second to **5**, compared with tracking every simulated second.

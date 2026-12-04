---
title: Lab B3
---

The irrigation controller integrates the B1/B2 exercises into one STM32 application. A Nucleo board collects a schedule through UART, selects an inlet or irrigation zone with a servo, controls a pump motor, measures motor speed and reservoir depth, and displays operating status.

## System purpose

The reservoir is filled from an underground spring through the **inlet**, then supplies three vineyard zones at different elevations. The servo represents the distributor valve. Motor direction reverses between filling and irrigation.

| Pipeline code | Connection | RGB colour | Customer-site head | Daily volume |
|---|---|---|---:|---:|
| 0 | Inlet | Purple | 40 ft | 94,000 gal into reservoir |
| 1 | Zone 1 | Red | 25 ft | 41,000 gal |
| 2 | Zone 2 | Green | 50 ft | 39,000 gal |
| 3 | Zone 3 | Blue | 60 ft | 14,000 gal |

The irrigation volumes total 94,000 gallons. The inlet comes first, and the operator selects the order of the three zones.

## Operating states

| State | LD2 green LED | Pump command | Terminal and other outputs |
|---|---|---|---|
| Setup after black Reset | Off | Stopped | `SETUP MODE`, keyboard prompts |
| Setup complete, waiting | Flashing | Stopped | Parameter summary and B1 instruction |
| Run after B1 press and release | Steady on | Follows schedule | `RUN MODE`, column headings, hourly reports |
| Normal completion at hour 24 | Off | Stopped | `IRRIGATION COMPLETED`, wait for Reset |
| Empty reservoir after filling | Off | Stopped | `RESERVOIR IS EMPTY`, display `00`, flashing white RGB, wait for Reset |

The implementation uses `run_mode` values **0** for setup/waiting, **1** for Run, **2** for normal completion, and **3** for the latched empty state.

The B1 button reads **low when pressed**. The program requires an initial released state, a debounced press, and a debounced release before entering Run. A 30 ms stable interval is used for debouncing.

The black Reset button restarts the program and clears the entered settings.

## Setup data and UART

USART2 uses **115200 baud, 8 data bits, no parity, one stop bit, no flow control**. PA2 and PA3 provide TX and RX through the ST-LINK virtual COM connection.

The program collects four pipeline/PWM pairs, followed by First/Last hours for all four connections. Digits are echoed to the terminal. Option entries use one digit, and hour entries use exactly two digits from `00` through `23`. Enter characters are ignored.

```c
uint8_t pipeline_order[4];
uint8_t pwm_options[4];
uint8_t first_hours[4];
uint8_t last_hours[4];
```

The same index joins a pipeline with its PWM option and schedule. For example, position 1 can contain Zone 3, option 3, and hours 09–12.

The input code requires inlet 0 first and prevents duplicate zones. Each Last hour must be at or after its First hour. The demo instructions assume non-overlapping windows.

## Scaled wall clock

The demo runs **300 times faster** than normal wall time.

$$
1\text{ simulated hour}=\frac{3600}{300}=12\text{ real seconds}
$$

$$
24\text{ simulated hours}=288\text{ real seconds}=4\text{ min }48\text{ s}
$$

For an up-counting timer, the update period is

$$
T=\frac{(PSC+1)(ARR+1)}{f_{\mathrm{timer}}}.
$$

With a 16 MHz timer clock, TIM5 uses `PSC = 15999` and `ARR = 199`.

$$
T=\frac{16000\times200}{16{,}000{,}000}=0.2\text{ s}
$$

Each interrupt advances one simulated minute. Sixty interrupts therefore take 12 real seconds.

```c
volatile uint32_t scaled_minutes = 0;

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM5 && scaled_minutes < 1440U)
    {
        scaled_minutes++;
    }
}
```

TIM5 starts after the B1 press-and-release transition. The counter and update flag are cleared before starting. At 1440 simulated minutes, the day has reached hour 24.

> [!tip] Historical reports
> A row labeled `07` describes the completed hour 07. When that row appears, current operation is beginning hour 08. This explains why a servo or RGB transition can coincide with a row carrying the previous hour number.

### Example schedule

First and Last hours are **inclusive**.

| Connection | PWM option | Active hours | Real start time after Run begins |
|---|---:|---|---|
| Inlet | 0 | 00–07 | 0 s |
| Idle | Blank | 08 | 96 s |
| Zone 3 | 3 | 09–12 | 108 s |
| Idle | Blank | 13 | 156 s |
| Zone 1 | 2 | 14–15 | 168 s |
| Idle | Blank | 16 | 192 s |
| Zone 2 | 1 | 17–19 | 204 s |
| Idle | Blank | 20–23 | 240 s |

The motor implementation adds a 500 ms pause when selecting a new route.

## Integrated pin map

| Function | MCU pin | Peripheral or interface |
|---|---|---|
| Terminal TX / RX | PA2 / PA3 | USART2 |
| Mode LED | PA5 | LD2 GPIO output |
| Start button | PC13 | B1 input |
| Potentiometer wiper | PB1 | ADC1 IN9 |
| Motor IA | PA6 | TIM3 CH1 PWM |
| Motor IB | PB0 | TIM3 CH3 PWM |
| Servo signal | PA0 | TIM2 CH1 PWM |
| Ultrasonic TRIG | PB10 | GPIO output |
| Ultrasonic ECHO | PB7 | TIM4 CH2 input capture |
| RPM sensor output | PB2 | EXTI2 rising edge |
| RGB red / green / blue | PA12 / PA11 / PA8 | GPIO outputs |
| Timer digit A bits 0–3 | PB5, PB6, PB8, PB9 | BCD outputs |
| Timer digit B bits 0–3 | PC10, PC11, PC12, PC9 | BCD outputs |

### Pin conflicts resolved during integration

| Shared assignment in separate exercises | Integrated assignment |
|---|---|
| PB8 used for display A2 and ultrasonic TRIG | A2 stays on PB8; TRIG moves to PB10 |
| PA6 used for motor PWM and ultrasonic ECHO | Motor stays on PA6; ECHO moves to PB7/TIM4 CH2 |
| PC13 used for display B3 and onboard B1 | B1 stays on PC13; display B3 moves to PC9 |

D15 and the Morpho connection exposing PB8 share the same electrical signal. Connecting devices through different headers still shares the MCU pin. PA8 and PB8 are separate pins.

## Timer roles

These settings assume the project's **16 MHz timer clocks**.

| Timer | Role | Prescaler | Period | Result |
|---|---|---:|---:|---|
| TIM2 | Servo PWM | 15 | 19999 | 50 Hz, 1 µs counter ticks |
| TIM3 | DC motor PWM | 15 | 1999 | 500 Hz |
| TIM4 | ECHO pulse capture | 15 | 65535 | 1 µs counter ticks, 65.536 ms wrap |
| TIM5 | Scaled minutes | 15999 | 199 | Update every 200 ms |

Timer counts include zero. Therefore, `ARR = 199` produces 200 counter ticks per cycle.

## DC motor speed and direction

| PWM option | Duty cycle source |
|---|---|
| 0 | Potentiometer, 0–100% |
| 1 | Fixed 70% |
| 2 | Fixed 85% |
| 3 | Fixed 99% |

ADC1 converts PB1 using **8-bit resolution**, right alignment, one software-triggered conversion, Channel 9, and 84-cycle sampling. Scan and continuous conversion are disabled.

$$
D=\frac{\mathrm{ADC\ reading}}{255},\qquad CCR=D(ARR+1).
$$

For TIM3's 2000-count period, 70%, 85%, and 99% correspond to compare values **1400, 1700, and 1980**.

| Motor operation | IA / TIM3 CH1 | IB / TIM3 CH3 |
|---|---|---|
| Inlet filling | Low | PWM |
| Zone irrigation | PWM | Low |
| Stopped | Low | Low |

The code chooses opposite directions for inlet and zones. Actual clockwise/counterclockwise orientation depends on wiring and viewing direction. Both PWM compare values are set to zero before setup prompts and at shutdown.

The potentiometer affects option 0. Preset options retain their selected duty cycle when the potentiometer is turned.

## Servo and RGB selection

TIM2 generates a 20 ms period. The high-pulse width commands servo position.

```c
const uint16_t servo_positions[4] = {
    500, 1167, 1833, 2500
};
```

The array indexes are inlet 0 and Zones 1–3. Values are microseconds because TIM2 ticks at 1 MHz. These are initial calibration values taken from the exercise's pulse range. Verify suitable travel limits and calibrate the pointer against the physical labels.

The servo PWM starts before setup prompts at the inlet setting. During Run, `Update_Pipeline_Indicators()` selects the current route and its RGB colour. Idle hours turn RGB off and hold the previous servo position in the developed code.

## RPM measurement

The wheel has **20 slots**. The intended measurement counts one rising edge per slot using PB2, labeled `RPM_TICK`. PB2 uses rising-edge EXTI, no internal pull, and EXTI2 enabled, following the manual's interface arrangement.

```c
volatile uint32_t rpm_tick_count = 0;

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == RPM_TICK_Pin)
    {
        rpm_tick_count++;
    }
}
```

The counter is cumulative. A stationary wheel should leave it unchanged. A clean, full revolution should add 20 pulses.

The main loop computes the count increase over a real elapsed interval.

$$
\mathrm{RPM}=\frac{\Delta N\times60{,}000}{20\times\Delta t_{\mathrm{ms}}}.
$$

For 120 pulses in 1000 ms, the result is 360 RPM. Using the actual elapsed milliseconds accounts for slight sampling delays. A 64-bit intermediate avoids overflow in the multiplication.

Callbacks only increment the count. Calculations and UART transmissions execute in the main loop. `volatile` makes the shared counter visible to the main code and interrupt handler; it does not provide general synchronization for multi-step operations.

> [!warning] RPM troubleshooting remains open
> The terminal showed large fluctuations at fixed PWM, and a manually rotated revolution was estimated to add about 40 counts. The standalone exercise also produced large accumulated counts. Rising-edge configuration and the shown callback were checked. The cause was not established. Verify repeatable counts per marked revolution and inspect PB2's waveform for extra edges before treating the numerical RPM as accurate.

The original RPM exercise printed **accumulated ticks every five seconds**. To calculate its interval-average RPM, subtract consecutive counts first, then use the elapsed time. A large accumulated count alone does not establish a high RPM.

## Ultrasonic measurement and depth normalization

PB10 produces a trigger pulse of approximately 12 µs. TIM4 CH2 captures the ECHO rising edge, then switches polarity to capture the falling edge.

$$
t_{\mathrm{echo}}=t_{\mathrm{fall}}-t_{\mathrm{rise}},\qquad
 d=\frac{ct_{\mathrm{echo}}}{2}.
$$

The division by two accounts for the trip to the barrier and back. The implementation uses

$$
d_{\mathrm{mm}}\approx\frac{10t_{\mathrm{\mu s}}}{58}.
$$

A 16-bit unsigned subtraction handles a single TIM4 wrap when measuring the pulse. Measurements are triggered about every 100 ms, with a 30 ms timeout. The timeout allows the application to recover when an echo is missing.

The sensor represents a ceiling-mounted sensor. A smaller air gap indicates more water.

```c
#define FULL_DISTANCE_MM  100U
#define EMPTY_DISTANCE_MM 300U
```

| Barrier distance | Normalized depth |
|---|---:|
| 100 mm or closer | 99% |
| 200 mm | About 50% |
| 300 mm or farther | 0% |

Between limits, the code uses

$$
P=\left\lceil99\frac{d_{\mathrm{empty}}-d}{d_{\mathrm{empty}}-d_{\mathrm{full}}}\right\rceil.
$$

Ceiling rounding keeps a small positive depth above zero. Distances outside the calibration limits are clamped to 0 or 99. A failed echo clears `distance_valid`, and the last valid percentage can remain stored. The empty cutoff requires a valid reading. A persistent sensor-failure response was left for further review.

## Timer Board and historical status output

The Lab A Timer Board operates in **LOAD MODE** and receives two four-bit BCD values through the required buffers.

| Decimal digit | BCD bits 3–0 |
|---|---|
| 0 | 0000 |
| 4 | 0100 |
| 8 | 1000 |
| 9 | 1001 |

On the tested wiring, **digit A is the left/tens digit**, and **digit B is the right/ones digit**.

```c
uint8_t digit_a = percent / 10;
uint8_t digit_b = percent % 10;
```

The hourly report saves a single `reported_depth`, sends it to the Timer Board, and prints it in the terminal. The board holds that value between reports.

The five columns are Wall Clock hour, Zone/Inlet, Motor PWM Option, Motor RPM, and Water Depth (%). Compact headings can follow the instructor's example. The rubric specifies full titles.

Pipeline and PWM fields remain blank for an hour with no motor command. RPM and depth are still reported. `motor_ran_this_hour` records whether either motor PWM compare value was nonzero during the hour. Reporting occurs before the next hour's route update.

## Empty-reservoir shutdown

In the developed implementation, empty detection is armed when current hour exceeds the inlet's inclusive Last hour. For inlet 00–07, this occurs at hour 08. This chosen arming rule permits filling from an initial zero-depth reading and assumes the inlet has filled the reservoir before its window ends.

A valid zero-depth reading after arming performs the following actions.

1. Set both motor compare values to zero.
2. Stop TIM5 and latch `run_mode = 3`.
3. Display `00` on the Timer Board.
4. Turn LD2 off.
5. Print `RESERVOIR IS EMPTY` once.
6. Flash all three RGB channels together, 250 ms on and 250 ms off.
7. Hold the servo at its current route and wait for black Reset.

The flashing block belongs outside `if (run_mode == 1)`, while remaining inside `while (1)`. A `continue` immediately after the shutdown call prevents that iteration from printing another hourly row or commanding the motor again.

Moving the barrier closer and pressing B1 after the event leave the empty state latched.

## Power and interfaces

The lab setup uses USB for the Nucleo, a 5 V servo supply, and a 6 V DC motor/driver supply. The potentiometer is supplied from 3.3 V. Connect circuit grounds to establish a shared signal reference and keep positive supply rails correctly assigned. Use the lab's required signal-voltage translation buffers for the external interfaces.


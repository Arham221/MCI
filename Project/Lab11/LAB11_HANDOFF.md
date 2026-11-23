# Lab 11 Handoff: STM32F3 Self-Balancing Robot (MCI course)

**Purpose:** let any assistant (or person) pick up exactly where we stopped.
**Owner:** Huzaifah / Arham (repo `github.com/Arham221/MCI`).
**Last updated:** 2026-11-18, 18:20 PKT.

---

## 1. Where things stand

| Item | Status |
|---|---|
| Firmware (modular, 200 Hz TIM6 loop, complementary filter, PID, UART tuning) | ✅ On the laptop, builds with 0 warnings (FLASH ≈ 57 KB) |
| Task 1: filtered tilt angle over UART + live plot | ✅ Done, plots captured (still and ±22° tilt) |
| Axes and signs measured on the real robot | ✅ UP = Z, FWD = X, GYRO = Y, ANGLE_SIGN +1, GYRO_SIGN −1 |
| Motor wiring and power | ✅ Both motors spin with `m 600` |
| Motor **direction** check (both wheels forward for `m +`) | ❌ NEXT |
| `MOTOR_DEADZONE` (motors don't move at 300 but do at 600) | ❌ Measure 400/450/500, then set it |
| Task 2 demo: `z`, then `e`, then tilt: wheels reverse with the angle sign (video + `v 2` plot) | ❌ |
| Evaluation questions (a)–(d) write-up | ❌ (draft content in §9) |
| Push to GitHub | ❌ Not done. Needs the user's OK and credentials |

**Immediate next steps, in order:**
1. Lift the wheels, type `m 600`. Check both wheels turn the same way, and that it's "forward" (the side that gave +22° in the tilt test). Fix with `MOTOR_L_INVERT` / `MOTOR_R_INVERT` in `app_config.h`.
2. Find the lowest `m` value at which both wheels turn. Set `MOTOR_DEADZONE` to that value.
3. Rebuild and flash (see §4). Check the `# axes:` boot line.
4. Hold the robot upright, type `z`, then `e` (or press the blue button). Tilt forward and back, record a video, and save a `v 2` plot.
5. Write the report answers (§9).
6. Project phase: tune Kp/Kd until it balances, add a small Ki, optional encoder speed loop.

---

## 2. Hardware

- **MCU board:** STM32F3 Discovery (STM32F303VCT6). SYSCLK 48 MHz (8 MHz HSE bypass × 6). APB1 24 MHz, timer clock 48 MHz.
- **IMU (on-board):**
  - Accelerometer: LSM303 on I2C1 (PB6/PB7), address 0x32.
  - Gyro: **I3G4250D** (WHO_AM_I = 0xD3) on SPI1 (PA5/6/7), CS = PE3.
- **Shield:** Keyestudio **Balance Shield V3** as used in the **KS0193** kit, with a **TB6612FNG** driver. There is **no Arduino underneath**; the shield is driven only by jumper wires.
- **Motors:** GM37-520, 12 V, 320 rpm, with encoders (the encoders are unused).
- **Power:** 12 V bench supply into the shield's Vin. The limit was 1.5 A; 2–3 A is recommended.
- **UART:** USB-TTL adapter, usually `/dev/ttyUSB1` (it re-enumerates, so check with `ls /dev/ttyUSB*`).
- **Laptop:** Ubuntu. Project at `/home/huzaifah/Downloads/MCI-main/Project/Lab11`. VS Code with the STM32Cube extension, CMake + Ninja, Debug preset.

## 3. Final wiring (confirmed working)

| Discovery | Shield / other | Function |
|---|---|---|
| PC6 (TIM3_CH1) | D10 | Right motor PWM |
| PA1 | D8 | Right direction 1 (R1) |
| PF4 | D12 | Right direction 2 (R2) |
| PA4 (TIM3_CH2) | D9 | Left motor PWM |
| PC10 | D7 | Left direction 1 (L1) |
| PC9 | D6 | Left direction 2 (L2) |
| **5V** | **shield 5V** | **TB6612 logic supply. Required: without it the motors do nothing** |
| GND | shield GND | Common ground |
| PA2 (USART2 TX) | USB-TTL RX | |
| PA3 (USART2 RX) | USB-TTL TX | |
| GND | USB-TTL GND | |
| 12 V + / − | shield Vin / GND | Motor power. Never connect 12 V to the Discovery |

The pinout comes from Keyestudio's KS0193 code: `right_R1=8, right_R2=12, PWM_R=10, left_L1=7, left_L2=6, PWM_L=9`.
⚠️ **Do NOT use the KS0377 documentation pinout** (PWM_L 11 / PWM_R 9 / ...). It's a different board, and on this board D11 is the **buzzer**. Following it cost about an hour.

Measured signal levels with `m 999`: the high pins read ≈ 2.8 V, which is fine (TB6612 VIH ≈ 2 V).

## 4. Build / flash / run workflow (important gotchas)

1. **Close the `main.c` and `app_config.h` editor tabs in VS Code before external edits** (choose "Don't Save"). VS Code has twice saved its stale buffer over edits made from outside, reverting `app_config.h` once and `main.c` twice. After any edit, check the files on disk.
2. **Stop the old debug session** (red ⏹), then click **Build**, then start debugging (**F5**), then press **Continue**. Pressing the reset button alone re-runs the *old* image.
3. Run `cd ~/Downloads/MCI-main/Project/Lab11 && python3 plot.py /dev/ttyUSB1`, press reset, and keep the robot still while LD4 is on (2 s gyro calibration).
4. Expected boot lines:
   ```
   # Lab 11: balance controller booting
   # gyro WHO_AM_I = 0xD3 ...
   # axes: up=Z fwd=X gyro=Y angle_sign=+1 gyro_sign=-1
   # calibrating gyro - keep the robot STILL...
   # ready: press the blue button (or send 'e') to arm, '?' for parameters
   ```
   If the `# axes:` line is missing, the new firmware isn't on the board.
5. **Do NOT regenerate with CubeMX.** The `.ioc` and the MSP/IT files were edited to set TIM6 priority to 1 and USART2 IRQ priority to 2.
6. pyserial and matplotlib are installed. If the port is busy or missing, run `ls /dev/ttyUSB*`.

## 5. UART commands (type into the plot.py terminal and press Enter; each reply starts with `# Kp=...`)

| Cmd | Action |
|---|---|
| `?` | Print parameters (use it to check the link works) |
| `e` | Arm / disarm (same as the blue button) |
| `m <x>` | Open-loop motor test, both wheels, −999..999. `m 0` stops |
| `z` | Set-point = current filtered angle (hold the robot at its balance point) |
| `s <x>` | Set the set-point in degrees |
| `p <x>` / `i <x>` / `d <x>` | Set Kp / Ki / Kd |
| `v 0` | Plot acc_angle, gyro_rate, filtered_angle, pid_out (default) |
| `v 1` | Raw ax, ay, az, gx, gy, gz, loop_us (axis test) |
| `v 2` | angle, setpoint, P, I, D, out (tuning) |

**LEDs:**
- LD4: gyro calibration.
- LD3: armed.
- LD10: balancing loop active.
- LD7: tilt beyond +1°.
- LD6: tilt beyond −1°.

## 6. Firmware design

```
TIM6 ISR @ 200 Hz (DT = 5 ms)                          main loop
  IMU_Read (I2C accel + SPI gyro, ~1 ms, 3 ms timeout)    Button_Poll (arm/disarm)
  Angle_Update  (complementary filter, a = 0.98)         Telemetry_Process
  PID_Update    (error = angle - setpoint)                 - parse UART line -> commands
  state machine: DISARMED / WAITING / BALANCING / TEST     - print CSV when flag set (20 Hz)
  Motor_SetBoth(out, out) (TB6612 IN1/IN2 + TIM3 PWM)
  every 10th tick -> telemetry flag
```

- **Interrupt priorities:** SysTick 0 (highest), TIM6 1, USART2 2. SysTick must preempt TIM6 so that HAL bus timeouts inside the ISR can expire.
- **PID:**
  - D on measurement (uses the gyro rate).
  - Anti-windup in two ways: conditional integration while saturated, plus an I-term clamp of ±300.
  - Output clamped to ±999.
- **Safety:**
  - |angle − setpoint| > 40° cuts the motors and moves to WAITING.
  - The loop re-arms automatically when the robot is back within 3°.
- **Starting gains:** Kp 60 counts/°, Ki 0, Kd 1.5 counts/(°/s). Not tuned yet.
- **Measured:**
  - Loop time ≈ 960 µs.
  - Upright angle ≈ +4°, so the set-point comes from `z`.
  - Tilt test gives ±22°, with the filtered angle tracking cleanly.
  - Gyro noise after calibration ≈ ±0.5 °/s.

## 7. Manual requirements check (Lab 11 text)

| Requirement | Status |
|---|---|
| Work out the axes yourself; `angle = 0.98(angle+gyro·dt)+0.02·acc` | ✅ `angle.c` |
| Print comma-separated values; dt matches the loop | ✅ |
| Live plot (manual mentions `sensorplot.py` from LMS; we use `plot.py`) | ✅ (have LMS script as a backup) |
| PI/PD/PID, **not P only** | ✅ PD (+ optional I) |
| Filter + PID in the **same fixed-rate timer ISR**; counter-based UART flag | ✅ |
| Anti-windup / output clamp; global DT macro; ODR matched (200 Hz) | ✅ |
| Positive angle → both motors one way; negative → the other | ❌ demo pending |
| Explain to the RA: angle feedback, dt, set-point | Talking points in §9 |
| Evaluation questions (a)–(d) | ❌ to write |

Possible RA question: the manual's pseudocode says sensor reads should be "non-blocking". Ours are short polled HAL reads (≈1 ms total, 3 ms timeout), well within the 5 ms period. The measured loop time of 960 µs proves it.

## 8. Conversation history (summary)

**Session 1** (chat "MCI Lab 11 self-balancing robot"):
- Read the manual and the repo.
- Found bugs in the original single-file `Project/Lab11/main.c`:
  - accelerometer/gyro axis mismatch
  - TIM6 at the same priority as SysTick
  - not modular
- Rewrote the code as modules and added `plot.py`, a README and the project notes.
- Delivered a zip, which the user never unpacked.

**Session 2** (this one):
1. Found that the laptop still had the old single-file code (identical to GitHub `Project/Lab11`). Rebuilt the modular code from session 1, compiled it with arm-none-eabi-gcc 13.3 (0 warnings), and wrote 20 files directly into the laptop folder.
2. Plotter problems:
   - It was run from the wrong directory (MCI_Homework).
   - VS Code had the MCI_Homework project open and debugging, so the wrong firmware was on the board.
   - The port moved from ttyUSB0 to ttyUSB1.
3. Task 1 working. The still plot shows a noisy acc angle against a smooth filtered angle.
4. The tilt test showed tiny angle changes, which meant wrong axes. The `v 1` raw test gave UP = Z, FWD = X, GYRO = Y, gyro sign −1. Set these in `app_config.h`.
5. The edit didn't take effect: VS Code overwrote `app_config.h` from an open buffer, and a stale debug session kept the old image running. Rewrote the file and added the `# axes:` boot line. After a proper reflash the tilt test gave ±22°. ✅
6. Motors didn't run:
   - **No 5 V logic supply** on the shield (there's no Arduino underneath). Fix: Discovery 5V → shield 5V.
   - I wrongly applied the **KS0377** pinout. D11 turned out to be the buzzer, and only one motor worked.
   - Confirmed the correct pinout from the KS0193 kit docs, which match the original wiring. Restored it.
   - Signals measured 1.4 V (too low): something on the shield side loaded the lines. After the user isolated it, the lines read 2.8 V.
   - D7 stuck at 0 V: a PC10 wire problem, which the user fixed.
   - **Both motors now spin with `m 600`.**
7. Checked the manual text against the implementation (§7).

## 9. Report material (draft; the student should rewrite it in their own words)

**Talking points for the RA:**
- **Angle feedback:** every 5 ms the TIM6 ISR reads the IMU and updates the complementary filter. Then error = angle − setpoint, and the PID turns it into PWM from −999 to +999. The sign gives the direction and the magnitude gives the speed. The D term uses the gyro rate (derivative on measurement), so it isn't noisy and doesn't kick when the set-point changes.
- **dt = 5 ms (200 Hz):**
  - It's in the 100–200 Hz range the manual recommends.
  - It matches the sensor ODR (200 Hz accelerometer, about 190 Hz gyro).
  - The robot's fall time constant is about √(L/g) ≈ 90 ms, so that's about 18 samples per time constant.
  - The loop takes about 1 ms, which leaves 4 ms to spare.
- **Filter:** α = 0.98 gives τ = α·dt/(1−α) ≈ 0.25 s. The gyro dominates for fast motion and the accelerometer corrects drift.
- **Set-point:** the upright balance angle, captured with `z` (about +4°), because the centre of mass isn't exactly above the axle.
- **Gains:**
  - Kp = 60: 5° gives 300/999 ≈ 30% duty, and the output saturates at about 17°.
  - Kd = 1.5: a 50 °/s fall adds 75 counts.
  - Ki = 0 at first (PD). Add 0.5–2 later to remove offset.

**Evaluation questions:**
- (a) P reacts to the present error (lean harder → drive harder). I reacts to accumulated error (removes steady offset or bias). D reacts to the rate of change (damping that brakes before overshoot).
- (b)
  - Higher Kp: faster and stiffer, but oscillation or instability if too high, and a fall if too low.
  - Higher Ki: removes offset faster, but adds overshoot, slow oscillation and windup.
  - Higher Kd: more damping, but amplifies noise and vibration (jitter). Too low leaves oscillations undamped.
- (c) **Challenges faced:**
  - working out the sensor axes and signs for the mounting (solved with the raw `v 1` test)
  - stale firmware or editor buffers giving confusing results
  - the motor driver needing a separate 5 V logic supply
  - contradictory vendor pinouts
  - weak logic levels (1.4 V)
  - a large motor dead zone (nothing below about 50% duty)
  - the upright set-point not being 0°
  
  **Tuning strategy:**
  1. Raise Kp until the robot oscillates.
  2. Add Kd until it's damped.
  3. Re-trim the set-point with `z` / `s`.
  4. Add a small Ki.
  5. Compensate the dead zone.
  6. Change one gain at a time, using the `v 2` plots.
  7. Then add an encoder speed loop (cascade) to stop the drift.
- (d) A single-loop linear PID ignores:
  - nonlinearity (sin θ, saturation, dead zone, gearbox backlash)
  - the coupling between tilt and wheel position or velocity, so the robot drifts away
  - battery-voltage changes
  - noise and delay
  
  It also needs hand tuning and has limited robustness. Cascaded loops, LQR, gain scheduling or feed-forward address these limitations.

---

## 10. Full firmware source (as on the laptop, 2026-11-18 18:20)

Only the files we wrote or edited are listed. Everything else is unmodified CubeMX output.
- `Core/Src/stm32f3xx_hal_msp.c`: TIM6 priority 1; USART2 IRQ enabled at priority 2.
- `Core/Src/stm32f3xx_it.c`: `USART2_IRQHandler`, plus an `extern huart2`.
- `Core/Inc/stm32f3xx_it.h`: prototype.
- `Lab11.ioc`: the matching NVIC lines.
- `CMakeLists.txt`: adds the six module sources and `-u _printf_float`.


### `Core/Inc/app_config.h`
```c
/**
 * @file    app_config.h
 * @brief   Every tunable parameter of the Lab 11 / balancing firmware in one place.
 *
 * Hardware: STM32F3 Discovery (STM32F303VCT6) + Keyestudio Ks0193 balance shield (TB6612FNG).
 *  - Accelerometer: on-board LSM303DLHC / LSM303AGR, I2C1 (PB6/PB7), address 0x32
 *  - Gyroscope    : on-board L3GD20 / I3G4250D, SPI1 (PA5/PA6/PA7), chip select PE3
 *  - Control loop : TIM6 update interrupt, 48 MHz / 48 / 5000 = 200 Hz
 *  - Motor PWM    : TIM3, 48 MHz / 48 / 1000 = 1 kHz, ARR = 999
 *  - Telemetry    : USART2 (PA2 = TX, PA3 = RX), 115200 8N1
 */
#ifndef APP_CONFIG_H
#define APP_CONFIG_H

/* ======================= Timing ======================= */
/* Must match TIM6: f = 48 MHz / (PSC+1) / (ARR+1) = 48e6 / 48 / 5000 = 200 Hz.
 * The SAME DT is used by the complementary filter and by the PID controller. */
#define CONTROL_HZ          200
#define DT                  (1.0f / (float)CONTROL_HZ)   /* 0.005 s */
#define TELEMETRY_DIV       10      /* 200 Hz / 10 = 20 lines per second over UART */

/* ======================= Angle estimation ======================= */
#define COMP_ALPHA          0.98f   /* angle = a*(angle + gyro*dt) + (1-a)*acc_angle
                                     * time constant tau = a*dt/(1-a) = 0.245 s          */
#define GYRO_CAL_SAMPLES    400     /* 400 x 5 ms = 2 s of averaging at start-up (keep still!) */

/*
 * Axis selection -- depends on how the Discovery board is mounted on the robot.
 * Run the firmware, type "v 1" in the terminal (raw mode) and look at the numbers:
 *   ACC_UP_AXIS    : the accelerometer axis that reads about +1 g / -1 g while the robot stands upright
 *   ACC_FWD_AXIS   : the accelerometer axis that changes the most when the robot tips forward/backward
 *   GYRO_AXLE_AXIS : the gyro axis parallel to the wheel axle (the one that reacts when you tip it)
 * Then use ANGLE_SIGN so that tipping FORWARD gives a POSITIVE angle, and
 * GYRO_SIGN so that the gyro rate is POSITIVE while tipping forward.
 *
 *   Board lying flat (chip side up), wheel axle along board X  -> UP=Z, FWD=Y, GYRO=X
 *   Board lying flat (chip side up), wheel axle along board Y  -> UP=Z, FWD=X, GYRO=Y
 *   Board standing vertical, USB edge up, axle along board X   -> UP=Y, FWD=Z, GYRO=X
 *
 * Note: accelerometer and gyro must describe the SAME rotation: rotation about X shows up
 * in the Y/Z accelerometer axes, rotation about Y shows up in the X/Z axes, and so on.
 */
/* Measured on the robot (v 1 test, 2026-11-18): board flat on top, axle along board Y.
 * Upright az = +0.96 g; tipping forward -> ax negative, gy negative. */
#define ACC_UP_AXIS         IMU_Z
#define ACC_FWD_AXIS        IMU_X
#define GYRO_AXLE_AXIS      IMU_Y
#define ANGLE_SIGN          (1.0f)
#define GYRO_SIGN           (-1.0f)

/* ======================= PID controller ======================= */
/* Output units: PWM counts (-999..+999).  Angle in degrees, rate in deg/s.
 * error = angle - setpoint ; positive output drives the wheels "forward" (= under the tilt). */
#define PID_KP_DEFAULT      60.0f   /* counts per degree                                */
#define PID_KI_DEFAULT      0.0f    /* counts per (degree * second) -- start at 0 (PD)  */
#define PID_KD_DEFAULT      1.5f    /* counts per (degree / second)                     */
#define SETPOINT_DEFAULT    0.0f    /* degrees; type "z" while holding the robot at its balance point */
#define PID_OUT_LIMIT       999.0f  /* = TIM3 ARR (100 % duty)                          */
#define PID_I_LIMIT         300.0f  /* anti-windup clamp on the integral contribution   */

/* ======================= Safety / arming ======================= */
#define FALL_ANGLE_DEG      40.0f   /* |angle - setpoint| beyond this -> motors off      */
#define REARM_ANGLE_DEG     3.0f    /* after a fall, restart only once lifted within this */

/* ======================= Motors (TB6612FNG on the shield) ======================= */
#define PWM_MAX             999     /* TIM3 ARR                                          */
#define MOTOR_DEADZONE      0       /* duty below which the wheels don't turn; measure with "m <duty>" */
#define MOTOR_L_INVERT      0       /* set to 1 if this wheel turns the wrong way for "m 300" */
#define MOTOR_R_INVERT      0

#endif /* APP_CONFIG_H */
```

### `Core/Inc/imu.h`
```c
/**
 * @file    imu.h
 * @brief   Driver for the STM32F3 Discovery on-board IMU:
 *          accelerometer LSM303DLHC/LSM303AGR (I2C1) and gyroscope L3GD20/I3G4250D (SPI1).
 */
#ifndef IMU_H
#define IMU_H

#include "stm32f3xx_hal.h"

enum { IMU_X = 0, IMU_Y = 1, IMU_Z = 2 };

typedef struct {
  float acc[3];   /* acceleration in g                      */
  float gyro[3];  /* angular rate in deg/s, bias removed     */
} IMU_Data_t;

/** Configure both sensors (200 Hz output data rate). Returns HAL_OK if both answered. */
HAL_StatusTypeDef IMU_Init(I2C_HandleTypeDef *hi2c, SPI_HandleTypeDef *hspi);

/** Gyro WHO_AM_I register: 0xD4 = L3GD20, 0xD3 = I3G4250D. 0 if no answer. */
uint8_t IMU_GyroWhoAmI(void);

/** Read all six axes (blocking, ~1 ms). Safe to call from the control ISR. */
HAL_StatusTypeDef IMU_Read(IMU_Data_t *d);

/** Average the gyro at rest to remove its zero-rate offset. Robot must be still. */
void IMU_CalibrateGyro(uint16_t samples);

#endif /* IMU_H */
```

### `Core/Src/imu.c`
```c
/**
 * @file    imu.c
 * @brief   On-board IMU driver (accelerometer over I2C, gyroscope over SPI).
 */
#include "imu.h"

/* ---------- Accelerometer (LSM303DLHC / LSM303AGR) ---------- */
#define ACC_ADDR            0x32    /* 0x19 << 1                                     */
#define ACC_CTRL_REG1_A     0x20
#define ACC_CTRL_REG4_A     0x23
#define ACC_OUT_X_L_A       0x28
#define ACC_AUTO_INC        0x80    /* MSB of sub-address = auto increment           */
#define ACC_REG1_200HZ_XYZ  0x67    /* ODR = 200 Hz, normal mode, X/Y/Z enabled       */
#define ACC_REG4_BDU_2G_HR  0x88    /* block data update, +-2 g, high resolution     */
#define ACC_LSB_PER_G       16384.0f /* +-2 g, data left-justified in 16 bits         */

/* ---------- Gyroscope (L3GD20 / I3G4250D) ---------- */
#define GYRO_WHO_AM_I       0x0F
#define GYRO_CTRL_REG1      0x20
#define GYRO_CTRL_REG4      0x23
#define GYRO_OUT_X_L        0x28
#define GYRO_READ           0x80
#define GYRO_AUTO_INC       0x40
#define GYRO_REG1_200HZ_XYZ 0x4F    /* ODR ~190-200 Hz, power on, X/Y/Z enabled       */
#define GYRO_REG4_BDU_245   0x80    /* block data update, +-245 dps                   */
#define GYRO_DPS_PER_LSB    0.00875f /* 8.75 mdps/LSB at +-245 dps                     */

#define GYRO_CS_PORT        GPIOE
#define GYRO_CS_PIN         GPIO_PIN_3
#define CS_LOW()            HAL_GPIO_WritePin(GYRO_CS_PORT, GYRO_CS_PIN, GPIO_PIN_RESET)
#define CS_HIGH()           HAL_GPIO_WritePin(GYRO_CS_PORT, GYRO_CS_PIN, GPIO_PIN_SET)

#define BUS_TIMEOUT_MS      3

static I2C_HandleTypeDef *s_i2c;
static SPI_HandleTypeDef *s_spi;
static float s_gyro_bias[3];

static HAL_StatusTypeDef gyro_write(uint8_t reg, uint8_t val)
{
  uint8_t tx[2] = { reg, val };
  CS_LOW();
  HAL_StatusTypeDef st = HAL_SPI_Transmit(s_spi, tx, 2, BUS_TIMEOUT_MS);
  CS_HIGH();
  return st;
}

static HAL_StatusTypeDef gyro_read(uint8_t reg, uint8_t *buf, uint16_t n)
{
  uint8_t cmd = GYRO_READ | (n > 1 ? GYRO_AUTO_INC : 0) | reg;
  CS_LOW();
  HAL_StatusTypeDef st = HAL_SPI_Transmit(s_spi, &cmd, 1, BUS_TIMEOUT_MS);
  if (st == HAL_OK) st = HAL_SPI_Receive(s_spi, buf, n, BUS_TIMEOUT_MS);
  CS_HIGH();
  return st;
}

static HAL_StatusTypeDef acc_write(uint8_t reg, uint8_t val)
{
  return HAL_I2C_Mem_Write(s_i2c, ACC_ADDR, reg, I2C_MEMADD_SIZE_8BIT, &val, 1, 10);
}

/* Raw read without bias removal (used by calibration as well). */
static HAL_StatusTypeDef read_raw(IMU_Data_t *d)
{
  uint8_t a[6], g[6];

  if (HAL_I2C_Mem_Read(s_i2c, ACC_ADDR, ACC_OUT_X_L_A | ACC_AUTO_INC,
                       I2C_MEMADD_SIZE_8BIT, a, 6, BUS_TIMEOUT_MS) != HAL_OK)
    return HAL_ERROR;
  if (gyro_read(GYRO_OUT_X_L, g, 6) != HAL_OK)
    return HAL_ERROR;

  for (int i = 0; i < 3; i++) {
    int16_t ra = (int16_t)((a[2 * i + 1] << 8) | a[2 * i]);
    int16_t rg = (int16_t)((g[2 * i + 1] << 8) | g[2 * i]);
    d->acc[i]  = ra / ACC_LSB_PER_G;
    d->gyro[i] = rg * GYRO_DPS_PER_LSB;
  }
  return HAL_OK;
}

HAL_StatusTypeDef IMU_Init(I2C_HandleTypeDef *hi2c, SPI_HandleTypeDef *hspi)
{
  HAL_StatusTypeDef st = HAL_OK;
  s_i2c = hi2c;
  s_spi = hspi;
  CS_HIGH();

  if (acc_write(ACC_CTRL_REG1_A, ACC_REG1_200HZ_XYZ) != HAL_OK) st = HAL_ERROR;
  if (acc_write(ACC_CTRL_REG4_A, ACC_REG4_BDU_2G_HR) != HAL_OK) st = HAL_ERROR;

  if (gyro_write(GYRO_CTRL_REG1, GYRO_REG1_200HZ_XYZ) != HAL_OK) st = HAL_ERROR;
  if (gyro_write(GYRO_CTRL_REG4, GYRO_REG4_BDU_245) != HAL_OK) st = HAL_ERROR;
  if (IMU_GyroWhoAmI() == 0x00 || IMU_GyroWhoAmI() == 0xFF) st = HAL_ERROR;

  HAL_Delay(50);                  /* let both sensors produce their first samples */
  return st;
}

uint8_t IMU_GyroWhoAmI(void)
{
  uint8_t id = 0;
  if (gyro_read(GYRO_WHO_AM_I, &id, 1) != HAL_OK) return 0;
  return id;
}

HAL_StatusTypeDef IMU_Read(IMU_Data_t *d)
{
  if (read_raw(d) != HAL_OK) return HAL_ERROR;
  for (int i = 0; i < 3; i++) d->gyro[i] -= s_gyro_bias[i];
  return HAL_OK;
}

void IMU_CalibrateGyro(uint16_t samples)
{
  float sum[3] = { 0 };
  uint16_t n = 0;
  IMU_Data_t d;

  for (uint16_t k = 0; k < samples; k++) {
    if (read_raw(&d) == HAL_OK) {
      for (int i = 0; i < 3; i++) sum[i] += d.gyro[i];
      n++;
    }
    HAL_Delay(5);
  }
  for (int i = 0; i < 3; i++) s_gyro_bias[i] = n ? sum[i] / n : 0.0f;
}
```

### `Core/Inc/angle.h`
```c
/**
 * @file    angle.h
 * @brief   Tilt-angle estimation: accelerometer angle + complementary filter.
 */
#ifndef ANGLE_H
#define ANGLE_H

#include "imu.h"

typedef struct {
  float acc_angle;   /* tilt from the accelerometer only (deg) - noisy, no drift  */
  float gyro_rate;   /* rate about the wheel axle (deg/s)                         */
  float angle;       /* complementary-filtered tilt (deg)                         */
} Angle_t;

/** Start the filter from the accelerometer angle so it doesn't need to converge. */
void  Angle_Init(Angle_t *a, const IMU_Data_t *d);

/** One filter step; must be called every DT seconds. */
void  Angle_Update(Angle_t *a, const IMU_Data_t *d);

/** Accelerometer-only tilt angle in degrees (uses the axes from app_config.h). */
float Angle_FromAccel(const IMU_Data_t *d);

/** Gyro rate about the wheel axle in deg/s (uses the axis from app_config.h). */
float Angle_RateFromGyro(const IMU_Data_t *d);

#endif /* ANGLE_H */
```

### `Core/Src/angle.c`
```c
/**
 * @file    angle.c
 * @brief   Tilt-angle estimation with a complementary filter.
 *
 *   angle = 0.98 * (angle + gyro_rate * dt) + 0.02 * acc_angle
 *
 * The gyro term follows fast motion but drifts (integrated bias); the accelerometer term
 * is drift-free but noisy and disturbed by the robot's own acceleration. The 0.98/0.02
 * weights make the gyro dominate below ~0.25 s and the accelerometer dominate beyond it.
 */
#include "angle.h"
#include "app_config.h"
#include <math.h>

#define RAD2DEG 57.2957795f

float Angle_FromAccel(const IMU_Data_t *d)
{
  /* Tipping forward by theta: the up-axis reads cos(theta) g and the forward axis
   * reads -sin(theta) g, so theta = atan2(-fwd, up). ANGLE_SIGN fixes mounting. */
  return ANGLE_SIGN * atan2f(-d->acc[ACC_FWD_AXIS], d->acc[ACC_UP_AXIS]) * RAD2DEG;
}

float Angle_RateFromGyro(const IMU_Data_t *d)
{
  return GYRO_SIGN * d->gyro[GYRO_AXLE_AXIS];
}

void Angle_Init(Angle_t *a, const IMU_Data_t *d)
{
  a->acc_angle = Angle_FromAccel(d);
  a->gyro_rate = 0.0f;
  a->angle     = a->acc_angle;
}

void Angle_Update(Angle_t *a, const IMU_Data_t *d)
{
  a->acc_angle = Angle_FromAccel(d);
  a->gyro_rate = Angle_RateFromGyro(d);
  a->angle     = COMP_ALPHA * (a->angle + a->gyro_rate * DT)
               + (1.0f - COMP_ALPHA) * a->acc_angle;
}
```

### `Core/Inc/pid.h`
```c
/**
 * @file    pid.h
 * @brief   Position (angle) PID controller with anti-windup and output clamping.
 */
#ifndef PID_H
#define PID_H

typedef struct {
  float kp, ki, kd;     /* gains                                            */
  float out_limit;      /* |output| clamp (PWM counts)                      */
  float i_limit;        /* |integral contribution| clamp (anti-windup)      */
  /* state / last terms (handy for telemetry) */
  float p_term, i_term, d_term, out;
} PID_t;

void  PID_Init(PID_t *c, float kp, float ki, float kd, float out_limit, float i_limit);
void  PID_Reset(PID_t *c);

/**
 * One PID step, called every dt seconds.
 * error = measurement - setpoint (an inverted pendulum is corrected by driving
 * the wheels *towards* the tilt, so a positive tilt must give a positive output).
 * The D term uses the measured rate (gyro) instead of differentiating the error:
 * no derivative kick on set-point changes and much less noise.
 */
float PID_Update(PID_t *c, float setpoint, float measurement, float meas_rate, float dt);

#endif /* PID_H */
```

### `Core/Src/pid.c`
```c
/**
 * @file    pid.c
 * @brief   Position PID controller.
 */
#include "pid.h"

static float clampf(float x, float lim)
{
  if (x >  lim) return  lim;
  if (x < -lim) return -lim;
  return x;
}

void PID_Init(PID_t *c, float kp, float ki, float kd, float out_limit, float i_limit)
{
  c->kp = kp; c->ki = ki; c->kd = kd;
  c->out_limit = out_limit;
  c->i_limit   = i_limit;
  PID_Reset(c);
}

void PID_Reset(PID_t *c)
{
  c->p_term = c->i_term = c->d_term = c->out = 0.0f;
}

float PID_Update(PID_t *c, float setpoint, float measurement, float meas_rate, float dt)
{
  float error = measurement - setpoint;

  c->p_term = c->kp * error;
  c->d_term = c->kd * meas_rate;            /* d(error)/dt = d(angle)/dt = gyro rate */

  /* Anti-windup 1: conditional integration - stop integrating while the output is
   * saturated and the error would push it further into saturation. */
  int saturated = (c->out >=  c->out_limit && error > 0.0f) ||
                  (c->out <= -c->out_limit && error < 0.0f);
  if (!saturated)
    c->i_term += c->ki * error * dt;

  /* Anti-windup 2: hard clamp on the integral contribution. */
  c->i_term = clampf(c->i_term, c->i_limit);

  c->out = clampf(c->p_term + c->i_term + c->d_term, c->out_limit);
  return c->out;
}
```

### `Core/Inc/motor.h`
```c
/**
 * @file    motor.h
 * @brief   Driver for the two DC motors through the TB6612FNG on the Keyestudio shield.
 *
 * Wiring (STM32 -> shield). Pins are the ones configured in Lab11.ioc; the shield-side
 * D-pin for each IN line follows the manual's pin table (right: D8/D12, left: D7/D6) -
 * check against your jumper wires:
 *   PC6  (TIM3_CH1) -> D10  PWM right motor
 *   PA4  (TIM3_CH2) -> D9   PWM left motor
 *   PA1             -> D8   right IN1
 *   PF4             -> D12  right IN2
 *   PC10            -> D7   left IN1
 *   PC9             -> D6   left IN2
 *   GND             -> GND  (common ground is mandatory)
 * If a wheel turns the wrong way, swap its IN pins or set MOTOR_x_INVERT in app_config.h.
 */
#ifndef MOTOR_H
#define MOTOR_H

#include "stm32f3xx_hal.h"

typedef enum { MOTOR_LEFT = 0, MOTOR_RIGHT = 1 } Motor_Id_t;

void Motor_Init(TIM_HandleTypeDef *htim);

/** speed in PWM counts, -999..+999. Positive = drive the robot forward. */
void Motor_Set(Motor_Id_t m, float speed);
void Motor_SetBoth(float left, float right);
void Motor_StopAll(void);

#endif /* MOTOR_H */
```

### `Core/Src/motor.c`
```c
/**
 * @file    motor.c
 * @brief   TB6612FNG dual H-bridge driver: direction on two GPIOs, speed on TIM3 PWM.
 *
 *   IN1 IN2 | motor
 *    1   0  | forward
 *    0   1  | reverse
 *    0   0  | stop (coast)
 */
#include "motor.h"
#include "app_config.h"

typedef struct {
  GPIO_TypeDef *in1_port; uint16_t in1_pin;
  GPIO_TypeDef *in2_port; uint16_t in2_pin;
  uint32_t      channel;
  int           invert;
} Motor_Hw_t;

static TIM_HandleTypeDef *s_tim;

static const Motor_Hw_t s_motor[2] = {
  [MOTOR_LEFT]  = { GPIOC, GPIO_PIN_10, GPIOC, GPIO_PIN_9, TIM_CHANNEL_2, MOTOR_L_INVERT },
  [MOTOR_RIGHT] = { GPIOA, GPIO_PIN_1,  GPIOF, GPIO_PIN_4, TIM_CHANNEL_1, MOTOR_R_INVERT },
};

void Motor_Init(TIM_HandleTypeDef *htim)
{
  s_tim = htim;
  HAL_TIM_PWM_Start(s_tim, TIM_CHANNEL_1);
  HAL_TIM_PWM_Start(s_tim, TIM_CHANNEL_2);
  Motor_StopAll();
}

void Motor_Set(Motor_Id_t id, float speed)
{
  const Motor_Hw_t *m = &s_motor[id];
  if (m->invert) speed = -speed;

  GPIO_PinState in1 = GPIO_PIN_RESET, in2 = GPIO_PIN_RESET;
  float mag = speed;
  if (speed > 0.5f)       { in1 = GPIO_PIN_SET; }
  else if (speed < -0.5f) { in2 = GPIO_PIN_SET; mag = -speed; }
  else                    { mag = 0.0f; }

  /* Dead-zone compensation: map (0, PWM_MAX] onto (MOTOR_DEADZONE, PWM_MAX] so small
   * controller outputs still overcome the gearbox friction. */
  uint32_t duty = 0;
  if (mag > 0.0f) {
    if (mag > PWM_MAX) mag = PWM_MAX;
    duty = (uint32_t)(MOTOR_DEADZONE + mag * (PWM_MAX - MOTOR_DEADZONE) / (float)PWM_MAX);
  }

  HAL_GPIO_WritePin(m->in1_port, m->in1_pin, in1);
  HAL_GPIO_WritePin(m->in2_port, m->in2_pin, in2);
  __HAL_TIM_SET_COMPARE(s_tim, m->channel, duty);
}

void Motor_SetBoth(float left, float right)
{
  Motor_Set(MOTOR_LEFT, left);
  Motor_Set(MOTOR_RIGHT, right);
}

void Motor_StopAll(void)
{
  Motor_SetBoth(0.0f, 0.0f);
}
```

### `Core/Inc/control.h`
```c
/**
 * @file    control.h
 * @brief   Fixed-rate balance control loop (runs in the TIM6 interrupt at CONTROL_HZ).
 *
 *   TIM6 ISR (every DT):  read IMU -> complementary filter -> PID -> motors -> telemetry flag
 *   main loop          :  button, UART commands, UART printing (slow, non-critical work)
 */
#ifndef CONTROL_H
#define CONTROL_H

#include <stdint.h>
#include "imu.h"
#include "angle.h"
#include "pid.h"

typedef enum {
  CTRL_DISARMED = 0,   /* motors off (blue button / "e" command toggles)        */
  CTRL_WAITING,        /* armed, waiting for the robot to be held near upright  */
  CTRL_BALANCING,      /* closed loop running                                   */
  CTRL_MOTOR_TEST      /* open-loop motor test ("m <duty>" command)             */
} Ctrl_State_t;

/** Consistent copy of the loop's variables for printing. */
typedef struct {
  IMU_Data_t   imu;
  Angle_t      ang;
  float        setpoint;
  float        p, i, d, out;
  Ctrl_State_t state;
  uint32_t     loop_us;      /* execution time of one control step   */
  uint32_t     imu_errors;   /* failed IMU reads since boot          */
} Ctrl_Snapshot_t;

/** Initialise motors/filter/PID. IMU must be initialised and calibrated before. */
void Control_Init(void);

/** The control step - call from HAL_TIM_PeriodElapsedCallback for TIM6 only. */
void Control_Step(void);

/** Returns 1 (and clears it) every TELEMETRY_DIV control steps. */
uint8_t Control_TelemetryDue(void);
void    Control_GetSnapshot(Ctrl_Snapshot_t *s);

/* ---- run-time parameters (from the button / UART commands) ---- */
void  Control_ToggleArm(void);
void  Control_SetArmed(uint8_t on);
void  Control_SetGains(float kp, float ki, float kd);
PID_t Control_GetPid(void);
void  Control_SetSetpoint(float deg);
float Control_GetSetpoint(void);
void  Control_ZeroSetpoint(void);          /* setpoint = current filtered angle */
void  Control_MotorTest(float duty);       /* 0 ends the test                   */

#endif /* CONTROL_H */
```

### `Core/Src/control.c`
```c
/**
 * @file    control.c
 * @brief   200 Hz balance loop: IMU -> complementary filter -> PID -> motors.
 *
 * Everything that needs a constant dt lives here and is executed from the TIM6
 * interrupt, so UART printing in the main loop can never disturb the sample time.
 */
#include "control.h"
#include "motor.h"
#include "app_config.h"
#include "main.h"
#include <math.h>

static IMU_Data_t   s_imu;
static Angle_t      s_ang;
static PID_t        s_pid;
static volatile float        s_setpoint   = SETPOINT_DEFAULT;
static volatile Ctrl_State_t s_state      = CTRL_DISARMED;
static volatile float        s_test_duty  = 0.0f;
static volatile uint8_t      s_tlm_due    = 0;
static volatile uint32_t     s_loop_us    = 0;
static volatile uint32_t     s_imu_errors = 0;

void Control_Init(void)
{
  /* DWT cycle counter: used only to measure how long one control step takes. */
  CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
  DWT->CYCCNT = 0;
  DWT->CTRL  |= DWT_CTRL_CYCCNTENA_Msk;

  PID_Init(&s_pid, PID_KP_DEFAULT, PID_KI_DEFAULT, PID_KD_DEFAULT, PID_OUT_LIMIT, PID_I_LIMIT);
  if (IMU_Read(&s_imu) != HAL_OK) s_imu_errors++;
  Angle_Init(&s_ang, &s_imu);
}

static void set_led(uint16_t pin, int on)
{
  HAL_GPIO_WritePin(GPIOE, pin, on ? GPIO_PIN_SET : GPIO_PIN_RESET);
}

void Control_Step(void)
{
  static uint8_t tlm_div = 0;
  uint32_t t0 = DWT->CYCCNT;

  /* 1) sensors + 2) complementary filter (same DT as the PID) */
  if (IMU_Read(&s_imu) == HAL_OK)
    Angle_Update(&s_ang, &s_imu);
  else
    s_imu_errors++;

  float err = s_ang.angle - s_setpoint;

  /* 3) PID on the filtered angle - always computed so it can be plotted, even disarmed */
  PID_Update(&s_pid, s_setpoint, s_ang.angle, s_ang.gyro_rate, DT);

  /* 4) state machine + motors */
  switch (s_state) {
    case CTRL_DISARMED:
      Motor_StopAll();
      PID_Reset(&s_pid);
      break;

    case CTRL_WAITING:                       /* armed: start once (almost) upright */
      Motor_StopAll();
      PID_Reset(&s_pid);
      if (fabsf(err) < REARM_ANGLE_DEG) s_state = CTRL_BALANCING;
      break;

    case CTRL_BALANCING:
      if (fabsf(err) > FALL_ANGLE_DEG) {     /* fallen over: cut motors, wait for pick-up */
        Motor_StopAll();
        PID_Reset(&s_pid);
        s_state = CTRL_WAITING;
      } else {
        Motor_SetBoth(s_pid.out, s_pid.out);
      }
      break;

    case CTRL_MOTOR_TEST:
      Motor_SetBoth(s_test_duty, s_test_duty);
      break;
  }

  /* status LEDs: LD3 = armed, LD10 = balancing, LD7 = tilted forward, LD6 = tilted back */
  set_led(LD3_Pin,  s_state != CTRL_DISARMED);
  set_led(LD10_Pin, s_state == CTRL_BALANCING);
  set_led(LD7_Pin,  err >  1.0f);
  set_led(LD6_Pin,  err < -1.0f);

  /* 5) telemetry is printed by the main loop at CONTROL_HZ / TELEMETRY_DIV */
  if (++tlm_div >= TELEMETRY_DIV) { tlm_div = 0; s_tlm_due = 1; }

  s_loop_us = (DWT->CYCCNT - t0) / (SystemCoreClock / 1000000U);
}

uint8_t Control_TelemetryDue(void)
{
  if (!s_tlm_due) return 0;
  s_tlm_due = 0;
  return 1;
}

void Control_GetSnapshot(Ctrl_Snapshot_t *s)
{
  __disable_irq();                           /* copy atomically w.r.t. the ISR */
  s->imu        = s_imu;
  s->ang        = s_ang;
  s->setpoint   = s_setpoint;
  s->p          = s_pid.p_term;
  s->i          = s_pid.i_term;
  s->d          = s_pid.d_term;
  s->out        = s_pid.out;
  s->state      = s_state;
  s->loop_us    = s_loop_us;
  s->imu_errors = s_imu_errors;
  __enable_irq();
}

void Control_SetArmed(uint8_t on)
{
  s_state = on ? CTRL_WAITING : CTRL_DISARMED;
}

void Control_ToggleArm(void)
{
  Control_SetArmed(s_state == CTRL_DISARMED);
}

void Control_SetGains(float kp, float ki, float kd)
{
  __disable_irq();
  s_pid.kp = kp; s_pid.ki = ki; s_pid.kd = kd;
  s_pid.i_term = 0.0f;
  __enable_irq();
}

PID_t Control_GetPid(void)
{
  __disable_irq();
  PID_t c = s_pid;
  __enable_irq();
  return c;
}

void  Control_SetSetpoint(float deg) { s_setpoint = deg; }
float Control_GetSetpoint(void)      { return s_setpoint; }
void  Control_ZeroSetpoint(void)     { s_setpoint = s_ang.angle; }

void Control_MotorTest(float duty)
{
  if (duty == 0.0f) {
    s_state = CTRL_DISARMED;
  } else {
    s_test_duty = duty;
    s_state = CTRL_MOTOR_TEST;
  }
}
```

### `Core/Inc/telemetry.h`
```c
/**
 * @file    telemetry.h
 * @brief   UART2 output (comma-separated, for plotting) and a small command parser for
 *          tuning the controller live, without re-flashing.
 *
 * Output modes ("v <n>"):
 *   0  acc_angle, gyro_rate, filtered_angle, pid_out            (default, Lab 11 plot)
 *   1  ax, ay, az, gx, gy, gz, loop_us                           (raw IMU, axis test)
 *   2  filtered_angle, setpoint, p_term, i_term, d_term, pid_out (tuning)
 *
 * Commands (end with Enter):
 *   e            arm / disarm motors (same as the blue button)
 *   p <x>        set Kp          i <x>  set Ki          d <x>  set Kd
 *   s <x>        set the set-point in degrees
 *   z            set-point = current angle (hold the robot at its balance point first)
 *   m <x>        open-loop motor test, both wheels at duty x (-999..999); "m 0" stops
 *   v <n>        output mode (see above)
 *   ?            print the current parameters
 */
#ifndef TELEMETRY_H
#define TELEMETRY_H

#include "stm32f3xx_hal.h"

void Telemetry_Init(UART_HandleTypeDef *huart);
void Telemetry_Print(const char *msg);

/** Call often from the main loop: prints telemetry when due and executes commands. */
void Telemetry_Process(void);

/** Must be called from HAL_UART_RxCpltCallback. */
void Telemetry_RxCallback(UART_HandleTypeDef *huart);

#endif /* TELEMETRY_H */
```

### `Core/Src/telemetry.c`
```c
/**
 * @file    telemetry.c
 * @brief   UART telemetry + command interface (see telemetry.h for the command list).
 */
#include "telemetry.h"
#include "control.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define LINE_MAX 32

static UART_HandleTypeDef *s_uart;
static uint8_t           s_rx_byte;
static char              s_line[LINE_MAX];
static volatile uint8_t  s_line_len   = 0;
static volatile uint8_t  s_line_ready = 0;
static uint8_t           s_mode       = 0;

void Telemetry_Init(UART_HandleTypeDef *huart)
{
  s_uart = huart;
  HAL_UART_Receive_IT(s_uart, &s_rx_byte, 1);
}

void Telemetry_Print(const char *msg)
{
  HAL_UART_Transmit(s_uart, (const uint8_t *)msg, strlen(msg), 50);
}

/* RX interrupt: collect one line, hand it to the main loop. */
void Telemetry_RxCallback(UART_HandleTypeDef *huart)
{
  if (huart != s_uart) return;
  char c = (char)s_rx_byte;

  if (!s_line_ready) {
    if (c == '\r' || c == '\n') {
      if (s_line_len) { s_line[s_line_len] = '\0'; s_line_ready = 1; }
    } else if (s_line_len < LINE_MAX - 1) {
      s_line[s_line_len++] = c;
    }
  }
  HAL_UART_Receive_IT(s_uart, &s_rx_byte, 1);
}

/* Keep receiving after overrun/noise errors (e.g. while a long print is going out). */
void HAL_UART_ErrorCallback(UART_HandleTypeDef *huart)
{
  if (huart == s_uart) HAL_UART_Receive_IT(s_uart, &s_rx_byte, 1);
}

static void print_params(void)
{
  char buf[160];
  PID_t c = Control_GetPid();
  snprintf(buf, sizeof buf, "# Kp=%.3f Ki=%.3f Kd=%.3f setpoint=%.2f mode=%u\r\n",
           c.kp, c.ki, c.kd, Control_GetSetpoint(), s_mode);
  Telemetry_Print(buf);
}

static void execute(const char *cmd)
{
  char  op  = cmd[0];
  float val = (strlen(cmd) > 1) ? strtof(cmd + 1, NULL) : 0.0f;
  PID_t c   = Control_GetPid();

  switch (op) {
    case 'e': Control_ToggleArm(); break;
    case 'p': Control_SetGains(val, c.ki, c.kd); break;
    case 'i': Control_SetGains(c.kp, val, c.kd); break;
    case 'd': Control_SetGains(c.kp, c.ki, val); break;
    case 's': Control_SetSetpoint(val); break;
    case 'z': Control_ZeroSetpoint(); break;
    case 'm': Control_MotorTest(val); break;
    case 'v': s_mode = (uint8_t)val; break;
    case '?': break;
    default:  Telemetry_Print("# unknown command\r\n"); return;
  }
  print_params();                 /* echo the new state (lines starting with '#' are ignored by the plotter) */
}

static void print_telemetry(void)
{
  Ctrl_Snapshot_t s;
  char buf[128];
  int n;

  Control_GetSnapshot(&s);
  switch (s_mode) {
    case 1:
      n = snprintf(buf, sizeof buf, "%.3f,%.3f,%.3f,%.2f,%.2f,%.2f,%lu\r\n",
                   s.imu.acc[0], s.imu.acc[1], s.imu.acc[2],
                   s.imu.gyro[0], s.imu.gyro[1], s.imu.gyro[2],
                   (unsigned long)s.loop_us);
      break;
    case 2:
      n = snprintf(buf, sizeof buf, "%.2f,%.2f,%.1f,%.1f,%.1f,%.1f\r\n",
                   s.ang.angle, s.setpoint, s.p, s.i, s.d, s.out);
      break;
    default:
      n = snprintf(buf, sizeof buf, "%.2f,%.2f,%.2f,%.1f\r\n",
                   s.ang.acc_angle, s.ang.gyro_rate, s.ang.angle, s.out);
      break;
  }
  if (n > 0) HAL_UART_Transmit(s_uart, (uint8_t *)buf, (uint16_t)n, 20);
}

void Telemetry_Process(void)
{
  if (s_line_ready) {
    char cmd[LINE_MAX];
    strcpy(cmd, s_line);
    s_line_len = 0;
    s_line_ready = 0;
    execute(cmd);
  }
  if (Control_TelemetryDue()) print_telemetry();
}
```

### `Core/Src/main.c`: USER CODE sections only (the rest is CubeMX)
```c
/* USER CODE BEGIN Includes */
#include <stdio.h>
#include "app_config.h"
#include "imu.h"
#include "motor.h"
#include "control.h"
#include "telemetry.h"

/* USER CODE END Includes */
...
/* USER CODE BEGIN PFP */
static void Button_Poll(void);

/* USER CODE END PFP */
...
  /* USER CODE BEGIN 2 */
  char msg[96];
  Motor_Init(&htim3);                       /* PWM running, both motors stopped */
  Telemetry_Init(&huart2);
  Telemetry_Print("\r\n# Lab 11: balance controller booting\r\n");

  HAL_Delay(300);
  if (IMU_Init(&hi2c1, &hspi1) != HAL_OK)
    Telemetry_Print("# IMU init FAILED - check the board\r\n");
  snprintf(msg, sizeof msg, "# gyro WHO_AM_I = 0x%02X (D4 = L3GD20, D3 = I3G4250D)\r\n",
           IMU_GyroWhoAmI());
  Telemetry_Print(msg);
  snprintf(msg, sizeof msg, "# axes: up=%c fwd=%c gyro=%c angle_sign=%+d gyro_sign=%+d\r\n",
           "XYZ"[ACC_UP_AXIS], "XYZ"[ACC_FWD_AXIS], "XYZ"[GYRO_AXLE_AXIS],
           (int)ANGLE_SIGN, (int)GYRO_SIGN);
  Telemetry_Print(msg);

  Telemetry_Print("# calibrating gyro - keep the robot STILL...\r\n");
  HAL_GPIO_WritePin(GPIOE, LD4_Pin, GPIO_PIN_SET);
  IMU_CalibrateGyro(GYRO_CAL_SAMPLES);
  HAL_GPIO_WritePin(GPIOE, LD4_Pin, GPIO_PIN_RESET);

  Control_Init();
  HAL_TIM_Base_Start_IT(&htim6);            /* 200 Hz control loop starts here */
  Telemetry_Print("# ready: press the blue button (or send 'e') to arm, '?' for parameters\r\n");

  /* USER CODE END 2 */
...
    /* USER CODE BEGIN 3 */
    Button_Poll();                          /* arm / disarm                      */
    Telemetry_Process();                    /* UART commands + 20 Hz telemetry   */
  }
  /* USER CODE END 3 */
...
/* USER CODE BEGIN 4 */
/**
  * @brief TIM6 update interrupt: the fixed-rate (CONTROL_HZ) control loop.
  */
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
  if (htim->Instance == TIM6) Control_Step();
}

/**
  * @brief UART receive complete: one command character arrived.
  */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
  Telemetry_RxCallback(huart);
}

/**
  * @brief Blue user button (PA0) toggles the motors, debounced without blocking.
  */
static void Button_Poll(void)
{
  static uint8_t  prev = 0;
  static uint32_t last_ms = 0;
  uint8_t now = (uint8_t)HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);

  if (now && !prev && (HAL_GetTick() - last_ms) > 250) {
    last_ms = HAL_GetTick();
    Control_ToggleArm();
  }
  prev = now;
}

/* USER CODE END 4 */
...
```

### `CMakeLists.txt` (user section)
```cmake
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
    Core/Src/imu.c
    Core/Src/angle.c
    Core/Src/pid.c
    Core/Src/motor.c
    Core/Src/control.c
    Core/Src/telemetry.c
)
target_link_options(${CMAKE_PROJECT_NAME} PRIVATE -u _printf_float)
```

### `plot.py`
```python
"""
Lab 11 live plotter + command console.

    python3 plot.py                 # auto-detects the serial port
    python3 plot.py /dev/ttyUSB0    # or give it explicitly

Plots whatever comma-separated numbers the board sends (4 columns in mode 0,
7 in mode 1, 6 in mode 2). Lines starting with '#' are printed, not plotted.
Type commands in this terminal and press Enter, e.g.:
    e        arm / disarm          p 60   d 1.5   i 0     set gains
    z        set-point = current angle                    m 300  motor test (m 0 stops)
    v 1      raw IMU mode          v 2    PID terms       ?      show parameters

Needs: pip install pyserial matplotlib
"""
import collections
import sys
import threading

import matplotlib.pyplot as plt
import serial
import serial.tools.list_ports

BAUD = 115200
N = 400  # samples on screen (20 Hz -> 20 s)
NAMES = {
    4: ["acc angle (deg)", "gyro rate (deg/s)", "filtered angle (deg)", "PID out (counts)"],
    7: ["ax (g)", "ay (g)", "az (g)", "gx (deg/s)", "gy (deg/s)", "gz (deg/s)", "loop (us)"],
    6: ["angle (deg)", "setpoint (deg)", "P", "I", "D", "PID out"],
}
TOP = {4: [0, 2], 7: [0, 1, 2], 6: [0, 1]}  # which columns go on the upper axes


def find_port():
    if len(sys.argv) > 1:
        return sys.argv[1]
    ports = [p.device for p in serial.tools.list_ports.comports()
             if "USB" in p.device or "ACM" in p.device or "COM" in p.device]
    if not ports:
        sys.exit("No serial port found - pass it as an argument.")
    return ports[0]


def console(ser):
    """Send whatever the user types to the board."""
    for line in sys.stdin:
        ser.write((line.strip() + "\n").encode())


def main():
    port = find_port()
    ser = serial.Serial(port, BAUD, timeout=0.05)
    print(f"Opened {port} @ {BAUD}. Type commands + Enter (e, p 60, d 1.5, z, ?...)")
    threading.Thread(target=console, args=(ser,), daemon=True).start()

    plt.ion()
    fig, (ax1, ax2) = plt.subplots(2, 1, sharex=True, figsize=(10, 7))
    ncols, data, lines = None, [], []

    def setup(n):
        nonlocal data, lines
        names = NAMES.get(n, [f"ch{i}" for i in range(n)])
        top = TOP.get(n, list(range(n)))
        data = [collections.deque(maxlen=N) for _ in range(n)]
        for ax in (ax1, ax2):
            ax.cla()
            ax.grid(True)
        lines = [(ax1 if i in top else ax2).plot([], [], label=names[i])[0] for i in range(n)]
        ax1.legend(loc="upper left")
        ax2.legend(loc="upper left")
        ax1.set_title("Lab 11 - tilt estimation and PID")
        ax2.set_xlabel("sample (20 Hz)")

    buf = b""
    while plt.fignum_exists(fig.number):
        buf += ser.read(ser.in_waiting or 1)
        *rows, buf = buf.split(b"\n")
        for raw in rows:
            text = raw.decode(errors="ignore").strip()
            if not text:
                continue
            if text.startswith("#"):
                print(text)
                continue
            try:
                vals = [float(v) for v in text.split(",")]
            except ValueError:
                continue
            if len(vals) != ncols:
                ncols = len(vals)
                setup(ncols)
            for dq, v in zip(data, vals):
                dq.append(v)
        if lines:
            for ln, dq in zip(lines, data):
                ln.set_data(range(len(dq)), dq)
            for ax in (ax1, ax2):
                ax.relim()
                ax.autoscale_view()
        plt.pause(0.03)
    ser.close()


if __name__ == "__main__":
    main()
```

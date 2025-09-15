# UART Motor Control Command Guide

This guide documents the UART commands available for controlling two motors via a serial interface. Commands must begin with either `#` (for debug with command return) or `@` (for short format with no command return), and end with a newline (`\n`).

---

## General Format

### Debug commands:
```
#<COMMAND> <motor_id> [arguments...]\n
```

### Short commands:
```
@<CMD><motor_id> [value]\n
```

---

## Debug Command List (`#` prefix)

### `SAVE`
Save the current config to flash.

**YOU ONLY NEED TO USE THIS WHEN SAVING CONFIG, ALL COMMAND TAKE EFFECT IMEDIATELY WITHOUT THE NEED OF THIS COMMAND.**

**FREQUENT SAVING WILL WEAR DOWN YOUR FLASH.**

```
#SAVE 1
```

### `PWM`
Control motor in open-loop (direct PWM control).
```
#PWM <motor_id> [duty_cycle]
```

- **Get current PWM**:
  ```
  #PWM <motor_id>
  ```
- **Set PWM**:
  ```
  #PWM <motor_id> <duty_cycle>
  ```
  - `duty_cycle`: `-100` to `100`

---

### `POS`
Control or read motor position.
```
#POS <motor_id> [target_position]
```

- **Get current position**:
  ```
  #POS <motor_id>
  ```
- **Set target position**:
  ```
  #POS <motor_id> <target_position>
  ```

---

### `VEL`
Control or read motor speed in RPM.
```
#VEL <motor_id> [target_rpm]
```

- **Get current velocity**:
  ```
  #VEL <motor_id>
  ```
- **Set target RPM**:
  ```
  #VEL <motor_id> <rpm>
  ```

---

### `PPR`
Configure or read encoder PPR (Pulses Per Revolution).
```
#PPR <motor_id> [ppr]
```

- **Get current PPR**:
  ```
  #PPR <motor_id>
  ```
- **Set encoder PPR**:
  ```
  #PPR <motor_id> <ppr>
  ```

---

### `PIDP`
Configure or read **Position** PID gains.
```
#PIDP <motor_id> [Kp Ki Kd]
```

- **Get current gains**:
  ```
  #PIDP <motor_id>
  ```
- **Set gains**:
  ```
  #PIDP <motor_id> <Kp> <Ki> <Kd>
  ```

---

### `PIDV`
Configure or read **Velocity** PID gains.
```
#PIDV <motor_id> [Kp Ki Kd]
```

- **Get current gains**:
  ```
  #PIDV <motor_id>
  ```
- **Set gains**:
  ```
  #PIDV <motor_id> <Kp> <Ki> <Kd>
  ```

---

### `ZERO`
Reset encoder position to 0 or a specific value.
```
#ZERO <motor_id> [new_position]
```

- **Reset to zero**:
  ```
  #ZERO <motor_id>
  ```
- **Reset to a specific value**:
  ```
  #ZERO <motor_id> <value>
  ```

---

## Short Command List (`@` prefix)

Shorter format for compact control, using the pattern:
```
@<CommandLetter><motor_id> [value]
```

### `@P<motor_id> [target_position]`
- **Get position**:
  ```
  @P1
  ```
- **Set position**:
  ```
  @P1 360
  ```

---

### `@V<motor_id> [target_rpm]`
- **Get velocity**:
  ```
  @V2
  ```
- **Set velocity**:
  ```
  @V2 100.0
  ```

---

### `@S<motor_id> [pwm_value]`
- **Get PWM**:
  ```
  @S1
  ```
- **Set PWM**:
  ```
  @S1 50
  ```

---

## UART Behavior

- **Start Byte**:
  - `#` = debug command
  - `@` = short command
- **End Byte**: `\n`
- **Max command length**: 255 characters
- **Status pin toggled**: `GPIOB, PIN_5`
- **Receive**: DMA with `HAL_UART_Receive_DMA`

---

## Example Commands

| Action                      | Command          |
|----------------------------|------------------|
| Set motor 1 speed to 50    | `#PWM 1 50\n`     |
| Read motor 2 position      | `#POS 2\n`        |
| Set motor 1 velocity to 80 | `@V1 80.0\n`      |
| Get motor 2 PID velocity gains | `#PIDV 2\n`    |
| Reset motor 2 position     | `#ZERO 2\n`       |

---

## Error Responses

- `"COMMAND PARSING FAILED"`: Indicates invalid or malformed commands.
- `"Motor id out of range"`: Motor ID not 1 or 2.
- `"E1"`: Invalid argument count in machine command.
- `"E2"`: Unknown machine command.
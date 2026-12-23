# TMS570 ADC2CAN Front ECU

Parte del proyecto [Formula SAE Electric ECU](https://fsae-electronic.github.io/fsae-ecu/) del ITBA. En el sitio estan las placas, los videos y los resultados de los ensayos.

Firmware para la ECU ADC2CAN delantera basada en TI TMS570LS1224. El proyecto toma senales analogicas, aplica conversiones y calibraciones, y publica los datos por CAN para el resto de la red del auto.

El punto de entrada activo es [source/sys_main.c](source/sys_main.c).

## CAN

Todos los frames de datos usan 8 bytes (salvo calibracion). El orden de bytes en las tablas es el orden en el bus: b0 es el primer byte y b7 el ultimo.

### Message boxes

| Box | Tipo | CAN ID | Estructura |
| --- | --- | ---: | --- |
| 1 | RX | `0x600` | `calibration_cmd_t` |
| 2 | TX | `0x501` | `tps_data_t` |
| 3 | TX | `0x502` | `front_data_t` |
| 4 | TX | `0x401` | `implausibility_t` (cada 50 ms mientras dura la falla) |

### Frame recibido

| CAN ID | Estructura | Bytes |
| --- | --- | --- |
| `0x600` | `calibration_cmd_t` | `b0 = cmd_id`, `b1-b7 = libre` |

### Frames transmitidos

| CAN ID | Estructura | Bytes |
| --- | --- | --- |
| `0x501` | `tps_data_t` | `b0-b1 = tps1`, `b2-b3 = tps2`, `b4-b7 = libre` |
| `0x502` | `front_data_t` | `b0-b1 = front_left_speed`, `b2-b3 = front_right_speed`, `b4-b5 = direction_angle`, `b6-b7 = front_brake_pressure` |
| `0x401` | `implausibility_t` | `b0 = TPS implausibility`, `b1 = brake implausibility`, `b2-b7 = 0x00` |

### Frame de calibracion (ID `0x600`)

Condicion de seguridad recomendada:
enviar comandos de calibracion solo con el auto en estado seguro (sin torque habilitado).

`DLC = 1`

| `cmd_id` | Accion en esta placa |
| ---: | --- |
| `0` | Sin accion |
| `1` | Calibracion TPS 0 % (`tps1_max`, `tps2_min`) y freno delantero a 0 PSI |
| `2` | Calibracion TPS 100 % (`tps1_min`, `tps2_max`) |
| `3` | Ignorado (izquierda volante, no implementado) |
| `4` | Calibracion centro volante |
| `5` | Ignorado (derecha volante, no implementado) |
| `6` | Ignorado (sensores de corriente, lo hace la trasera) |
| `7` - `0xE` | Ignorados: son comandos de la main ECU (drive, traccion, modo, telemetria) |

Solo los comandos `1`, `2` y `4` escriben la calibracion en la FEE. Cualquier otro `cmd_id` se descarta sin tocar la flash: la escritura es bloqueante y corre dentro de la interrupcion RTI, asi que hacerla en cada drive on/off podia demorar el envio de `0x501`/`0x502` mas alla del timeout de 100 ms de la main ECU.

## ADC2CAN Delantera

### `0x501`: TPS Data

`DLC = 8`

| Bytes | Tipo | Significado |
| --- | --- | --- |
| `B0 (LSB), B1 (MSB)` | `uint16_t` | TPS1 |
| `B2 (LSB), B3 (MSB)` | `uint16_t` | TPS2 |
| `B4 - B7` | - | Free |

### `0x502`: Front Data

`DLC = 8`

| Bytes | Tipo | Significado |
| --- | --- | --- |
| `B0 (LSB), B1 (MSB)` | `uint16_t` | Front Left Speed |
| `B2 (LSB), B3 (MSB)` | `uint16_t` | Front Right Speed |
| `B4 (LSB), B5 (MSB)` | `uint16_t` | Direction Angle |
| `B6 (LSB), B7 (MSB)` | `uint16_t` | Front Brake Pressure |

### `0x401`: Implausibility

`DLC = 8`. Se manda cuando se confirma una falla y despues cada 50 ms (`IMPLAUSIBILITY_REPEAT_MS`) mientras dure. Sin falla no se manda.

| Bytes | Tipo | Significado |
| --- | --- | --- |
| `B0` | `uint8_t` | `1` = TPS implausibility (`error_TPS_IMPLAUSIBILITY`), `0` = no |
| `B1` | `uint8_t` | `1` = brake implausibility (`ERROR_BREAK_IMPLAUSIBILITY`), `0` = no |
| `B2 - B7` | - | `0x00` |

Las implausibilidades las detectan las placas adc2can (la main ECU ademas repite el chequeo de 10 % entre APPS con el `0x501`). Cuando la main ECU recibe un `0x401` con `B0 != 0` o `B1 != 0` fuerza drive off (igual que el cmd 8 del `0x600`) y rechaza un drive-on nuevo (cmd 7) mientras sigan llegando `0x401` (ultimos 200 ms). Recien cuando la falla desaparece el auto vuelve a andar, con un drive-on nuevo.

## Deteccion de implausibilidades

Se evalua en cada ciclo de `convert_data()` (`DATA_PROCESS_HZ = 150 Hz`, ~6.7 ms). Cada falla tiene un contador de ciclos consecutivos: si la condicion desaparece antes de 100 ms el contador se resetea.

| Falla | Byte | Condicion (tiene que persistir > 100 ms) | Reglamento |
| --- | --- | --- | --- |
| TPS | `B0` | `abs(tps1_value - tps2_value) > 10 %` | T.4.2 (APPS) |
| TPS | `B0` | `tps1_raw_value` o `tps2_raw_value` < 0.4 V o > 4.6 V (circuito abierto / corto) | T.4.2 (APPS) |
| Freno delantero | `B1` | `front_brake_raw_value` < 0.4 V o > 4.6 V (circuito abierto / corto) | T.4.3.3/4 (BSE) |

- Los chequeos de rango se hacen sobre el valor **RAW** del ADC (filtrado), antes del clamp de `convert_data()`. El TPS en % esta clampeado a 0-100 y la presion de freno se clampea a 0 PSI por debajo de la calibracion, asi que un circuito abierto no se puede detectar desde los valores convertidos.
- El `0x401` sale apenas se confirma la falla y se repite cada `IMPLAUSIBILITY_REPEAT_CYCLES` (8 ciclos, ~53 ms) mientras dure, asi la main ECU sabe que sigue activa y un frame perdido lo cubre el siguiente. Cuando la condicion desaparece deja de mandarse.
- Si el mailbox 4 todavia tiene una transmision pendiente, se reintenta en el ciclo siguiente.
- `B0`/`B1` reflejan las fallas confirmadas al momento de mandar el frame.
- Rango RAW de falla fijo para TPS1, TPS2 y freno: 0.4 V (`SENSOR_RAW_MIN = 328`) a 4.6 V (`SENSOR_RAW_MAX = 3767`), ADC 12 bits sobre 5 V. No depende de la calibracion; las calibraciones (cmd `1` y `2`) solo se usan para convertir a % y PSI.

Umbrales (`#define` en [source/sensors.h](source/sensors.h)):

| Define | Valor | Significado |
| --- | ---: | --- |
| `IMPLAUSIBILITY_TIME_MS` | `100` | Persistencia minima de la falla |
| `IMPLAUSIBILITY_CYCLES` | `15` | Persistencia en ciclos de `convert_data()` (calculado) |
| `TPS_IMPLAUSIBILITY_DIFF` | `10` | Desvio maximo TPS1 vs TPS2 [%] |
| `SENSOR_RAW_MIN` | `328` | Minimo RAW de TPS y freno (0.4 V) |
| `SENSOR_RAW_MAX` | `3767` | Maximo RAW de TPS y freno (4.6 V) |

## Flujo de ejecucion

- Inicializacion en [source/sys_main.c](source/sys_main.c): `sciInit`, `canInit`, `init_sensors`.
- Procesamiento periodico por RTI compare2: `convert_data` (incluye deteccion de implausibilidades y envio del `0x401`) y `process_calibration_command`.
- Envio periodico por RTI compare3: `send_data_to_serial` y `send_data_to_can`.
- Recepcion CAN en [source/sys_main.c](source/sys_main.c): `canMessageNotification` para mailbox 1 (`0x600`).

## Variables y conversiones

- Sensores y calibraciones en [source/sensors.h](source/sensors.h): `sensors_data_t`, `calibration_cmd_id_t`.
- Logica de conversion y empaquetado CAN en [source/sensors.c](source/sensors.c).
- Conversores activos:
	- TPS1/TPS2 en porcentaje (`0..100`).
	- Presion de freno delantera en PSI (segun ecuacion del sensor).
	- Angulo de direccion en escala interna (`direction_value`).
	- Velocidad de rueda izquierda/derecha en RPM.

## Watchdog

- Watchdog digital del RTI (DWD) en [source/sys_main.c](source/sys_main.c), con reset del micro al vencer.
- Vence en ~100 ms (`WATCHDOG_DWD_PRELOAD` 243, con RTICLK = VCLK = 20 MHz).
- El lazo principal lo refresca solo si desde el ultimo refresco corrieron las dos interrupciones de trabajo (compare 2: procesamiento, compare 3: envio). Si una interrupcion se cuelga o el RTI deja de interrumpir, la placa se resetea.
- Los bucles de espera de la FEE en [source/sensors.c](source/sensors.c) tambien lo refrescan, porque un borrado o una escritura de flash pueden durar mas que el watchdog.
- Una vez habilitado no se puede apagar hasta el proximo reset. Para depurar con breakpoints, si el halt resetea la placa, compilar con `WATCHDOG_ENABLE 0`.

## Resumen corto

- `0x600` (RX, DLC 1): comando de calibracion.
- `0x501` (TX, DLC 8): TPS1 y TPS2.
- `0x502` (TX, DLC 8): velocidades delanteras, direccion y presion de freno delantera.
- `0x401` (TX, DLC 8, cada 50 ms mientras dura la falla): implausibilidad de TPS (`B0`) y freno delantero (`B1`).
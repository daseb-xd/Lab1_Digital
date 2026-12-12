# Laboratorio 1 — Electrónica Digital I

Laboratorio #1 de la asignatura **Electrónica Digital I** (2026-2).
Simulación en LTspice y comprobación en protobard de compuertas lógicas.


Integrantes:
-Daniel Jiménez
-Taizoo Ávila
-Sebastian Poveda
## Video

[![Ver video del laboratorio](https://img.youtube.com/vi/wJ73tGrLLRk/hqdefault.jpg)](https://www.youtube.com/watch?v=wJ73tGrLLRk)

## Contenido

- [TTL — SN74LS04](#ttl--sn74ls04)
  - [Función de transferencia (Vout vs Vin)](#función-de-transferencia-vout-vs-vin)
  - [NOT TTL a 10 kHz](#not-ttl-a-10-khz)
  - [Consumo de potencia](#consumo-de-potencia)
- [CMOS — CD4069UB](#cmos--cd4069ub)
  - [CMOS a 1 kHz](#cmos-a-1-khz)
  - [CMOS a 10 kHz](#cmos-a-10-khz)
  - [CMOS a 100 kHz](#cmos-a-100-khz)
  - [CMOS a 1 MHz](#cmos-a-1-mhz)

## Montaje general

- **Alimentación:** fuente V1 de 5 V conectada a VCC.
- **Entrada:** fuente V3 en el nodo `in`, pulso de 0 a 5 V con flancos de 1 ns y ciclo útil del 50 %.
- **Salida:** nodo `out` del inversor (U1).

| Simulación | Circuito integrado | Fuente de entrada (V3) | Análisis |
|---|---|---|---|
| Función de transferencia | SN74LS04 | `PULSE(0 5 0 1n 1n 0.5m 1m)` | V(out) graficado contra V(in) |
| NOT TTL 10 kHz | SN74LS04 | `PULSE(0 5 0 1n 1n 0.05m 0.1m)` | `.tran 0.001` |
| Consumo de potencia | SN74LS04 | Período de 1 µs (1 MHz) | Disipación de U1 |
| CMOS 1 kHz | CD4069UB | `PULSE(0 5 0 1n 1n 0.5m 1m)` | `.tran 0.01` |
| CMOS 10 kHz | CD4069UB | `PULSE(0 5 0 1n 1n 0.05m 0.1m)` | `.tran 0.001` |
| CMOS 100 kHz | CD4069UB | `PULSE(0 5 0 1n 1n 0.005m 0.01m)` | `.tran 0.0001` |
| CMOS 1 MHz | CD4069UB | `PULSE(0 5 0 1n 1n 0.0005m 0.001m)` | `.tran 0.00001` |

---

## TTL — SN74LS04

### Función de transferencia (Vout vs Vin)

Curva de la tensión de salida en función de la tensión de entrada, con V(in) en el eje horizontal de 0 a 5 V.

- **Fuente:** `PULSE(0 5 0 1n 1n 0.5m 1m)`

![Función de transferencia Vout vs Vin del SN74LS04](img/ftran-vout-vin.png)

### NOT TTL a 10 kHz

Respuesta en el tiempo del inversor TTL a una señal cuadrada de 10 kHz.

- **Fuente:** `PULSE(0 5 0 1n 1n 0.05m 0.1m)` → período de 0.1 ms
- **Simulación:** `.tran 0.001` → 1 ms (10 ciclos)
- **Resultado:** la salida es el complemento lógico de la entrada durante toda la simulación.

![NOT TTL a 10 kHz](img/ttl-10khz.png)

### Consumo de potencia

Potencia disipada por el SN74LS04, leída directamente en LTspice sobre U1.

- **Fuente:** pulso con período de 1 µs (1 MHz)
- **Disipación de U1:** **124.16 µW**

![Consumo de potencia del SN74LS04](img/ttl-potencia.png)

---

## CMOS — CD4069UB

### CMOS a 1 kHz

- **Fuente:** `PULSE(0 5 0 1n 1n 0.5m 1m)` → período de 1 ms
- **Simulación:** `.tran 0.01` → 10 ms (10 ciclos)

![CMOS a 1 kHz](img/cmos-1khz.png)

### CMOS a 10 kHz

- **Fuente:** `PULSE(0 5 0 1n 1n 0.05m 0.1m)` → período de 0.1 ms
- **Simulación:** `.tran 0.001` → 1 ms (10 ciclos)

![CMOS a 10 kHz](img/cmos-10khz.png)

### CMOS a 100 kHz

- **Fuente:** `PULSE(0 5 0 1n 1n 0.005m 0.01m)` → período de 10 µs
- **Simulación:** `.tran 0.0001` → 100 µs (10 ciclos)

![CMOS a 100 kHz](img/cmos-100khz.png)

### CMOS a 1 MHz

![CMOS a 1 MHz](img/cmos-1mhz.png)

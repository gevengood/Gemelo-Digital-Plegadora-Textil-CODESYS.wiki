# Sistema Automático y Gemelo Digital para Tendido y Plegado de Tela — Insuclínicos

**Universidad de La Sabana — Facultad de Ingeniería**  
**Asignatura:** Automatización y Control de Procesos (2026-2)  
**Equipo de Proyecto:** Santiago Martínez Rodríguez, Jorge Steven Doncel Bejarano, David Santiago Buendía Londoño, Esteban David Hernández Parra  
**Empresa Beneficiaria:** Insuclínicos S.A.S. (NIT `900.039.711-2`, Bogotá D.C.)  

---

## 📑 Índice de la Wiki

1. **[Contexto del Problema, Línea Base y Requerimientos (ISO/IEC/IEEE 29148)](1.-Contexto-y-Requerimientos-Insuclinicos)**
2. **[Implementación en CODESYS V3.5: Declaración `PLC_PRG` y 29 Rungs Ladder](2.-Implementacion-CODESYS-y-Rungs-Ladder)**
3. **[HMI Vista Frontal y Gemelo Digital en Tiempo Real](3.-HMI-Vista-Frontal-y-Gemelo-Digital)**
4. **[Firmware Arduino UNO: Adquisición de Teclado Matricial 4x4 y LCD 16x2](4.-Firmware-Arduino-UNO-Teclado-y-LCD)**
5. **[Antecedentes, Referencias IEEE y Declaración de Uso de IA](5.-Antecedentes-y-Referencias-IEEE)**

---

## 1. Resumen Ejecutivo

En **Insuclínicos**, el tendido de tela previo al corte de prendas médicas desechables (*SS 27 g/m²* y *SMS 30 g/m²*) se realiza manualmente con tiempos entre **13,8 s y 57,6 s por pliegue**, generando variaciones de tensión, arrugas y merma de material. Para resolverlo se diseñó e implementó un **Producto Mínimo Viable (MVP)** junto con su **Gemelo Digital (IEC 61131-3 / ISO 23247)** compuesto por:

* **Planta física a escala:** Estructura de 4 rodillos (`R1–R4`), regla móvil sobre corredera lineal accionada por motor paso a paso **NEMA 17**, doble actuador de sujeción (`TT1 / TT2` con puente H `HW-094`), celda de carga **HX711** en el rodillo tensor `R2`, y **encoder incremental LPD3806** para medición de longitud y velocidad de línea.
* **Adquisición de consignas local:** Subsistema **Arduino UNO** con teclado matricial `4x4` y pantalla LCD `16x2` que envía las consignas al **ESP32** por UART (`9600 bps`, RX `GPIO 16`).
* **Controlador lógico y Gemelo Digital:** Programa estructurado en **CODESYS Control Win V3 x64** (`PLC_PRG`) con **29 redes Ladder (`0a`–`14d`)** y visualización nativa **HMI Vista Frontal** sin imágenes externas, sincronizable con el **ESP32** vía **Modbus TCP**.

| Vista General del Prototipo Físico | Vista Superior de Instrumentación |
| :---: | :---: |
| ![Prototipo físico en perspectiva](images/prototipo_real.jpg) | ![Vista superior de rodillos, regla, encoder y electrónica](images/prototipo_superior.jpg) |

---

## 2. Arquitectura Hardware–Software del Sistema

```mermaid
flowchart LR
    A["Operario<br/>Teclado 4x4 + LCD 16x2"] -->|"UART 9600 bps"| B["Arduino UNO"]
    B -->|"TX -> RX GPIO 16"| C["ESP32<br/>Pasarela Modbus TCP"]
    S["Sensores<br/>HX711 (32/33)<br/>Encoder LPD3806 (34/35)<br/>Start (36) / Paro NC (39)"] --> C
    C <-->|"Modbus TCP (Puerto 502)"| D["CODESYS V3.5<br/>PLC_PRG (Ladder LD)"]
    C -->|"PWM/Step/Dir & HW-094"| M["Actuadores<br/>NEMA 17 (25,26,27)<br/>TT1 (14/13) y TT2 (17/18)"]
    D <-->|"Variables HMI"| H["HMI Vista Frontal<br/>CODESYS Visualization"]
```

### Mapeo Rápido de Hardware (ESP32 ↔ `PLC_PRG`)

| Componente / Señal | Pines Físicos ESP32 | Variable en `PLC_PRG` | Función |
| :--- | :--- | :--- | :--- |
| Motor paso a paso `NEMA 17` | `GPIO 25` (`STEP`), `26` (`DIR`), `27` (`ENABLE`) | `rVelComandada`, `xNEMA_Dir_GPIO26`, `xNEMA_Enable_GPIO27` | Avance y retorno de la regla móvil |
| Celda de carga `HX711` | `GPIO 32` (`DT`), `GPIO 33` (`SCK`) | `rTensionFiltrada`, `xCeldaCargaOK` | Medición de tensión en Rodillo 2 |
| Encoder `LPD3806` | `GPIO 34` (`A`), `GPIO 35` (`B`) | `rVelocidadLinea`, `rPosicionRegla`, `xEncoderOK` | Velocidad de línea y desplazamiento |
| Pulsador `START` / Paro `NC` | `GPIO 36` (`NO`), `GPIO 39` (`NC`) | `xStart_GPIO36`, `xParoNC_GPIO39` | Arranque y parada física de emergencia |
| Motores sujeción `TT1` / `TT2` (`HW-094`) | `GPIO 14/13` (`TT1`), `17/18` (`TT2`) | `xTT1_IN1_GPIO14`, `xTT1_IN2_GPIO13`, `xTT2_IN3_GPIO17`, `xTT2_IN4_GPIO18` | Pinzado y liberación de la tela |
| Interfaz Arduino UNO (`Teclado + LCD`) | `GPIO 16` (`RX`) | `iTeclado_GPIO16` | Recepción serial de consignas |

---

## 3. Vista Previa del HMI y Lógica de Control

* En **[Implementación CODESYS y Rungs Ladder](2.-Implementacion-CODESYS-y-Rungs-Ladder)** se encuentran la declaración completa `PLC_PRG` y las **29 redes Ladder (`0a`–`14d`)** documentadas paso a paso en Markdown.
* En **[HMI Vista Frontal y Gemelo Digital](3.-HMI-Vista-Frontal-y-Gemelo-Digital)** se detallan los enlaces de botones, animaciones y lecturas en tiempo real dentro de `Visualization`.
* En **[Firmware Arduino UNO](4.-Firmware-Arduino-UNO-Teclado-y-LCD)** se encuentra el código completo del nodo de teclado `4x4` y pantalla `LCD 16x2`.

![Guía y arquitectura del HMI Vista Frontal en CODESYS](images/hmi_arquitectura_codesys.png)

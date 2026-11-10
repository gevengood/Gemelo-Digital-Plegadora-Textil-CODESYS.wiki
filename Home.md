# Prototipo de Tendido y Plegado Automático de Tela — Insuclínicos

**Universidad de La Sabana — Facultad de Ingeniería**  
**Asignatura:** Automatización y Control de Procesos (2026-2) — Chía, Colombia  
**Autores:** Santiago Martínez Rodríguez, Jorge Steven Doncel Bejarano, David Santiago Buendía Londoño y Esteban David Hernández Parra  
**Empresa de estudio:** Insuclínicos S.A.S. (`NIT 900.039.711-2`)  
**Presentación Pitch (Google Slides):** 👉 **[Abrir Presentación del Proyecto](https://docs.google.com/presentation/d/11WZ_Zf2Y2pb5ZqilpSzZr3aeZtRkJzwEJxSZrB2HEPU/edit?usp=sharing)**

> **⚠️ Declaración de Alcance Real y Estado de Validación**  
> Este proyecto documenta el levantamiento en planta, el diseño de ingeniería, la arquitectura modular de control, el montaje físico preliminar de componentes (**CAPEX reportado: `304.000 COP`**) y el software desarrollado (`Arduino UNO`, declaración `PLC_PRG`, 29 redes Ladder y diseño de lienzo HMI en `CODESYS V3.5`).  
> **Aunque se intentó ejecutar la implementación completa, la implementación física integrada no funcionó durante las pruebas y, por esa razón, no se obtuvieron ensayos experimentales suficientes ni se completó el modelo/gemelo digital en operación en tiempo real.** No se reportan eficiencias, reducción de tiempos ni identificación experimental de planta como resultados logrados.

---

## 📑 Índice de la Wiki

* **[📊 Presentación del Proyecto (Google Slides)](https://docs.google.com/presentation/d/11WZ_Zf2Y2pb5ZqilpSzZr3aeZtRkJzwEJxSZrB2HEPU/edit?usp=sharing)**
1. **[Contexto, Requerimientos y CAPEX Documentado (`304.000 COP`)](1.-Contexto-y-Requerimientos-Insuclinicos)**
2. **[Implementación en CODESYS V3.5: Modelo Dinámico, `PLC_PRG` y 29 Rungs Ladder](2.-Implementacion-CODESYS-y-Rungs-Ladder)**
3. **[HMI Vista Frontal y Estado Incompleto del Gemelo Digital](3.-HMI-Vista-Frontal-y-Gemelo-Digital)**
4. **[Firmware Arduino UNO: Teclado Matricial 4×4 y LCD 16×2](4.-Firmware-Arduino-UNO-Teclado-y-LCD)**
5. **[Antecedentes, Referencias IEEE y Declaración de IA](5.-Antecedentes-y-Referencias-IEEE)**

---

## 1. Resumen Técnico y Alcance Logrado

En **Insuclínicos**, el tendido manual previo al corte presenta tiempos entre **13,8 s y 57,6 s por pliegue** y anchos de rollo de **2,10 a 2,17 m** (*cifras observadas en planta, no mediciones del prototipo*). Para abordar el problema se propuso un MVP a escala basado en cuatro rodillos (`10 cm` altura en R2, `4 cm` en R3 y `10 cm` en R4), regla móvil desplazada por motor paso a paso **NEMA 17**, mecanismo auxiliar de sujeción (`TT1 / TT2`), celda de carga **HX711** y **encoder incremental LPD3806**.

| Lo que sí quedó construido / diseñado | Lo que no funcionó / quedó incompleto |
| :--- | :--- |
| Montaje físico preliminar de estructura, riel, rodillos, motor, celda y encoder (**304.000 COP**). | **La integración física del prototipo no funcionó** en operación continua ni permitió pruebas completas. |
| Firmware modular en **Arduino UNO** (teclado `4×4` + LCD `16×2`) y declaración IEC 61131-3 **`PLC_PRG`** + **29 Rungs Ladder**. | **El gemelo digital (RF-07) no se completó** en sincronización bidireccional en vivo por depender del hardware funcional. |
| Lienzo gráfico **HMI Vista Frontal** en `CODESYS Visualization` y modelo preliminar ilustrativo. | Sin identificación experimental de planta, sin calibración verificada ni sintonización real del lazo PID. |

| Montaje Físico Preliminar (Vista General) | Montaje Físico Preliminar (Vista Superior) |
| :---: | :---: |
| ![Prototipo físico en perspectiva](images/prototipo_real.jpg) | ![Vista superior de rodillos, regla, encoder y electrónica](images/prototipo_superior.jpg) |

---

## 2. Arquitectura Funcional y Secuencia de Estados (UML)

```mermaid
flowchart LR
    OP["Operario<br/>Longitud, pliegues<br/>(Teclado 4x4 + LCD)"] -->|"Consignas UART 9600"| SEQ["Secuencia y trayectoria<br/>(CODESYS PLC_PRG)<br/>vc(t) = min{vperfil, vlim}"]
    SEQ -->|"Comandos STEP/DIR/EN"| DRV["Driver y motor paso a paso<br/>(NEMA 17)"]
    DRV --> MEC["Regla, tela, rodillos<br/>y sujeción (TT1/TT2)"]
    MEC --> SEN["Celda de carga (HX711)<br/>y Encoder (LPD3806)"]
    SEN -->|"Realimentación propuesta"| SUP["Supervisor PI/PID<br/>propuesto"]
    SUP -->|"vlim(t)"| SEQ
```

**Secuencia de estados prevista (UML):** `Preparar (Estado 0)` → `Verificar (Estado 10)` → `Avanzar (Estado 20)` → `Detener` → `Cambiar sujeción (Estado 30 Liberar / 50 Sujetar)` → `Retornar (Estado 40)` → `Contar (Estado 60)` *(si restan pliegues vuelve a Avanzar; si completa)* → `Finalizar (Estado 70)`.

---

## 3. Modelo Dinámico Preliminar y Estrategia de Control

Para pequeñas deformaciones del tramo de tela entre rodillos y regla móvil se propuso el modelo linealizado preliminar:

$$\frac{dT}{dt} = \frac{EA}{L}\,(v_r - v_f)$$

Bajo la hipótesis ilustrativa de tela retenida ($EA = 600\text{ N}$, $L = 0{,}50\text{ m}$, ganancia unitaria de motor y $\tau = 0{,}20\text{ s}$ — *supuestos teóricos de modelado, no mediciones reales del prototipo*), se obtiene la función de transferencia ilustrativa:

$$G_{\text{ej}}(s) = \frac{1200}{s\,(0{,}20s + 1)}$$

Con asignación ilustrativa de polos en $s = -2$ ($K_p = 0{,}002$, $K_i \approx 0{,}001333$, $K_d \approx 0{,}0001667$, **no sintonizadas ni validadas en máquina**). Como estrategia de supervisión para proteger la tela sin alterar la distancia programada del pliegue, se planteó limitar la velocidad comandada (`Rung 4b — MIN`):

$$v_c(t) = \min\{v_{\text{perfil}}(t),\; v_{\lim}(t)\}$$

---

## 4. Diseño del Lienzo HMI Vista Frontal (Estado Preliminar)

El lienzo visual se estructuró en `CODESYS Visualization` con figuras geométricas nativas. Debido a que el prototipo físico no operó de forma integrada, esta interfaz quedó únicamente a nivel de **diseño preliminar de visualización**, sin enlace operativo completado contra la planta real:

![HMI Vista Frontal implementado en CODESYS Visualization](images/hmi_codesys_actual.png)

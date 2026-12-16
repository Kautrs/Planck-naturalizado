# 🟪 RUMPGESTKERLAGT // MOTOR PLANCK NATURALIZADO ($e^0$) · SOLVER SERIE G

> **PROTOCOLO DE CANON ABIERTO (CC0 — DOMINIO PÚBLICO):**  
> *Base histórica fija de Rumptkgest (1890–1929); libre expansión a partir de 1930. Entorno de cálculo simbólico-numérico, solver implícito y documentación liberados bajo Dominio Público (CC0 1.0).*

## 🧭 Propósito Ideológico y Técnico (Metrología Fundamental sin Constantes Arbitrarias)
**«Las unidades de medida no deben depender de un meridiano terrestre ni de un cilindro de platino, sino de las constantes fundamentales del universo escaladas a medida humana.»**  
Dentro de la reforma metrológica de las **Series G** de Rumptkgest, el **Motor Planck Naturalizado ($e^0$)** resuelve el principal obstáculo de las unidades naturales de Planck: sus exponentes extremos ($10^{-35}\text{ m}$ o $10^{-44}\text{ s}$). Al reescalar las unidades fundamentales a escala humana ($e^0$), este entorno permite resolver sistemas de ecuaciones implícitas (estilo *EES*), cálculo simbólico-numérico (estilo *MATLAB*), tablas paramétricas y análisis dimensional 7D operando directamente sobre la física pura.

* **Motor Interactivo en Vivo:** [https://kautrs.github.io/Planck-naturalizado/](https://kautrs.github.io/Planck-naturalizado/)
* **Folio de Referencia:** `DOC-MET-02.0` · Estándar de Ingeniería de Cero Error.

---


## 1. Tesis Metrológica

La física moderna reconoce que las unidades de Planck ($m_P, \ell_P, t_P$) son las únicas unidades verdaderamente naturales del universo, pero resultan imprácticas para la ingeniería cotidiana debido a sus órdenes de magnitud extremos ($\approx 10^{-35}\text{ m}$ o $\approx 10^{-44}\text{ s}$). Por otro lado, el Sistema Internacional (SI) depende de convenciones históricas arbitrarias.

El **Motor Planck Naturalizado ($e^0$)** resuelve esta brecha mediante un **desplazamiento de potencias exactas** ($10^8, 10^{35}, 10^{44}$, etc.), creando un sistema coherente donde:
* Las constantes fundamentales conservan su pureza natural ($\hbar = 1\ [\mu \cdot d^2 / t]$, $c_{\text{luz}} = 10^9\ [d/t]$).
* Los objetos y procesos cotidianos se miden con números cómodos de escala humana ($\approx 10^0$).
* Cada cálculo se audita simultáneamente en **3 escalas**: **Nativo ($e^0$)**, **Planck Puro ($e^{\pm 3x}$)** y **Sombra SI** (referenciada a constantes CODATA).

---

## 2. Tabla de Magnitudes Base Naturalizadas ($e^0$)

| Símbolo | Magnitud Física | Factor de Escala Planck | Equivalencia Aproximada SI |
| :---: | :--- | :---: | :--- |
| **`μ`** | Masa | $m_P \times 10^{8}$ | $\approx 2.176\text{ kg}$ |
| **`d`** | Distancia | $\ell_P \times 10^{35}$ | $\approx 1.616\text{ m}$ |
| **`t`** | Tiempo | $t_P \times 10^{44}$ | $\approx 0.539\text{ s}$ |
| **`j`** | Corriente Eléctrica | $I_P \times 10^{-25}$ | $\approx 3.479\text{ A}$ |
| **`θ`** | Temperatura | $T_P \times 10^{-32}$ | $\approx 1.417\text{ K}$ |
| **`n`** | Cantidad de Sustancia | $N_A \times 10^{-23}$ | $\approx 6.022\text{ mol}$ |
| **`i`** | Intensidad Luminosa | $P_P \times 10^{-52} \cdot K_{\text{cd}}$ | $\approx 2.478\text{ cd}$ |

*Además de las 7 bases, el motor incluye **14 magnitudes derivadas directas** (`d²`, `d³`, `v`, `a`, `c`, `φ`, `e`, `p`, `ss`, `δ`, `q`, `u`, `z`, `b`) con soporte completo para prefijos métricos desde yocto (`y`) hasta yotta (`Y`).*

---

## 3. Arquitectura del Solver (`index.html`)

Implementado en un único archivo autocontenido sin dependencias externas:
1. **Motor Dimensional de 7 Ejes ($[M, L, T, I, \Theta, N, J]$):** Verifica la homogeneidad física en cada suma, resta y potencia, impidiendo errores dimensionales y deduciendo automáticamente las dimensiones de variables incógnitas.
2. **Resolución de Sistemas Implícitos y Acoplados:** Despeja variables en cualquier lado de la ecuación y resuelve bloques no lineales acoplados mediante el método multivariable de **Newton-Raphson**.
3. **Cálculo Simbólico-Numérico:**
   * `deriv(expr, var, punto)`: Derivación numérica centrada con propagación dimensional.
   * `integ(expr, var, a, b)`: Integración definida por regla compuesta de Simpson.
   * `param(var, inicio, fin, pasos)`: Barrido paramétrico multi-ejecución con tabla comparativa.
4. **Modo Dual Intercambiable:** Permite alternar en tiempo real entre el teclado **Planck $e^0$** y el **Sistema Normal SI**.

---

## 4. Dominio Público y Ética Abierta (CC0 1.0)

Parte de las **Series G**. Tanto la especificación metrológica de la escala naturalizada $e^0$ como el código fuente de este solver se liberan íntegramente al **Dominio Público bajo la licencia CC0 1.0 Universal**.

Cualquier estudiante, ingeniero, investigador o sistema puede usar, auditar, modificar o integrar este motor sin restricciones ni atribución obligatoria. *Las constantes del universo pertenecen a todos.*

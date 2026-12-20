# Tarea 3 · Aprendizaje por Refuerzo: agente roto, MountainCar y entorno propio

Ingeniería de Software · 7mo semestre · Docente: Isaac Torres · Autor: Alejandro Villena

**Video demostrativo:** [ver video de la Tarea 3](https://liveespochedu-my.sharepoint.com/:v:/g/personal/neyser_villena_espoch_edu_ec/IQARua00a1fTRJINcCPFTyHRAUEc4FtXcUCi37WiNg-ipBA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=lRTfMR) · **Informe:** [`informe/Informe_Tarea3_Aprendizaje_por_Refuerzo.pdf`](informe/Informe_Tarea3_Aprendizaje_por_Refuerzo.pdf)

Q-Learning tabular en tres partes, todas en el notebook
[`Tarea3_Aprendizaje_por_Refuerzo.ipynb`](Tarea3_Aprendizaje_por_Refuerzo.ipynb) (ya ejecutado, sin errores).

| Parte | Qué hay | Gráfico |
|---|---|---|
| **A · Agente roto (CartPole-v1)** | Código original copiado tal cual, tabla de los 4 errores, versión corregida, evaluación de 20 episodios sin exploración | `figuras/A_roto_vs_corregido.png` |
| **B · MountainCar-v0** | Espacios y 5 episodios aleatorios, discretización 20 × 20, hiperparámetros justificados, 6.000 episodios, Q-table, efecto de γ | `figuras/B_mountaincar_curva.png`, `figuras/B_qtable_mountaincar.png` |
| **C · Entorno propio** | `TiendaInventarioEnv` en Python puro (`reset()` y `step(accion)` → `(estado, recompensa, done)`), Q-Learning, comparación con reglas fijas, versión de recompensa que falló, episodio en vivo | `figuras/C_entorno_propio_curva.png` |

Todas las curvas usan **media móvil de 100 episodios**.

## Cómo ejecutarlo

**Google Colab:** [abrir el notebook en Colab](https://colab.research.google.com/github/MrAleYT/tarea3-aprendizaje-por-refuerzo/blob/main/Tarea3_Aprendizaje_por_Refuerzo.ipynb),
descomentar `!pip install -q gymnasium` en la primera celda de código si hace falta y ejecutar `Entorno de ejecución → Ejecutar todo` (unos 2 minutos).

**Local:**

```bash
pip install -r requirements.txt
jupyter notebook Tarea3_Aprendizaje_por_Refuerzo.ipynb   # Kernel → Restart & Run All
```

## Resultados principales

**Parte A.** Los 4 errores: siempre explotar (exploración), `EPS_DECAY = 1.0` (política), `GAMMA = 0.0` (retorno) y
`Q[s][a] = ...` en vez de `+=` (función Q).

| Agente (20 episodios, ε = 0) | Promedio | Máxima | Mínima |
|---|---|---|---|
| Roto | 9.35 | 11 | 8 |
| Corregido | 395.70 | 500 | 162 |

**Parte B.** Discretización 20 × 20 → Q-table de forma (20, 20, 3) = 1.200 entradas. γ = 0.99, Q inicial optimista,
ε de 1.0 a 0 con decaimiento 0.998. Un agente aleatorio llegó a la meta 0 de 1.000 veces; el agente la encontró por
primera vez en el episodio 741 y en evaluación llega **100 de 100 veces** en 123.7 pasos de media (γ = 0.9: 153.1; γ = 0.95: 173.5).

**Parte C.** Tienda de barrio que decide cada noche cuántos botellones pedir (0, 5, 10, 15 o 20). Estado = (stock, día de la semana).

| Política (300 episodios de 28 días) | Ganancia media (USD) | Clientes sin producto |
|---|---|---|
| **Agente Q-Learning** | **144.50** | 7.6 |
| Regla manual (hoy + mañana + 2) | 126.04 | 15.1 |
| Siempre pedir 5 | 20.24 | 71.2 |
| Aleatorio | 1.06 | 9.6 |
| Recompensa v1 = solo ingresos (falló) | 57.93 | 0.5 |

## Estructura

```
├── Tarea3_Aprendizaje_por_Refuerzo.ipynb   # Partes A, B y C
├── figuras/                                # gráficos generados por el notebook
├── informe/                                # informe PDF
├── requirements.txt
└── README.md
```

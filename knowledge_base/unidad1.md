# Unidad 1: Fundamentos y entropía

Carpeta: [`legacy/unidad1_fundamentos/`](../legacy/unidad1_fundamentos/)

## Introducción — [00_intro](../legacy/unidad1_fundamentos/00_intro.ipynb)
Logística, evaluación, objetivos, filosofía, programar vs. diseñar, principios vs. prácticas, *No Silver Bullet*.

## Historia y fundamentos — [01_hist](../legacy/unidad1_fundamentos/01_hist.ipynb)
- **Fallas célebres**: Mariner 1, bug FDIV del Pentium, Mars Climate Orbiter, Boeing 737 MAX.
- **Personas**: Babbage, Ada Lovelace, Turing, Aiken, Margaret Hamilton.
- **Crisis del software** (1968) y nacimiento de la ingeniería de software.
- **The Mythical Man-Month**: canales de comunicación n(n−1)/2, efecto del segundo sistema, complejidad esencial vs. accidental.
- *The Cathedral and the Bazaar*, ciclo de Deming, triángulo de hierro, objetivos SMART.
- **PERT**: tiempo esperado `te = (to + 4·tm + tp) / 6`, desvío `σ = (tp − to) / 6`.

## Entropía — [02_entropy](../legacy/unidad1_fundamentos/02_entropy.ipynb)
Recorrido: termodinámica → mecánica estadística (`S = k·log W`) → entropía de Shannon (compresión, árboles de decisión) → **entropía del software**.

- Los programas que pasan los tests forman un *macroestado*; `W` es cuántos programas distintos los pasan.
- Más código aumenta la entropía; el ideal de TDD es `W = 1`.
- El *mutation testing* explora microestados vecinos. Testear es el trabajo que reduce la entropía.
- Menciona [CodeCarbon](https://codecarbon.io/).

## Caso de estudio — [From FATS to feets](../legacy/unidad1_fundamentos/from_FATS_to_feets.ipynb)
FATS: biblioteca de extracción de características de curvas de luz (relevamiento VVV).

- **Problemas**: `sys.exit`, configuración global que daba resultados incorrectos, rutinas ineficientes (PeriodLS, MaxSlope), 828 errores PEP8 en 1249 líneas, 62 % de cobertura, solo Python 2.
- **Solución**: refactor apoyado en tests de regresión → **feets** (49 tests, 90 % de cobertura, CI, Lomb-Scargle de astropy).
- **feets 2.0** (tesis de Felipe Clariá Dambolena, 2025): grafo de Dask, extractores en Rust (light-curve), índice de mantenibilidad de 72,59 a 88,94.

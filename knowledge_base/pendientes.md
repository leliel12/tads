# Pendientes e inconsistencias

Detectado al armar esta base. **No se modificó ningún archivo del curso.** Lo marcado como "posible" surge de leer el código y no se ejecutó.

## Para atender primero
- [ ] Revisar los datos sensibles en los ejemplos de `legacy/students/sh_design/` antes de reutilizarlos.

## Material
- [ ] Errata "Sotware" en el título de `patrones_arquitectonicos`.

## Archivos referenciados que no están en el repo
- [ ] `codes/style_example.py` (`static_code_analysis`)
- [ ] `prolog/db.pl` (`pattern_matching`)
- [ ] `exceptions/errors_in_c.c` (`exceptions`)

## Diapositivas
- [ ] `02_entropy`: "Termodinámica de la computación" dice *(To add)*.
- [ ] `subinterpreters`: la parte de channels dice "No lo logre hacer andar".
- [ ] `PBT`: muestra `test_property_example.py` pero ejecuta `test_example.py`.
- [ ] `oop`, encapsulamiento: el primer `Persona` asigna `_nombre` y la propiedad lee `__nombre` (confirmar si es un contraejemplo intencional).
- [ ] Posible: `meta`, ejemplo `__init_subclass__`: `nombre.upper()` corre aun en clases abstractas sin `nombre`.
- [ ] Posible: `03_jit`, `create_fractal` usa `color` sin definir (hay un `NameError` guardado; puede ser intencional).

## Código y entorno
- [ ] `mm_mutation/setup.cfg`: `tests_dir=tests_funclibs.py`, el archivo es `test_funclibs.py`.
- [ ] `requirements.txt` ya incluye lo que usan las clases; no incluye lo que solo usan presentaciones de estudiantes (Ray, Spark, Modin, Luigi, Airflow, hvPlot, wfuzz).
- [ ] Probar las slides con las versiones nuevas, sobre todo `mutmut` 3 (config de `mm_mutation/`) y `pandas` 3.
- [ ] Nombres con errata: carpeta `ccoveraqe/`, `requeriments.txt`, `passwords.yxy` (el script de wfuzz pide `passwords.txt`).
- [ ] `tools/slide_md2ipynb.py` declara licencia MIT; el repo es BSD-3.
- [ ] Artefactos versionados que se podrían ignorar: `.DS_Store`, `clib1.o`, `cray.sqlite`, reportes y perfiles de cProfile/scalene.
- [ ] `legacy/unidad1.5_python/oop.pdf` está sin versionar; las carpetas `clase03/` y `clase07/` están vacías.

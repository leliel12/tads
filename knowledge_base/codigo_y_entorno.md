# Código de apoyo y entorno

## Cómo correr las diapositivas
```bash
python -m venv venv && source venv/bin/activate   # Python >= 3.13
pip install -r requirements.txt
jupyter lab
```
`requirements.txt` cubre lo que usan las clases (ver [pendientes.md](pendientes.md)). Algunos temas necesitan además herramientas externas: compilador de C, RabbitMQ/Kafka, Java y Maven, Pharo, wfuzz, SWI-Prolog.

Cada carpeta de diapositivas tiene su `rise.css` (salvo `legacy/students/xarray/`).

## Código por tema
| Ruta | Para qué |
|---|---|
| `legacy/unidad2_calidad/utesting/` | Ejemplos de pytest |
| `legacy/unidad2_calidad/ccoverage/` | Ejemplo de cobertura |
| `legacy/unidad2_calidad/PBT/` | Ejemplos de tests por ejemplos y por propiedades |
| `legacy/unidad2_calidad/cr_mutation/` | cosmic-ray (`cray.sh`, `cray.toml`, resultados) |
| `legacy/unidad2_calidad/mm_mutation/` | mutmut |
| `legacy/unidad2_calidad/06_profiling/` | `time/`, `timeit/`, `cProfile/`, `scalene/`, `pyver_speed.py` |
| `legacy/unidad4_optimizacion/ctypes/` | `clib1.c`, `Makefile`, `callclib1.py` |
| `legacy/unidad4_optimizacion/c_extensions/` | Extensión `fputs` |
| `legacy/students/fuzzy_testing/demo/` | Apps Flask, tests de Hypothesis, scripts de wfuzz (requisitos en `requirements.txt`) |
| `legacy/students/genetic_testing/DEMO/` | Calculadora Java + EvoSuite |

## Herramientas
`tools/slide_md2ipynb.py` convierte Markdown de pandoc-beamer en notebook con diapositivas:
```bash
python tools/slide_md2ipynb.py archivo.md -o salida.ipynb
```
Las secciones se separan con `---`/`----` y los bloques de código pasan a celdas de código.

## Git
- Rama principal: `2025`. Rama de la nueva edición: `2027`.
- Los trabajos de estudiantes llegan por pull request.

# Unidad 4: Optimización y gran volumen de datos

Carpeta: [`legacy/unidad4_optimizacion/`](../legacy/unidad4_optimizacion/)

## [optimizacion](../legacy/unidad4_optimizacion/optimizacion.ipynb)
Complejidad (y por qué no alcanza en casos chicos); niveles: diseño, algoritmos y estructuras, código fuente, build, assembly, runtime; compensaciones, Pareto, cuándo optimizar (Knuth). **Nunca optimizar sin tests.**

## [C_integration](../legacy/unidad4_optimizacion/C_integration.ipynb)
- **ctypes**: llamar a una biblioteca compartida, firmas, cadenas inmutables. Código en [`ctypes/`](../legacy/unidad4_optimizacion/ctypes/).
- **Extensión en C** para `fputs`: `PyObject`, `PyArg_ParseTuple`, `PyMethodDef`, `PyModuleDef`, excepciones, build con `pyproject.toml`. Código en [`c_extensions/`](../legacy/unidad4_optimizacion/c_extensions/).

## [concurrencia](../legacy/unidad4_optimizacion/concurrencia.ipynb)
Hilos vs. procesos, sistema operativo e interrupciones, GIL, `threading`, `multiprocessing`, memoización, joblib (`Parallel`, `memmap`, `Memory`).
La primera celda genera 15.000 archivos `.npy` en `fake_files/` (ignorada por git). El notebook pide **no borrar los outputs**.

## [03_jit](../legacy/unidad4_optimizacion/03_jit.ipynb)
Numba (`jit`, `njit`, `vectorize`, paralelo, AOT) sobre LLVM, con un fractal como ejemplo; object mode; comparación con NumPy.

## [subinterpreters](../legacy/unidad4_optimizacion/subinterpreters.ipynb)
PEP 684 (GIL por intérprete), PEP 734/554 (API), comparación con hilos, procesos y free-threading; benchmarks; limitaciones (según la diapositiva, NumPy falla y Cython/PyO3 no son compatibles). Depende mucho de la versión de Python: revisar antes de dictar.

## [amqp_streaming](../legacy/unidad4_optimizacion/amqp_streaming.ipynb)
RabbitMQ (broker AMQP) vs. Kafka (streaming): hello world, pub/sub, work queues, topics, persistencia.

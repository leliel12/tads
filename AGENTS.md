# AGENTS.md

## Qué es este proyecto
Material de **Técnicas Avanzadas de Diseño de Software (TADS)**, FAMAF-UNC. Se está preparando la edición **2027** (rama `2027`; la rama principal es `2025`).

## Enfoque 2027
- Hoy la mayor parte del código la escriben agentes. La programación es el lenguaje con el que personas y agentes se comunican, y las personas guían el trabajo.
- El diseño sirve para ahorrar trabajo a ambas partes y para mantener correcto el conocimiento compartido sobre qué se está haciendo, evitando problemas computacionales y humanos.
- Por eso se siguen enseñando objetos, protocolos, técnicas de programación, patrones de diseño y buenas y malas ideas: un vocabulario común evita discusiones inútiles.

## Mapa del repositorio
| Ruta | Contenido |
|---|---|
| `README.md` | Cronograma 2027, clase por clase con fechas |
| `legacy/` | Slides de ediciones anteriores (unidades y presentaciones de estudiantes) |
| `knowledge_base/` | Resumen del material; empezar por `knowledge_base/README.md` |
| `tools/` | Utilidades (`slide_md2ipynb.py`) |
| `requirements.txt` | Dependencias de las slides actuales |

## Cómo trabajar
- Versión mínima de Python: **3.13**.
- El material se migra desde `legacy/` **de a una clase**.
- `legacy/` es material de consulta: no editarlo salvo pedido explícito.
- Si cambia la estructura o el contenido, actualizar `knowledge_base/`.
- Los problemas conocidos están en `knowledge_base/pendientes.md`; revisarlos al migrar cada clase.
- Idioma del material: español.

## Por definir
Formato y estructura de las clases nuevas, y cuándo se considera migrada una clase.

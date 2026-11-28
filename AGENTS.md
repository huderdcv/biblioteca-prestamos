# AGENTS.md

## Descripción

Sistema básico de gestión de préstamos de biblioteca, sin interfaz gráfica: funciona como librería de Python más un reporte por terminal.

## Comandos

```bash
python -m pytest
python -m pytest test_prestamos.py::test_x
python reporte.py
```

En Windows, si `python` abre Microsoft Store, usa `py`; en macOS, `python3`.

## Reglas del proyecto

- Solo se implementa en `prestamos.py` y solo se testea en `test_prestamos.py`.
  `catalogo.py` y `reporte.py` no se modifican.
- Solo biblioteca estándar; `pytest` únicamente en los tests. No agregar dependencias.
- El dinero son céntimos enteros (`50` = S/ 0.50); las fechas son `datetime.date`.
- Los mensajes de `ValueError` deben coincidir exactamente con el docstring,
  incluido el id interpolado (ej. `"No existe el préstamo 7"`).
- Nunca cambies un test para que pase. Si el código provisto está mal, demuéstralo
  con un test que falle y corrige la función en su origen; no lo compenses en otra
  función.
- Ciclo obligatorio por función: tests primero (RED, deben fallar con
  `NotImplementedError`), luego implementación (GREEN).

## Otros

- Cuando te lo indique explicitamente me presentarás un plan para agregar una entrada en el archivo `ai-log.md` con los nuevos cambios, interacciónes, decisiones que se tomaron. Para la presentación de este plan debes de seguir las reglas que se mencionan en `ai-log.md`. Me preguntaras, sesde que interacción se considera la entrada, que acepte, rechaze, ajuste, etc. todo lo necesario para tener una entrada bien documentada. Antes de agregar la entrada presentado en el plan yo debo aceptarlo explicitamente.
- Cuando te lo indique explicitamente crearas un commit con para los ultimos cambios de todos archivos, pero antes de realizar el commit me daras opciones para el nombre.

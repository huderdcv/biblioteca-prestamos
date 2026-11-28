# Bitácora de IA

Esta bitácora registra cómo trabajaste con el agente durante el laboratorio: qué le pediste, qué propuso, qué decidiste y cómo lo comprobaste. No se evalúa cuánto código escribió la IA, sino tu criterio: por qué aceptaste, rechazaste o ajustaste cada propuesta. Agrega una entrada por cada paso del laboratorio, otra cada vez que deshagas un cambio del agente y otra por cada error que detectes.

## Plantilla

Copia este bloque para cada entrada nueva:

```markdown
### Entrada N

- **Fecha:** AAAA-MM-DD
- **Paso del laboratorio:** (por ejemplo: memoria del proyecto, plan, RED de devolver, GREEN de devolver, error detectado)
- **Prompt clave (literal):**
  > Pega aquí el prompt exacto que usaste.
- **Qué propuso el agente:** resumen en una o dos líneas.
- **Decisión:** aceptado / rechazado / ajustado. Por qué: ...
- **Cómo lo verifiqué:** tests (`python -m pytest`), reporte (`python reporte.py`), lectura del cambio...
```

## Ejemplo

### Entrada 1

- **Fecha:** el día del laboratorio
- **Paso del laboratorio:** memoria del proyecto (`/init`)
- **Prompt clave (literal):**
  > /init
- **Qué propuso el agente:** creó `AGENTS.md` con un resumen del proyecto, cómo ejecutarlo y una descripción de los archivos.
- **Decisión:** ajustado. Quité la descripción archivo por archivo, porque el agente la puede deducir leyendo el código. Agregué lo que no puede adivinar: que `catalogo.py` y `reporte.py` no se modifican, que los mensajes de error deben ser exactamente los del docstring y que nunca se cambia un test solo para que pase.
- **Cómo lo verifiqué:** leí el archivo completo antes de guardarlo y comprobé que los comandos que menciona funcionan: `python -m pytest` pasa los tests que vienen con el proyecto y `python reporte.py` muestra la tabla.

## Entradas del proyecto

### Entrada 1

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** memoria del proyecto (`/init`)
- **Prompt clave (literal):**
  > /init
- **Qué propuso el agente:** creó `AGENTS.md` con comandos, reglas del proyecto y una descripción archivo por archivo, además de contexto del laboratorio.
- **Decisión:** ajustado. Eliminé las descripciones de archivos y los comentarios que solo sobrecargaban la ventana de contexto, y las instrucciones del laboratorio que no aportan al trabajo diario. Agregué una descripción real del proyecto y reemplacé la descripción del laboratorio por una explicación de qué trata la aplicación.
- **Cómo lo verifiqué:** leí el `AGENTS.md` final y comprobé que los comandos documentados funcionan: `python -m pytest` pasa los 10 tests base y la selección de un test individual también pasa.

### Entrada 2

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** plan
- **Prompt clave (literal):**
  > Quiero implementar `devolver` y `calcular_multa` de `prestamos.py` con TDD, una función a la vez. Propón un plan: para cada función, qué tests escribirías (uno por cada regla del docstring, incluidos los casos límite) y en qué orden. No escribas código todavía.
- **Qué propuso el agente:** plan de tests para `devolver` (caso normal, id inexistente, ya devuelto, ubicación por id) y `calcular_multa` (0, 1 día, varios días, tope 1000, no devuelto), con RED antes de GREEN y un commit por fase.
- **Decisión:** aceptado tal cual. No se ajustó ni se rechazó nada.
- **Cómo lo verifiqué:** lectura del plan y verificación de que los tests propuestos cubren cada regla del docstring, incluidos los casos límite.

### Entrada 3

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED y GREEN de `devolver`
- **Prompt clave (RED):**
  > Escribe en `test_prestamos.py` los tests de `devolver`, uno por cada regla de su docstring, con el mismo estilo que los tests de `prestar`. No modifiques `prestamos.py`.
- **Prompt clave (GREEN):**
  > Implementa `devolver` en `prestamos.py` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** RED: 3 tests (caso normal con ubicación por id, id inexistente, ya devuelto). GREEN: implementación que busca el préstamo por id, valida si ya fue devuelto, guarda la fecha en `devuelto` y lo devuelve; si no existe lanza `ValueError`.
- **Decisión:** aceptado. RED y GREEN sin modificar los tests.
- **Cómo lo verifiqué:** `python -m pytest` (13 passed), `python reporte.py` (tabla con días de atraso y multa pendiente) y revisión del cambio con `git diff`.

### Entrada 4

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED y GREEN de `calcular_multa`
- **Prompt clave (RED):**
  > Escribe en `test_prestamos.py` los tests de `calcular_multa`: el caso normal, los errores y los casos límite que indican su docstring y los de las funciones que usa. Los valores esperados deben salir de los docstrings, no de lo que devuelve el código. No modifiques `prestamos.py`.
- **Prompt clave (GREEN):**
  > Implementa `calcular_multa` en `prestamos.py` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** RED: 7 tests (0 en la fecha límite, 0 antes, 1 día, varios días, justo bajo el tope, tope 1000, no devuelto). GREEN: implementación que valida que esté devuelto, usa `dias_de_atraso` y aplica el máximo de 1000 céntimos. El GREEN inicial expuso un error en `dias_de_atraso` (devolvía 1 en la fecha límite y sumaba 1 día), que se corrigió en origen.
- **Decisión:** aceptado. RED y GREEN sin modificar los tests.
- **Cómo lo verifiqué:** `python -m pytest` (22 passed), `python reporte.py` (tabla con días de atraso y multas, tope S/ 10.00) y revisión del cambio con `git diff`.

## Declaración de uso de IA

Completa esta sección al final del examen:

- **Modelo y proveedor:** Beam Free (opencode).
- **Qué hizo la IA:** Propuso y ajustó `AGENTS.md`, los planes de tests, los tests de `devolver` y `calcular_multa`, y las implementaciones de `devolver`, `calcular_multa` y la corrección de `dias_de_atraso`; el usuario aceptó, ajustó o rechazó cada propuesta.
- **Qué hice yo:** Dirigí el agente, revisé los cambios, ejecuté `python -m pytest` y `python reporte.py`, verifiqué con `git diff` y tomé las decisiones de aceptar/ajustar/rechazar.

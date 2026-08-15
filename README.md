# C3-INGENIERIA_AUTOMATIZACION
Certificación 3: Ingenería de Automatización: APIs, Performance y Seguridad

## Implementación realizada

- Se implementaron las 6 funciones marcadas con `TODO` en `reto-practico/src/release_gate.py`:
	- `pass_rate(passed, total)` — calcula si el pass rate cumple el umbral.
	- `p95_ok(p95_ms, threshold_ms=None)` — comprueba la latencia p95 contra el umbral.
	- `zap_gate(fail_new, warn_new=0, fail_limit=None)` — decide según resultados de ZAP.
	- `mutation_score(killed, total_mutants)` — calcula el ratio de mutants eliminados.
	- `a11y_critical_ok(critical_violations)` — verifica violaciones críticas de Axe.
	- `release_gate(metrics)` — combina los checks y devuelve `{"checks": {...}, "passed": bool}`.

La implementación respeta los umbrales definidos en el ejercicio y los casos borde descritos en las docstrings.

## Instalación de `uv`

Recomendado (instalación aislada con `pipx`):

```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
pipx install uv
```

Alternativa (con `pip` en el usuario):

```bash
python3 -m pip install --user uv
```

Después de instalar `uv`, desde la carpeta `reto-practico/` ejecutar `uv sync`.

## Cómo ejecutar el reto práctico

```bash
# Sitúate en la carpeta del reto
cd reto-practico

# Prepara el entorno de tests
uv sync

# Ejecuta la suite de tests
uv run pytest -v

# Ejecuta el módulo que muestra la decisión del gate
uv run python -m src.release_gate
```

Salida esperada cuando todo está correcto: `14 passed`. Ejemplo de salida cuando el release se bloquea por mutation score:

```json
{
	"checks": {"pass_rate": true, "p95": true, "zap": true, "mutation": false, "a11y": true},
	"passed": false
}
```


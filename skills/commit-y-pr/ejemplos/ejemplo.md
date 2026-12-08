# Ejemplo: commit-y-pr

**Petición:** "Haz commit de esto y prepárame la PR."

**1. Revisión del diff:** 6 ficheros. Aviso: `config/.env.local` está modificado
y contiene una clave de API. Se excluye y se propone añadirlo a `.gitignore`.
También hay un `print("AQUI")` en `pagos/servicio.py:88`; se pregunta si se quita.

**2. Partición propuesta:**

- Commit 1: `pagos/reintentos.py`, `tests/test_reintentos.py`
- Commit 2: `requirements.txt` (subida de la librería HTTP, independiente)

**3. Mensajes** (el repo usa Conventional Commits):

```
fix(pagos): reintenta los cobros ante errores 503 del proveedor

El proveedor devuelve 503 durante sus ventanas de mantenimiento y
marcábamos el cobro como fallido al primer intento, generando tickets
de soporte. Ahora se reintenta hasta 3 veces con espera exponencial
(1, 2 y 4 s). Los 4xx no se reintentan: son errores del cliente.

Refs: #482
```

```
chore(deps): sube la librería HTTP a 2.32.3

Corrige una fuga de conexiones en reintentos (ver changelog).
```

**4. PR:**

```markdown
## Qué y por qué
Los cobros fallaban en las ventanas de mantenimiento del proveedor (503).
Esta PR añade reintentos con espera exponencial solo para errores 5xx.

## Cambios
- Reintentos en `pagos/reintentos.py` (máx. 3, 1/2/4 s).
- Subida de la librería HTTP a 2.32.3 (fuga de conexiones en reintentos).

## Cómo probarlo
1. `pytest tests/test_reintentos.py`: 7 passed.
2. Con el simulador del proveedor en modo 503, el cobro se completa al 2º intento.

## Riesgos y notas
- Un cobro puede tardar hasta 7 s más en el peor caso.
- Fuera de alcance: idempotencia del lado del proveedor (#490).
```

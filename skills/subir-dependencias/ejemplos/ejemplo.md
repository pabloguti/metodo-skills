# Ejemplo: subir-dependencias

**Petición:** "Actualiza las dependencias del frontal, que `npm audit` saca
cosas."

**1. Línea base:** `npm test`, 212 passed; `npm run build`, OK; `npm run lint`,
0 errores. Node 20 según `.nvmrc`, npm 10.

**2. Inventario:** 23 paquetes desactualizados: 14 parches, 7 menores, 2
mayores (librería de fechas 2→3, framework de tests 1→2). `npm audit`: 2
vulnerabilidades altas, ambas con arreglo en parche.

**3. Lotes:**

| Lote | Contenido | Resultado |
|---|---|---|
| 1 | 2 parches con vulnerabilidad | verde |
| 2 | 12 parches restantes | verde |
| 3 | 4 menores de testing | verde |
| 4 | 3 menores de UI | **rojo**: 3 tests de snapshot |
| 4b | bisección del lote 4 | culpable: librería de iconos 4.1; cambia el SVG. Snapshots revisados: el cambio es solo de atributos, se actualizan con OK del usuario |

**4. Mayores:**

- Librería de fechas 2→3: la guía de migración cambia `format()` a tokens
  Unicode (`YYYY` → `yyyy`). 9 usos encontrados y corregidos. Verde.
- Framework de tests 1→2: cambia la configuración y elimina una API usada en
  40 ficheros. **No aplicada**: propuesta como PR aparte.

**Entrega:**
- 21 paquetes actualizados, 2 vulnerabilidades altas resueltas, 0 pendientes.
- Diff del lockfile: 31 paquetes (21 directos + 10 transitivos). Coherente.
- Después: 212 passed, build OK, lint 0 errores.
- Pendiente: framework de tests 2.x en su propia PR.

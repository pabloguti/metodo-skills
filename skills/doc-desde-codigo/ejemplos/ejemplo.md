# Ejemplo: doc-desde-codigo

**Petición:** "El README está viejísimo, actualízalo."

**Lector:** desarrollador nuevo (el README actual mezcla uso y desarrollo; se
pregunta y el usuario confirma).

**Incoherencias encontradas:**

| README decía | Código dice |
|---|---|
| `npm start` | no existe; el script es `npm run dev` |
| Node 16 | `.nvmrc` y `engines` piden Node 20 |
| Variable `DB_URL` | el código lee `DATABASE_URL` (`src/db.ts:4`) |
| — | `REDIS_URL` es obligatoria y no estaba documentada (`src/cola.ts:9`) |
| Carpeta `api/` | se movió a `src/rutas/` |

**Configuración (fragmento del nuevo README):**

| Variable | Obligatoria | Por defecto | Para qué |
|---|---|---|---|
| `DATABASE_URL` | sí | — | Conexión a PostgreSQL |
| `REDIS_URL` | sí | — | Cola de trabajos |
| `PORT` | no | `3000` | Puerto HTTP |

**Verificación:**
- Ejecutados: `npm ci`, `npm run dev` (arranca en :3000), `npm test` (88 passed).
- Sin verificar: `npm run deploy`, porque necesita credenciales del entorno de
  producción.

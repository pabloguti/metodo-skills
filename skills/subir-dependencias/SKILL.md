---
name: subir-dependencias
description: Actualiza las dependencias de un proyecto de forma segura y por lotes (parches y menores primero, mayores una a una leyendo sus breaking changes), con los tests en verde antes y después de cada lote. Funciona con npm/pnpm/yarn, pip/uv/poetry, cargo, go, maven/gradle y similares. Usar cuando se pida actualizar dependencias, arreglar vulnerabilidades de paquetes o subir de versión una librería.
---

# Subir dependencias sin romper nada

Actualizarlo todo de golpe y ver qué explota es la forma más cara de hacerlo:
cuando algo falla no sabes qué paquete fue. Esta skill sube por lotes pequeños
y verifica cada uno.

## 1. Línea base en verde

- Identifica el gestor de paquetes y el lockfile (`package-lock.json`,
  `pnpm-lock.yaml`, `uv.lock`, `poetry.lock`, `Cargo.lock`, `go.sum`…).
- Ejecuta tests, build y linter **antes de tocar nada** y apunta el resultado.
- Si la línea base ya está en rojo, para y díselo al usuario: no se puede
  distinguir lo que rompe la actualización de lo que ya estaba roto.

## 2. Inventario

- Lista lo desactualizado (`npm outdated`, `pip list --outdated`,
  `uv pip list --outdated`, `cargo outdated`, `go list -u -m all`…).
- Lista vulnerabilidades si hay herramienta (`npm audit`, `pip-audit`,
  `cargo audit`, `govulncheck`…).
- Clasifica cada paquete: **parche** (1.2.3 → 1.2.4), **menor** (1.2 → 1.3) o
  **mayor** (1.x → 2.x). Marca los que tienen vulnerabilidades: van primero.

Enseña el inventario al usuario antes de seguir si hay mayores.

## 3. Lotes, de menor a mayor riesgo

1. **Vulnerabilidades** con arreglo en parche o menor.
2. **Parches**: todos juntos.
3. **Menores**: en grupos pequeños, por familia (todo lo de testing, todo lo del
   framework web…).
4. **Mayores**: **una a una**.

Después de cada lote: tests + build + linter. Si algo falla, el culpable está
en ese lote: bisecciona dentro de él o revierte y sigue con el resto.

## 4. Mayores: leer antes de subir

Para cada versión mayor:

- Lee el changelog, las notas de versión o la guía de migración oficial. Cita
  el enlace en la entrega.
- Busca en el código los usos de las APIs que cambian.
- Si existe un codemod oficial, úsalo y revisa su diff.
- Si la migración es grande, propón hacerla en una PR aparte.

## 5. Lockfile

- Regenera el lockfile con el propio gestor, nunca a mano.
- Usa la misma versión del gestor que el proyecto o la CI (mira `engines`,
  `.nvmrc`, `.tool-versions`, `packageManager`): otra versión puede reescribir
  el lockfile entero.
- Revisa el diff del lockfile: si cambian cientos de paquetes que no tocaste,
  algo va mal.

## Reglas

- No subas a versiones beta, rc o canary salvo que se pida.
- No cambies rangos de versión (`^`, `~`, `>=`) sin decirlo.
- Si un paquete está fijado a propósito (comentario, issue), respétalo y pregunta.
- No silencies avisos de deprecación: anótalos para la entrega.

## Entrega

| Paquete | De | A | Tipo | Resultado |
|---|---|---|---|---|
| ... | | | parche / menor / mayor | verde / revertido |

- Vulnerabilidades resueltas y pendientes (con motivo).
- Mayores aplicadas, con enlace a su guía de migración y cambios hechos.
- Mayores **no** aplicadas y por qué.
- Evidencia: tests, build y linter antes y después.

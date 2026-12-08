---
name: commit-y-pr
description: Prepara commits atómicos con mensajes claros y la descripción de una PR a partir del diff real. Usar cuando se pida commitear, hacer un commit, preparar o describir una PR o merge request, o resumir cambios para revisión.
---

# Commits y PRs que se entienden dentro de un año

El historial de git es documentación: dentro de un año alguien hará `git blame`
sobre una línea rara y el mensaje de commit será lo único que le explique por
qué. Esta skill escribe ese mensaje desde el diff real, no desde la memoria.

## 1. Ver qué hay de verdad

- `git status` y `git diff` (y `git diff --staged`). Lee el diff completo; no te
  fíes de lo que crees haber cambiado.
- Busca cosas que **no** deberían ir: ficheros de entorno (`.env`), claves,
  logs, ficheros temporales, prints de depuración, código comentado, cambios de
  formato masivos que no tocan a esta tarea. Si aparecen, avisa antes de seguir.

## 2. Partir en commits atómicos

Un commit = un cambio lógico que se puede revertir solo. Si el diff mezcla
cosas (un refactor y una funcionalidad, un arreglo y una subida de
dependencias), propón separarlos y usa `git add -p` o ficheros concretos.

Nunca `git add -A` o `git add .` a ciegas: añade los ficheros por nombre.

## 3. Respetar la convención del proyecto

Mira `git log --oneline -20`. Si el proyecto usa Conventional Commits
(`feat:`, `fix:`…), un prefijo de ticket o un idioma concreto, síguelo. Si no
hay convención clara, usa:

```
tipo(ámbito): resumen en imperativo, máximo ~70 caracteres

Por qué hacía falta el cambio (el problema, no la solución).
Qué cambia, si no es obvio por el diff.
Efectos secundarios o decisiones que alguien podría cuestionar.

Refs: #123
```

- **Resumen:** qué hace el commit, en imperativo ("añade", "corrige"), sin
  punto final.
- **Cuerpo:** el **porqué**. El qué ya lo cuenta el diff.
- Nada de "arreglos varios", "wip", "cambios".

## 4. Descripción de la PR

```markdown
## Qué y por qué
Dos o tres frases: el problema y cómo lo resuelve esta PR.

## Cambios
- Lista corta, agrupada por área, de lo que cambia.

## Cómo probarlo
1. Pasos concretos para que el revisor lo vea funcionar.
2. Comandos de tests ejecutados y su resultado.

## Riesgos y notas
- Migraciones, cambios de API, flags, cosas que vigilar al desplegar.
- Lo que queda fuera de esta PR, a propósito.
```

Si el cambio es visual, pide o sugiere capturas de antes y después.

## Reglas

- **No hagas commit ni push sin que el usuario lo pida** o lo haya autorizado.
  Por defecto, propón el mensaje y espera.
- Nunca reescribas historial ya publicado (`--amend`, `rebase`, `push --force`)
  sin permiso explícito.
- No afirmes en la PR que los tests pasan si no los has ejecutado.
- Si los hooks de pre-commit fallan, arregla la causa; no uses `--no-verify`.

## Entrega

1. Propuesta de partición en commits (qué ficheros en cada uno).
2. Mensaje de cada commit.
3. Descripción de la PR lista para pegar.
4. Avisos: ficheros sospechosos, cosas que no deberían ir.

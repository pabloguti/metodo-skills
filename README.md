<p align="center">
  <img src="assets/banner.svg" alt="método: skills para que tu agente de código trabaje como un senior" width="100%">
</p>

<p align="center">
  <a href="#instalación-en-30-segundos"><img alt="Instalación en 30 s" src="https://img.shields.io/badge/instalación-30_segundos-34d399?style=for-the-badge"></a>
  <a href="#las-skills"><img alt="Skills" src="https://img.shields.io/badge/skills_gratis-8-5b6cff?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="Licencia MIT" src="https://img.shields.io/badge/licencia-MIT-c7cbe0?style=for-the-badge"></a>
  <img alt="Compatible" src="https://img.shields.io/badge/Claude_Code_·_OpenCode-compatible-ff5f6d?style=for-the-badge">
</p>

<h3 align="center">Tu agente escribe código rápido.<br>Estas skills hacen que además lo escriba <em>bien</em>.</h3>

---

## El problema

Le pides a tu agente que arregle un bug y pasa esto:

- Añade un `try/except` que se traga el error. **El test se pone verde. El bug sigue ahí.**
- Escribe los tests *después* del código. Pasan a la primera… porque no prueban nada.
- Cambia tres cosas a la vez, "funciona", y nadie sabe cuál era la buena.
- Te dice *"esto debería funcionar"* sin haberlo ejecutado.

No es falta de inteligencia. Es **falta de método**.

## La solución

`método` son skills en formato estándar `SKILL.md` que el agente carga **solo cuando la tarea lo pide**. Cada una le impone el proceso que seguiría un senior con años de bugs a sus espaldas, y le obliga a **enseñar la evidencia** en lugar de pedirte fe.

<table>
<tr>
<th width="50%">Sin método</th>
<th width="50%">Con método</th>
</tr>
<tr>
<td>

```text
> arregla el informe, sale vacío

He añadido una comprobación de None
en filtros.py. Debería funcionar ya.
```

</td>
<td>

```text
> arregla el informe, sale vacío

Reproducido: 0 filas, siempre.
git bisect -> a1b2c3d (sube librería
de fechas).
Causa raíz: filtros.py:42 compara
fechas con y sin zona horaria.
Test nuevo: rojo sin arreglo,
verde con él. Módulo: 31 passed.
Riesgo: anual.py usa lo mismo.
```

</td>
</tr>
</table>

## Las skills

| Skill | Qué le enseña a tu agente | |
|---|---|---|
| [**`test-primero`**](skills/test-primero/SKILL.md) | Escribir el test **antes** que el código y verlo fallar por el motivo correcto. Un test que nunca ha estado en rojo no demuestra nada. | Gratis |
| [**`depurar-con-metodo`**](skills/depurar-con-metodo/SKILL.md) | Reproducir antes de tocar, reducir al caso mínimo, `git bisect`, una hipótesis cada vez, arreglar la **causa** y dejar un test que vigile. | Gratis |
| [**`revision-de-codigo`**](skills/revision-de-codigo/SKILL.md) | Revisar contra la intención, verificar antes de afirmar y dar un **veredicto**: aprobado, cambios o bloqueado, con fichero y línea. | Gratis |
| [**`commit-y-pr`**](skills/commit-y-pr/SKILL.md) | Commits atómicos que explican el **porqué** y PRs que el revisor entiende. Detecta el `.env` que se iba a colar. | Gratis |
| [**`subir-dependencias`**](skills/subir-dependencias/SKILL.md) | Actualizar por lotes, de menos a más riesgo, leyendo los breaking changes y con los tests en verde en cada paso. | Gratis |
| [**`doc-desde-codigo`**](skills/doc-desde-codigo/SKILL.md) | README y arquitectura sacados del código real, **ejecutando cada comando** que documenta. | Gratis |
| [**`auditoria-seguridad`**](skills/auditoria-seguridad/SKILL.md) | Secretos (también en el historial), inyecciones, permisos, datos personales en logs y dependencias. Solo hallazgos verificados. | Gratis |
| [**`spec-a-tareas`**](skills/spec-a-tareas/SKILL.md) | De una idea a una spec con criterios **verificables** y tareas pequeñas trazadas a cada criterio. | Gratis |

Cada skill incluye un **ejemplo resuelto paso a paso** en `skills/<nombre>/ejemplos/`.

## Instalación en 30 segundos

**En todos tus proyectos:**

```bash
git clone https://github.com/pabloguti/metodo-skills.git
cp -r metodo-skills/skills/* ~/.claude/skills/
```

**Solo en un proyecto:**

```bash
mkdir -p .claude/skills && cp -r metodo-skills/skills/* .claude/skills/
```

Reinicia la sesión del agente. Ya está.

No hace falta invocarlas: se activan solas cuando pides arreglar un bug o añadir una funcionalidad. Si quieres forzarlas, basta con decir *"usa test-primero"*.

## Cómo funcionan

```text
  tu petición ──► el agente reconoce la tarea ──► carga la skill ──► sigue el proceso
                                                                          │
               ◄── te entrega evidencia: rojo, verde, causa raíz, riesgos ◄┘
```

Sin dependencias, sin servidores, sin claves. Solo Markdown que tu agente lee.

## Qué viene

Más skills con el mismo enfoque: menos fe, más evidencia.

- **¿Echas en falta alguna?** [Propónla en un issue](https://github.com/pabloguti/metodo-skills/issues/new) y cuéntame qué hace mal tu agente.
- **Dale a Watch → Custom → Releases** para enterarte cuando salgan nuevas.

## Preguntas frecuentes

<details>
<summary><b>¿Funciona con agentes que no sean Claude Code?</b></summary>
<br>
Sí, con cualquier agente que lea skills en formato <code>SKILL.md</code>, como OpenCode. Y si tu agente no las carga solo, puedes pegar el contenido como instrucciones.
</details>

<details>
<summary><b>¿Consume muchos tokens?</b></summary>
<br>
No. El agente solo lee la descripción corta de cada skill y carga el resto únicamente cuando la tarea encaja.
</details>

<details>
<summary><b>¿Sirve para mi lenguaje?</b></summary>
<br>
Sí. Las skills describen un método, no una herramienta: el agente descubre el framework de tests y las convenciones de tu proyecto (pytest, jest, vitest, go test, JUnit…).
</details>

<details>
<summary><b>¿Puedo modificarlas?</b></summary>
<br>
Claro. Son Markdown con licencia MIT: adáptalas a las normas de tu equipo.
</details>

---

<p align="center">
  Si te ahorran un bug, <b>dale una estrella</b>: ayuda a que lo encuentre más gente.
</p>

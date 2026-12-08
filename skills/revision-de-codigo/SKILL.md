---
name: revision-de-codigo
description: Revisa un cambio de código (diff, rama, PR o ficheros) y emite un veredicto claro (APROBADO, CAMBIOS o BLOQUEADO) con comentarios línea a línea priorizados por gravedad. Usar cuando se pida revisar código, una PR o un diff, o antes de commitear un cambio importante.
---

# Revisión de código con veredicto

Una revisión útil no es una lista de opiniones: es una decisión ("¿se puede
mergear?") respaldada por hallazgos concretos, cada uno con fichero, línea y
motivo. Esta skill prioriza lo que rompe cosas sobre lo que es cuestión de gusto.

## 1. Delimitar qué se revisa

- Si no se indica, revisa el diff de la rama actual contra la rama principal
  (`git diff main...HEAD`), o los cambios sin commitear (`git diff` y
  `git diff --staged`).
- Lee la descripción de la PR, el ticket o el mensaje de commit: **revisa contra
  la intención**, no solo contra el código. Si no hay intención declarada,
  pregúntala o dedúcela y dilo.
- Si el diff es enorme (más de ~800 líneas), dilo: recomienda partirlo y revisa
  primero lo de más riesgo.

## 2. Leer con contexto

No revises solo las líneas cambiadas. Para cada cambio relevante, abre el fichero
completo y busca quién llama a lo modificado. Muchos bugs están en lo que el diff
**no** toca: un llamador que ahora recibe otro tipo, un caso que ya no se cubre.

## 3. Qué buscar, por orden de prioridad

1. **Corrección:** ¿hace lo que dice? Casos límite (vacío, nulo, cero, máximo),
   errores no gestionados, condiciones de carrera, off-by-one, lógica invertida.
2. **Seguridad:** entrada sin validar, inyección (SQL, comandos, HTML), secretos
   en el código, permisos que no se comprueban, datos personales en logs.
3. **Datos:** migraciones destructivas, pérdida de datos, cambios de contrato de
   API sin versionar, compatibilidad hacia atrás.
4. **Tests:** ¿hay test para el comportamiento nuevo y para el bug arreglado?
   ¿Probarían algo si el código estuviera mal?
5. **Mantenibilidad:** nombres engañosos, funciones que hacen demasiado,
   duplicación evidente, código muerto.
6. **Estilo:** solo si el proyecto tiene una convención clara y se rompe. Lo que
   arregla un formateador no se comenta.

## 4. Verificar antes de afirmar

- Si tienes dudas de que algo sea un bug, compruébalo: ejecuta el test, lee la
  función llamada, busca los usos. Un falso positivo cuesta credibilidad.
- Si puedes ejecutar los tests del proyecto, hazlo y reporta el resultado.
- Lo que no puedas verificar, márcalo como "a confirmar", no como hecho.

## 5. Formato de los hallazgos

Cada hallazgo:

```
[GRAVEDAD] ruta/fichero.ext:línea — qué pasa
  Por qué importa: escenario concreto en que falla.
  Propuesta: cambio sugerido (código si es corto).
```

Gravedades:

- **BLOQUEANTE:** bug, fallo de seguridad o pérdida de datos. No se mergea así.
- **IMPORTANTE:** debería arreglarse en esta PR (falta un test, caso límite).
- **MENOR:** mejora opcional. Máximo 5; si hay más, agrúpalas.

## 6. Veredicto

- **APROBADO:** sin bloqueantes ni importantes. Puede llevar menores.
- **CAMBIOS:** hay importantes, ningún bloqueante.
- **BLOQUEADO:** al menos un bloqueante.

## Reglas

- Empieza siempre por el veredicto y un resumen de 2-3 líneas.
- No reescribas el código del autor salvo que se pida: propones, no impones.
- Reconoce lo que está bien hecho en una línea, si lo hay. Sin adular.
- Nada de "considera quizás tal vez": si algo está mal, dilo claro.

## Entrega

```
VEREDICTO: CAMBIOS
Resumen: ...

BLOQUEANTES (0)
IMPORTANTES (2)
  ...
MENORES (1)
  ...

Verificado: tests del módulo ejecutados, 42 passed.
No verificado: comportamiento con la base de datos real.
```

---
name: spec-a-tareas
description: Convierte una idea o petición en lenguaje natural en una especificación breve (qué y por qué, criterios de aceptación verificables, fuera de alcance) y en una lista ordenada de tareas pequeñas, cada una con su forma de comprobarla. Pregunta solo lo que de verdad falta. Usar cuando se pida planificar una funcionalidad, escribir una spec o historia de usuario, desglosar trabajo en tareas, o antes de empezar a programar algo que no sea trivial.
---

# De la idea a las tareas

La mayoría de los retrasos no vienen de programar despacio, sino de programar
lo que no era. Esta skill fija **qué** se quiere y **cómo se sabrá que está
hecho** antes de escribir código, y lo trocea en pasos que se pueden comprobar.

## 1. Entender la petición

- Reformula la petición en una frase: quién, qué quiere hacer y para qué.
- Explora el código relacionado para saber qué existe ya y qué convenciones
  sigue el proyecto. No propongas construir lo que ya está.

## 2. Preguntar lo que falta, y solo eso

- Haz **como mucho 3-5 preguntas**, solo de cosas que cambian lo que se va a
  construir y que no puedes deducir del código.
- Para cada pregunta, ofrece la opción que recomiendas por defecto. Así el
  usuario puede contestar "vale" y seguir.
- Lo que sea una decisión técnica razonable, decídelo tú y anótalo como
  supuesto.

## 3. La especificación

```markdown
# Nombre de la funcionalidad

## Problema
Quién tiene el problema y por qué importa. 2-3 frases.

## Qué se construye
Descripción breve de la solución, desde el punto de vista del usuario.

## Criterios de aceptación
- Cuando <situación>, el sistema <comportamiento observable>.
- ...

## Fuera de alcance
- Lo que alguien podría esperar y no se hace ahora.

## Supuestos y decisiones
- Lo decidido sin preguntar, para que se pueda corregir.

## Riesgos
- Lo que puede salir mal o requiere cuidado (datos, rendimiento, seguridad).
```

Cada criterio de aceptación debe ser **verificable**: se puede escribir un test
o una comprobación manual concreta. "Que sea rápido" no vale; "la lista carga
en menos de 1 s con 10.000 elementos" sí.

## 4. Las tareas

- Cada tarea cabe en **una sesión de trabajo** (unas horas como mucho) y deja
  el sistema funcionando.
- Ordenadas por dependencias. Primero lo que reduce incertidumbre (la parte
  más arriesgada o desconocida), después lo demás.
- Preferible cortar en vertical (una funcionalidad pequeña de punta a punta)
  que en horizontal (toda la base de datos, luego toda la API, luego toda la
  interfaz).

Formato:

```markdown
### T1. Título en imperativo
- Qué: lo que se hace, con ficheros o módulos previstos.
- Hecho cuando: comprobación concreta (test, comando, criterio de aceptación).
- Depende de: —
```

## Reglas

- No empieces a programar hasta que el usuario dé el visto bueno a la spec,
  salvo que pida explícitamente seguir.
- No infles: si la funcionalidad es pequeña, la spec cabe en media página y
  las tareas son 2-3.
- Todo criterio de aceptación debe quedar cubierto por al menos una tarea.
  Compruébalo antes de entregar.

## Entrega

1. Preguntas (si las hay) con la opción recomendada.
2. La spec.
3. La lista de tareas.
4. Tabla de trazabilidad: criterio de aceptación → tareas que lo cubren.

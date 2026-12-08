---
name: test-primero
description: Escribe el test ANTES del código y lo ve fallar en rojo antes de implementar. Usar siempre que se pida añadir una funcionalidad, arreglar un bug o cambiar un comportamiento en código que tenga (o pueda tener) tests, aunque no se mencione TDD.
---

# Test primero: rojo, verde, limpiar

Un test que nunca se ha visto fallar no demuestra nada: puede pasar por casualidad,
por un mock demasiado amable o porque no ejecuta lo que crees. Esta skill obliga a
ver el rojo antes de escribir una sola línea de implementación.

## Cuándo NO aplicarla

- Cambios sin comportamiento observable: renombrados, formato, comentarios.
- Prototipos desechables que el usuario ha pedido explícitamente sin tests.
- Si el proyecto no tiene framework de tests, propón añadir uno (una línea) y
  pregunta antes de instalar nada.

## Proceso

### 1. Entender el comportamiento esperado

Antes de tocar nada, escribe en una frase qué debe pasar:
"Dado X, cuando Y, entonces Z". Si no puedes escribirla, la petición es ambigua:
pregunta al usuario en vez de adivinar.

### 2. Descubrir cómo se testea en este proyecto

- Localiza el framework y la convención real (pytest, jest/vitest, go test,
  JUnit, rspec…) mirando ficheros de configuración y tests existentes.
- Copia el estilo de los tests vecinos: nombres, fixtures, estructura de carpetas.
- Averigua el comando para ejecutar **un solo test**. Lo vas a usar muchas veces.

### 3. Rojo: escribir el test y verlo fallar

- Un test por comportamiento. Nombre que describa el comportamiento, no la función
  (`test_rechaza_email_sin_arroba`, no `test_validate_2`).
- Ejecútalo. **Debe fallar, y por el motivo correcto**:
  - Correcto: la aserción falla porque el comportamiento no existe todavía.
  - Incorrecto: error de import, de sintaxis o de fixture. Eso no es rojo, es un
    test roto. Arréglalo hasta que falle por la aserción.
- Si pasa a la primera, para: o el comportamiento ya existía o el test no prueba
  lo que crees. Investiga antes de seguir.
- Muestra al usuario la salida del fallo (unas pocas líneas bastan).

### 4. Verde: la implementación mínima

- Escribe lo mínimo para que ese test pase. Sin funcionalidades "de paso".
- Ejecuta el test: verde.
- Ejecuta después los tests del módulo o fichero tocado para comprobar que no has
  roto nada cerca.

### 5. Limpiar

- Refactoriza solo con los tests en verde, y vuelve a ejecutarlos después.
- Elimina duplicación, mejora nombres. No cambies comportamiento en este paso.

### 6. Repetir

Para el siguiente comportamiento (caso límite, error, entrada vacía), vuelve al
paso 3. Casos que casi siempre merecen test propio:

- Entrada vacía, nula o en el límite (0, -1, máximo).
- La ruta de error: qué pasa cuando falla la dependencia.
- El bug concreto que se está arreglando, reproducido tal cual.

## Reglas

- **Nunca** modifiques un test existente para que pase tu implementación sin
  decírselo explícitamente al usuario y explicar por qué el test estaba mal.
- **Nunca** marques un test como skip para avanzar.
- No mockees lo que estás probando. Mockea solo los bordes: red, reloj, disco,
  servicios externos.
- Si un test es lento o inestable, dilo; no lo escondas.

## Entrega

Al terminar, resume en pocas líneas:

1. Comportamientos cubiertos (un test por línea).
2. Evidencia del rojo: qué falló y por qué antes de implementar.
3. Evidencia del verde: el comando ejecutado y su resultado.
4. Lo que queda sin cubrir, si algo.

---
name: depurar-con-metodo
description: Depuración por causa raíz cuando algo se rompe (tests en rojo, build caído, error en producción, comportamiento que cambió sin que nadie lo tocara). Reproduce antes de tocar, reduce al caso mínimo, arregla la causa y no el síntoma, y deja un test que lo vigile. Usar ante cualquier bug, error o fallo, aunque el usuario solo pegue un stack trace.
---

# Depurar con método

El error más caro al depurar es arreglar antes de entender: se parchea el síntoma,
el test se pone verde y el bug vuelve con otra cara. Esta skill impone un orden.

## Proceso

### 1. Parar y guardar la evidencia

Antes de cambiar nada:

- Copia el mensaje de error completo, el stack trace y el comando que lo produjo.
- Anota el estado: rama, último commit (`git log -1 --oneline`), cambios sin
  commitear (`git status`), versión del runtime.
- Si el fallo es intermitente, anótalo: cambia todo el enfoque (ver paso 3b).

### 2. Leer el error de verdad

- Lee el stack trace de abajo arriba hasta la primera línea que sea **código del
  proyecto**, no de librerías. Ese es el punto de partida.
- Lee el mensaje literal. Muchos bugs ya están explicados en él
  ("expected str, got None" dice exactamente qué buscar).

### 3. Reproducir ANTES de tocar

- Consigue un comando que falle siempre. Sin reproducción no hay arreglo
  verificable, solo una esperanza.
- Si no consigues reproducirlo, dilo al usuario y pide datos (entrada exacta,
  entorno, logs). No arregles a ciegas.

**3b. Si es intermitente**, sospecha por este orden: estado compartido entre
tests, orden de ejecución, tiempo y zonas horarias, concurrencia, red, caché.
Ejecuta el test aislado y repetido (por ejemplo 20 veces) para medir la frecuencia.

### 4. Reducir al caso mínimo

Quita todo lo que no haga falta para que siga fallando: menos datos, menos pasos,
menos dependencias. El caso mínimo suele señalar la causa por sí solo.

Si funcionaba antes y ahora no, usa `git bisect` con el comando de reproducción:
encuentra el commit culpable de forma mecánica.

### 5. Hipótesis: una cada vez

- Formula una hipótesis concreta: "falla porque `fecha` llega como string
  cuando viene de la API".
- Diseña una comprobación que la confirme o la descarte (un print, un log, un
  breakpoint, una aserción temporal).
- Cambia **una sola cosa** cada vez. Si cambias tres y funciona, no sabes cuál
  era.
- Si la hipótesis se descarta, apúntalo y pasa a la siguiente. No insistas.

### 6. Arreglar la causa, no el síntoma

Pregúntate: "¿por qué llegó aquí ese valor?" hasta que la respuesta esté en el
código del proyecto y no en la superficie.

Señales de que estás parcheando el síntoma:

- Un `try/except` que traga el error.
- Un `if x is None: return` sin entender por qué es None.
- Subir un timeout sin saber qué es lo lento.
- Cambiar el test para que acepte el valor incorrecto.

Si el arreglo de raíz es grande o arriesgado, propón las dos opciones (parche
temporal y arreglo de raíz) y deja que el usuario decida.

### 7. Dejar un test que lo vigile

- Escribe un test que reproduzca el bug original y **verlo fallar** sin el
  arreglo (revierte el arreglo un momento si hace falta).
- Con el arreglo, el test pasa.
- Ejecuta los tests del módulo afectado para comprobar que no has roto nada.

### 8. Limpiar

Quita prints, logs temporales y breakpoints de depuración.

## Reglas

- Nunca borres ni desactives un test que falla para "arreglar" el build.
- Nunca digas "debería funcionar": ejecuta y muestra el resultado.
- Si tras tres hipótesis descartadas no hay avance, para y resume al usuario lo
  que sabes y lo que has descartado. Un segundo par de ojos vale más que una
  cuarta hipótesis a ciegas.

## Entrega

1. **Síntoma:** qué fallaba, con el error literal.
2. **Causa raíz:** por qué, señalando el fichero y la línea.
3. **Arreglo:** qué cambiaste y por qué ataca la causa.
4. **Evidencia:** el test nuevo en rojo sin el arreglo y en verde con él, y el
   resultado de los tests del módulo.
5. **Riesgos:** otros sitios donde podría pasar lo mismo, si los hay.

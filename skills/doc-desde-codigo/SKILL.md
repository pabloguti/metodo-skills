---
name: doc-desde-codigo
description: Genera o actualiza documentación (README, guía de arquitectura, documentación de API o de módulo) leyendo el código real, verificando cada comando y cada afirmación contra el repositorio. Usar cuando se pida documentar un proyecto o módulo, escribir o mejorar un README, explicar la arquitectura o poner al día documentación desactualizada.
---

# Documentación sacada del código, no de la imaginación

La documentación mala no es la que falta: es la que miente. Un README con un
comando de instalación que ya no funciona hace perder más tiempo que no tener
README. Esta skill documenta solo lo que puede comprobar en el código.

## 1. Para quién y para qué

Antes de escribir, decide (o pregunta) el lector:

- **Usuario** que quiere usarlo: qué es, instalar, primer uso.
- **Desarrollador nuevo** que va a tocarlo: arquitectura, cómo ejecutar en
  local, tests, dónde está cada cosa.
- **Integrador** de una API: endpoints, autenticación, errores.

Un documento, un lector principal.

## 2. Explorar el código

- Punto de entrada: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`,
  `Makefile`, `Dockerfile`, `docker-compose.yml`, scripts de CI.
- Estructura de carpetas de primer y segundo nivel.
- Configuración: variables de entorno que se leen de verdad (busca en el
  código, no solo en `.env.example`).
- Comandos reales: scripts definidos, cómo arranca la CI los tests.
- Si hay documentación existente, contrástala con el código y apunta lo que
  ya no es cierto.

## 3. Verificar cada afirmación

- **Cada comando que escribas, ejecútalo** (instalar, arrancar, tests) si el
  entorno lo permite. Si no puedes, márcalo en la entrega como no verificado.
- Cada ruta, nombre de función o variable que cites debe existir. Búscala.
- Nada de funcionalidades "previstas" descritas como si existieran.

## 4. Estructura de un README

```markdown
# Nombre

Una frase: qué es y para quién.

## Inicio rápido
Requisitos (con versiones) y los comandos mínimos para verlo funcionar.

## Uso
Los 2-3 casos más comunes, con ejemplos que se puedan copiar.

## Configuración
Tabla: variable, obligatoria o no, valor por defecto, para qué sirve.

## Desarrollo
Ejecutar en local, tests, linter, estructura del proyecto.

## Despliegue (si aplica)

## Licencia
```

## 5. Documento de arquitectura

- Diagrama sencillo de componentes (Mermaid o ASCII) y cómo se comunican.
- El recorrido de una petición típica de principio a fin, con los ficheros por
  los que pasa.
- Dónde viven los datos y quién escribe en cada sitio.
- Decisiones no obvias y su motivo, si se pueden deducir (commits, comentarios)
  o preguntar. No las inventes.

## Reglas

- Ejemplos copiables y que funcionen, no pseudocódigo.
- Nunca pongas valores reales de secretos, ni siquiera "de ejemplo" sacados del
  `.env`. Usa marcadores evidentes (`tu-clave-aquí`).
- Si actualizas un documento existente, conserva lo que siga siendo correcto y
  el tono del proyecto; no lo reescribas entero por gusto.
- Prefiere frases cortas y listas a párrafos largos.

## Entrega

1. El documento.
2. Comandos verificados ejecutándolos y comandos sin verificar.
3. Incoherencias encontradas entre la documentación anterior y el código.

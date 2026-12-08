---
name: auditoria-seguridad
description: Audita la seguridad de un repositorio o de un cambio - secretos expuestos, inyecciones (SQL, comandos, HTML), autenticación y permisos, datos personales en logs, configuración insegura y dependencias vulnerables - y entrega hallazgos verificados con gravedad, fichero, línea y arreglo. Usar cuando se pida revisar la seguridad, auditar el código, buscar vulnerabilidades o secretos, o antes de publicar un proyecto.
---

# Auditoría de seguridad con evidencia

Una auditoría con 80 "posibles" problemas no la lee nadie. Esta skill busca lo
que de verdad es explotable, lo verifica y lo ordena por gravedad.

## Alcance y ética

- Audita **código y configuración del proyecto del usuario**. Es análisis
  defensivo.
- No ataques sistemas en producción ni servicios de terceros. Si una
  comprobación exigiera tocar un sistema real, descríbela y deja que el usuario
  decida.
- Si encuentras un secreto real, **no lo copies entero en la respuesta**:
  muestra solo los primeros caracteres y dónde está.

## 1. Mapa del proyecto

- Lenguajes, frameworks, puntos de entrada (rutas HTTP, CLI, colas, webhooks).
- Dónde entra dato no fiable: parámetros, cuerpos, cabeceras, ficheros subidos,
  variables de entorno, respuestas de APIs externas.
- Dónde se usa: base de datos, shell, sistema de ficheros, HTML, redirecciones,
  plantillas, deserialización.

## 2. Comprobaciones

### Secretos
- Busca claves, tokens y contraseñas en el código **y en el historial de git**
  (`git log -p` sobre patrones como `api_key`, `secret`, `password`, `BEGIN
  PRIVATE KEY`, prefijos de claves conocidos). Usa `gitleaks` o `trufflehog`
  si están instalados.
- Ficheros `.env`, claves o volcados de base de datos commiteados.
- Un secreto que estuvo en el historial está comprometido aunque se borrara:
  hay que **rotarlo**, no solo quitarlo.

### Inyección
- SQL construido con concatenación o interpolación de strings.
- Comandos de shell con entrada del usuario (`exec`, `system`,
  `subprocess(..., shell=True)`).
- HTML sin escapar (XSS), `innerHTML`, `dangerouslySetInnerHTML`, plantillas
  con escape desactivado.
- Rutas de fichero construidas con entrada del usuario (path traversal).
- Deserialización insegura (`pickle`, `yaml.load` sin loader seguro, `eval`).
- Peticiones a URLs que controla el usuario (SSRF).

### Autenticación y permisos
- Endpoints sin comprobación de autenticación.
- Comprobación de que el usuario puede acceder **a ese recurso concreto**
  (no solo de que está logueado): el fallo más común es cambiar el id en la URL
  y ver datos de otro.
- Contraseñas sin hash fuerte (bcrypt, argon2, scrypt), tokens sin caducidad,
  comparación de secretos no constante.

### Datos personales y logs
- Contraseñas, tokens, emails o documentos de identidad escritos en logs o en
  mensajes de error devueltos al cliente.

### Configuración
- Modo debug activo en producción, CORS `*` con credenciales, cookies sin
  `Secure`/`HttpOnly`/`SameSite`, cabeceras de seguridad ausentes, TLS
  desactivado en clientes HTTP.

### Dependencias
- `npm audit`, `pip-audit`, `cargo audit`, `govulncheck` o equivalente.
  Prioriza las vulnerabilidades que afectan a código que realmente se usa.

## 3. Verificar

Para cada hallazgo, sigue el flujo: ¿la entrada no fiable llega de verdad hasta
ahí? ¿Hay una validación antes que lo impida? Si no puedes confirmarlo, márcalo
como "a confirmar".

## Gravedad

- **CRÍTICA:** explotable sin autenticación o expone secretos o datos de todos
  los usuarios.
- **ALTA:** explotable con condiciones razonables (usuario autenticado,
  permisos de otro usuario).
- **MEDIA:** requiere condiciones poco probables o defensa en profundidad.
- **BAJA:** buenas prácticas.

## Entrega

```
RESUMEN: 1 crítica, 2 altas, 3 medias.
Lo primero que haría: rotar la clave X y arreglar la inyección en Y.

[CRÍTICA] ruta/fichero:línea — qué es
  Cómo se explota: escenario concreto.
  Arreglo: cambio propuesto.
  Verificado: sí / a confirmar.
```

Termina con lo que **no** se ha revisado (por ejemplo, infraestructura o
configuración del servidor) para que nadie confunda la auditoría con una
garantía.

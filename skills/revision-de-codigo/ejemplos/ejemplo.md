# Ejemplo: revision-de-codigo

**Petición:** "Revisa mi rama antes de abrir la PR." La rama añade paginación al
listado de usuarios.

```
VEREDICTO: BLOQUEADO
Resumen: la paginación funciona en el caso normal, pero el parámetro de orden
se concatena en el SQL (inyección) y la última página pierde un elemento.

BLOQUEANTES (1)
[BLOQUEANTE] api/usuarios.py:58 — `orden` del query string se concatena en la
consulta SQL.
  Por qué importa: `?orden=nombre;DROP TABLE usuarios` se ejecuta tal cual.
  Propuesta: lista blanca de columnas permitidas:
    COLUMNAS = {"nombre", "email", "creado"}
    if orden not in COLUMNAS: raise ValueError(...)

IMPORTANTES (2)
[IMPORTANTE] api/usuarios.py:64 — `offset = pagina * tamano - 1`.
  Por qué importa: con 25 usuarios y tamaño 10, la página 3 devuelve 4 en vez
  de 5. Comprobado con el test que añado abajo.
  Propuesta: `offset = (pagina - 1) * tamano`.
[IMPORTANTE] tests/test_usuarios.py — no hay test para la última página ni
para página 0 o negativa.

MENORES (1)
[MENOR] api/usuarios.py:51 — el tamaño máximo (100) está repetido en dos
sitios; extraer a una constante.

Bien hecho: el contrato de respuesta incluye `total`, el frontal lo agradecerá.

Verificado: suite del módulo, 18 passed; test nuevo de última página, falla.
No verificado: rendimiento con tablas grandes (falta índice en `creado`?).
```

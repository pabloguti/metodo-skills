# Ejemplo: spec-a-tareas

**Petición:** "Quiero que los usuarios puedan exportar sus pedidos a Excel."

**Preguntas (con opción recomendada):**
1. ¿CSV vale o tiene que ser .xlsx? *Recomiendo CSV: Excel lo abre, sin
   dependencias nuevas.* Respuesta: "xlsx, que lo piden así".
2. ¿Todos los pedidos o filtrados por fechas? *Recomiendo los filtros que ya
   tiene el listado.* Respuesta: "vale".

**Spec:**

```markdown
# Exportar pedidos a Excel

## Problema
Los clientes copian a mano el listado de pedidos para su contabilidad y
piden a soporte exportaciones (unas 15 por semana).

## Qué se construye
Un botón "Exportar a Excel" en el listado de pedidos que descarga un .xlsx
con los pedidos que se ven con los filtros actuales.

## Criterios de aceptación
- CA1. Cuando el usuario pulsa Exportar, descarga un .xlsx con una fila por
  pedido y columnas: fecha, número, estado, total.
- CA2. Cuando hay filtros activos, el fichero contiene solo los pedidos filtrados.
- CA3. Un usuario nunca obtiene pedidos de otro usuario.
- CA4. Con 5.000 pedidos, la descarga empieza en menos de 3 s.

## Fuera de alcance
- Exportación programada o por email. Otros formatos (PDF).

## Supuestos y decisiones
- Se usa la librería de xlsx más extendida del stack. Fechas en la zona
  horaria del usuario.

## Riesgos
- Volumen: más de 50.000 filas requeriría generación en segundo plano.
```

**Tareas:**

```markdown
### T1. Generar el xlsx a partir de una lista de pedidos
- Qué: función pura en `pedidos/exportar.py` + test con 3 pedidos.
- Hecho cuando: el test abre el fichero y comprueba columnas y valores.
- Depende de: —

### T2. Endpoint GET /pedidos/exportar con los filtros del listado
- Qué: reutiliza la consulta del listado, filtrada por usuario.
- Hecho cuando: tests de filtros y de aislamiento entre dos usuarios.
- Depende de: T1

### T3. Botón en el listado
- Qué: botón que llama al endpoint con los filtros actuales.
- Hecho cuando: prueba manual con filtros; el nombre del fichero lleva la fecha.
- Depende de: T2

### T4. Medir con 5.000 pedidos
- Qué: dataset de prueba y medición del tiempo hasta el primer byte.
- Hecho cuando: menos de 3 s, cifra apuntada en la PR.
- Depende de: T2
```

**Trazabilidad:** CA1 → T1, T3 · CA2 → T2 · CA3 → T2 · CA4 → T4.

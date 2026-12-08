# Ejemplo: depurar-con-metodo

**Petición:** "El informe mensual sale vacío desde ayer. Arréglalo."

**1. Evidencia:** sin error visible, solo el fichero vacío. Último commit:
`a1b2c3d actualiza dependencias`. Entorno: Python 3.12.

**3. Reproducir:** `python -m informes.mensual --mes 2026-11` genera 0 filas.
Falla siempre.

**4. Reducir:** la consulta a la base de datos devuelve 340 filas; el filtro
`filtrar_por_mes()` las deja en 0. El fallo está en el filtro.

`git bisect` con el comando de reproducción señala `a1b2c3d`: la subida de
la librería de fechas.

**5. Hipótesis:**
- H1: el mes llega con otro formato. Se imprime y es `"2026-11"`, como antes.
  Descartada.
- H2: la librería nueva devuelve fechas con zona horaria y la comparación con
  fechas sin zona da siempre falso. Una aserción temporal lo confirma:
  `fila.fecha.tzinfo` ahora es UTC.

**6. Causa raíz:** `informes/filtros.py:42` compara fechas con zona y sin
zona. El arreglo normaliza ambas a UTC en la entrada, en lugar de envolver la
comparación en un `try`.

**7. Test:**

```python
def test_filtra_por_mes_con_fechas_con_zona_horaria():
    filas = [fila(fecha="2026-11-15T10:00:00+00:00")]
    assert len(filtrar_por_mes(filas, "2026-11")) == 1
```

Sin el arreglo: `assert 0 == 1`. Con el arreglo: pasa. Módulo completo: 31
passed.

**Entrega:**
- Síntoma: informe vacío, sin error.
- Causa: fechas con zona horaria tras subir la librería de fechas
  (`filtros.py:42`).
- Arreglo: normalizar a UTC al leer.
- Evidencia: test nuevo, rojo sin arreglo y verde con él; 31 passed.
- Riesgo: `informes/anual.py` usa la misma comparación; conviene revisarlo.

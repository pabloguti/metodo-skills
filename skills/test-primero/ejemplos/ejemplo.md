# Ejemplo: test-primero

**Petición:** "Añade un descuento del 10 % a los pedidos de más de 100 €."

**1. Comportamiento:** dado un pedido de 120 €, al calcular el total, entonces el
total es 108 €. Pregunta abierta: ¿y un pedido de exactamente 100 €? Se pregunta
al usuario; responde "a partir de 100 incluido".

**3. Rojo:**

```python
def test_descuento_10_por_ciento_desde_100():
    assert total_pedido(subtotal=100) == 90

def test_sin_descuento_por_debajo_de_100():
    assert total_pedido(subtotal=99.99) == 99.99
```

```
FAILED test_descuento_10_por_ciento_desde_100 - assert 100 == 90
```

Falla por la aserción: el descuento no existe. El segundo pasa, lo cual es
esperado, porque documenta un comportamiento que ya existe.

**4. Verde:**

```python
def total_pedido(subtotal):
    if subtotal >= 100:
        return round(subtotal * 0.9, 2)
    return subtotal
```

```
2 passed
```

**Entrega:**
- Cubierto: descuento en 100 € exactos y ausencia de descuento por debajo.
- Rojo visto: `assert 100 == 90` antes de implementar.
- Verde: `pytest tests/test_pedidos.py`, 2 passed; módulo completo, 14 passed.
- Sin cubrir: importes negativos (fuera del alcance de esta petición).

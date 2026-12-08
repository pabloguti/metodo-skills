# Ejemplo: auditoria-seguridad

**Petición:** "Voy a hacer público este repo. ¿Hay algo de seguridad que deba
arreglar antes?"

```
RESUMEN: 1 crítica, 1 alta, 2 medias.
Lo primero: rotar la clave de la pasarela de pagos ANTES de publicar, y
arreglar el acceso a facturas de otros usuarios.

[CRÍTICA] historial de git, commit 3f9e2a1 — clave de la pasarela de pagos
(empieza por "sk_live_4f…") en config/settings.py. Se borró en un commit
posterior, pero sigue en el historial.
  Cómo se explota: cualquiera que clone el repo público la recupera con git log.
  Arreglo: 1) rotar la clave en el panel del proveedor, 2) leerla de una
  variable de entorno, 3) reescribir el historial solo si se quiere limpiar;
  rotar es lo que de verdad protege.
  Verificado: sí.

[ALTA] rutas/facturas.py:31 — GET /facturas/<id> comprueba que hay sesión,
pero no que la factura sea del usuario.
  Cómo se explota: un usuario cambia el id en la URL y descarga facturas
  ajenas.
  Arreglo: filtrar por propietario:
    factura = Factura.get(id=id, usuario_id=usuario_actual.id)
  Verificado: sí, con un test que crea dos usuarios.

[MEDIA] app.py:12 — DEBUG=True por defecto si no hay variable de entorno.
  Arreglo: por defecto False.

[MEDIA] servicios/correo.py:54 — se loguea el email completo del destinatario
en cada envío.
  Arreglo: loguear solo el id del usuario.

No revisado: configuración del servidor, cortafuegos, copias de seguridad.
```

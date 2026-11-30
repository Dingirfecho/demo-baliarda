# Demo Baliarda · Gateway de proveedores

Demo de **bci consulting** para Laboratorios Baliarda: una casilla única de proveedores que clasifica cada mail y lo lleva al circuito correcto.

**Alcance:** (1) Facturas y Órdenes de Pago · (2) Consultas de proveedores. Retenciones queda fuera: los certificados se detectan y se derivan a una persona.

## Cómo funciona
1. El portal (`index.html`, GitHub Pages) manda el mail simulado (con adjunto en base64) al webhook de n8n.
2. n8n clasifica con Gemini → enruta: Facturas/OP (extracción + validaciones), Consultas (respuesta solo con datos verificados) u Otros (revisión manual).
3. Cada documento queda como una fila en la bandeja (confianza, estado, circuito, tiempo), lista para planilla SAP.

**Salvaguardas:** validación de CUIT y de comprobante, detección de duplicados, umbral de confianza (si no está seguro marca *Revisar*), y las consultas solo se responden con datos que existen en la base; si no, se derivan a un analista con contexto.

## Endpoints (n8n cloud)
- `POST /webhook/baliarda-gateway` · `{ de, asunto, cuerpo, adjunto?: { nombre, mime, b64 } }`
- `GET /webhook/baliarda-bandeja`

Workflows: "Baliarda · Gateway de Proveedores (demo BCI)" y "Baliarda · Bandeja (lectura para el portal)".

## Escenarios para probar
Consulta con dato · consulta sin dato (se deriva) · factura PDF · orden de pago · certificado de retención (se deriva) · mail sin relación (revisar). Muestras en `assets/muestras/`.

## Limitaciones del demo
Datos ficticios, respuestas simuladas (no se envían mails), sin carga directa a SAP, webhooks públicos sin autenticación (usar solo para demo).

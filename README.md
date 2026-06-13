# Automatización del Expediente de Adjudicación Municipal (Puebla) — n8n

Sistema de 4 flujos en **n8n** que automatiza el armado del expediente de adjudicación que los municipios pequeños de Puebla deben presentar ante la Auditoría Superior del Estado (ASE): de los documentos fuente (facturas CFDI, pólizas de pago, constancias fiscales) al expediente legal completo, con validación antifraude e IA.

Proyecto del **Reto AI Academy de Platzi — "Automatiza el flujo que nadie quiere hacer"**, por Daniel Flores Rojas.

## Los 4 flujos

| Flujo | Entrada | Salida |
|---|---|---|
| **v1 — Cruce CFDI ↔ Pólizas** | Export SAT (.xlsx) + pólizas (.pdf) | Excel con cruce por UUID + 9 validadores antifraude (CFDI cancelado, pago antes de factura, fraccionamiento, umbral, etc.) |
| **v2 — Llenado del maestro** | + Excel maestro (.xlsm) | ZIP de expedientes .xlsm llenos, **macros VBA intactas** |
| **v3 — IA + 69-B** | igual que v2 | v2 + justificación generada con IA (DeepSeek) + verificación del RFC contra la lista 69-B del SAT |
| **v4 — Padrón de proveedores** | CSF + opinión 32-D (.pdf) | Excel del padrón (28 campos) extraído sin OCR |

## Cómo usarlo

1. Levanta n8n en Docker con permiso para `zlib` (lo usa el editor de .xlsm):

   ```bash
   docker volume create n8n_data
   docker run -d --name n8n -p 5678:5678 \
     -v n8n_data:/home/node/.n8n \
     -e GENERIC_TIMEZONE="America/Mexico_City" -e TZ="America/Mexico_City" \
     -e NODE_FUNCTION_ALLOW_BUILTIN=zlib \
     docker.n8n.io/n8nio/n8n
   ```

2. En n8n: **Create Workflow → ⋯ → Import from File** y selecciona el JSON que quieras de `workflows/`.

3. En los flujos v3 y v4, abre el nodo de código y reemplaza `TU_API_KEY_DEEPSEEK_AQUI` por tu propia API key de DeepSeek (en `CONFIG.ia.apiKey` / `CONFIG_P.ia.apiKey`).

4. Activa el workflow y abre la URL del formulario para subir los archivos.

## Detalles técnicos destacados

- **Edición de .xlsm sin romper macros:** los flujos v2/v3 editan el XML interno del archivo (ZIP) con `zlib` puro, conservando el proyecto VBA byte a byte y forzando recálculo al abrir.
- **Validación contra fuentes oficiales:** umbrales 2026 del Apartado "H" de la Ley de Egresos de Puebla (parametrizados, configurables por año) y descarga en vivo de la lista 69-B del SAT.
- **Fail-soft:** si DeepSeek o el SAT no responden, los flujos terminan igual y reportan el problema en las alertas.

## Documentación

- `docs/DOCUMENTACION_Flujo_v1.md` — arquitectura, entradas/salidas y validadores del flujo base.
- `docs/INSTRUCCIONES_v2.md` — guía de instalación y de los flujos v2, v3 y v4.
- `PARTICIPACION_PLATZI.md` — descripción del proyecto para el reto.

## Aviso

Workflows probados con datos reales de municipios poblanos (ejercicio fiscal 2026). Las API keys fueron removidas; sustitúyelas por las tuyas. No subas a este repo archivos con datos personales de proveedores ni llaves privadas.

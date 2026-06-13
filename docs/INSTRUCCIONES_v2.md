# Instrucciones — Workflow v2 "Llenado Datos maestro"

## 1. Requisito único: recrear el contenedor de n8n con permiso para `zlib`

El nodo de llenado edita el .xlsm por dentro (formato ZIP) y necesita el módulo nativo `zlib` de Node. Por seguridad, n8n solo lo permite si se declara al arrancar. Tus datos NO se pierden (viven en el volumen `n8n_data`).

En Terminal:

```bash
docker rm -f n8n
docker run -d --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e GENERIC_TIMEZONE="America/Mexico_City" -e TZ="America/Mexico_City" \
  -e NODE_FUNCTION_ALLOW_BUILTIN=zlib \
  docker.n8n.io/n8nio/n8n
```

Espera ~20 segundos y abre `http://localhost:5678` — tu cuenta y el workflow v1 siguen ahí.

## 2. Importar el workflow v2

`Create Workflow` → menú `⋯` → `Import from File` → `Flujo_v2_Llenado_Maestro.json` → guardar → activar (toggle **Active**). (O pídele a Claude que lo importe y pruebe por el navegador.)

## 3. Uso

Abrir la URL del formulario del v2 (clic en el nodo "Formulario de carga" → Production URL) y subir **en una sola carga**:

1. El maestro `0. Proceso ADJ_DIRECTA 2026.xlsm` (se usa como plantilla, NO se modifica el original)
2. El export de CFDIs del SAT (`.xlsx`)
3. Las pólizas del mes (`.pdf`, una o varias)

**Salida:** `expedientes_llenados.zip` con un `EXPEDIENTE_{póliza}_{uuid}.xlsm` por cada póliza cruzada (hoja `Datos` ya llenada, macros intactas, fórmulas recalculan al abrir) + `ALERTAS.txt` con los hallazgos.

## 4. Qué llena y qué no

**Llena automáticamente:** concepto (C44), importe/IVA/ISR (B62/B63/B65), nombre del proveedor física o moral (B53/B55/B57), RFC (B72), presupuesto asignado (C38), fechas de pago y factura (C106/C110), serie-folio (C109), UUID (C111), importe pagado (C113), referencia de pago (C114).

**No llena (decisión humana):** números de oficio/concurso/contrato (consecutivos del municipio), necesidad y justificación (C45/C46 — generables con IA en fase posterior), partida COG (C47), datos de propuestas perdedoras, hoja Anexo 1 (el SAT no exporta precios unitarios).

## 5. Workflow v3 (`Flujo_v3_IA_69B.json`) — v2 + IA + 69-B

Mismo formulario y salida que v2, con dos capacidades extra dentro del nodo "Cruce y llenado del maestro":

- **C45 (necesidad) y C46 (justificación) generados con IA**: una sola llamada a DeepSeek por lote, redacta textos formales a partir del concepto real de cada factura. Configuración en `CONFIG.ia` (API key, modelo). **La API key vive en texto plano dentro del nodo: rotarla antes de compartir el flujo o el JSON con terceros, y no pegar keys en chats.** Los conceptos de compra se envían a la API de DeepSeek — evaluar política de datos antes de usarlo en producción con un municipio.
- **Verificación 69-B (EFOS)**: descarga en cada corrida el listado público completo del SAT y alerta si el RFC del proveedor aparece (Definitivo/Presunto → "NO CONTRATAR/NO PAGAR"; Desvirtuado/Sentencia favorable → "documentar").

Ambas son **fail-soft**: si DeepSeek o el SAT no responden, el flujo termina igual y lo reporta en ALERTAS.txt ("IA no disponible…", "69-B no verificado…").

Probado el 13-jun-2026: ejecución exitosa con maestro real, C45/C46 generados correctamente y lista 69-B descargada sin coincidencias.

## 6. Workflow v4 (`Flujo_v4_Padron_Proveedores.json`) — Padrón de proveedores automático

**Entrada:** las CSF (Constancias de Situación Fiscal) y opiniones de cumplimiento 32-D de los proveedores, en PDF, todas en una sola carga.
**Salida:** `padron_proveedores.xlsx` — una fila por proveedor con 28 columnas: personalidad física/moral (por longitud del RFC), nombre/razón social, RFC, CURP, idCIF, régimen capital, estatus en el padrón del SAT, domicilio fiscal completo (vialidad, números, colonia, localidad, municipio, entidad, CP, entre calles), actividad económica principal (la de mayor %), fecha de emisión de la CSF, resultado de la opinión 32-D (cruzada por RFC, con folio y fecha) y ALERTAS.

**Cómo funciona:** las CSF del SAT traen texto embebido — **no se necesita OCR**. El parser localiza las etiquetas oficiales del formato SAT (tolerante a acentos y espacios) y extrae los valores. Como el PDF del SAT pega las palabras ("VIVEROSDELVALLE"), una llamada a DeepSeek re-espacia los textos con instrucción estricta de no cambiar ni una letra (fail-soft: sin IA, los datos salen pegados pero correctos).

**Alertas:** opinión 32-D NEGATIVA (no contratar), proveedor sin 32-D en el lote, estatus distinto de ACTIVO en el SAT, RFC no detectado, y documentos no procesables.

**Límite conocido:** INE, comprobantes de domicilio y actas escaneadas son imagen pura — el flujo los lista con alerta de "captura manual". Procesarlos requeriría un servicio de OCR (fase posterior, junto con el VPS).

**Probado el 13-jun-2026** con los documentos reales de MOREZ: CSF parseada completa, 32-D POSITIVA cruzada por RFC, re-espaciado correcto por IA e INE marcado para captura manual.

## 7. Notas

- v1 (`Flujo_Cruce_CFDI_Polizas.json`) queda como versión preliminar de solo-reporte; v2 la contiene y agrega el llenado.
- Si el maestro cambia de estructura (filas distintas en `Datos`), el mapeo de celdas vive en la lista `sets` del nodo "Cruce y llenado del maestro".
- Umbrales 2026 parametrizados en `CONFIG` del mismo nodo.

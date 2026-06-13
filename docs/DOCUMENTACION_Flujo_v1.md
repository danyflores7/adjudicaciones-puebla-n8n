# Documentación — Flujo n8n "Cruce CFDI ↔ Pólizas" (v1, versión preliminar)

**Proyecto:** Automatización del proceso de adjudicación municipal (Puebla, ejercicio 2026)
**Workflow:** `Cruce CFDI ↔ Pólizas — Expediente ADJ 2026` · **Estado:** v1 preliminar, probado de punta a punta el 12-jun-2026 con datos reales de marzo (Vicente Guerrero)
**Archivo importable:** `Flujo_Cruce_CFDI_Polizas.json`

---

## 1. Problema que resuelve

Hoy el expediente de adjudicación se arma transcribiendo a mano, hacia la hoja `Datos` del Excel maestro (`0. Proceso ADJ_DIRECTA 2026.xlsm`), información que ya existe en otros documentos: la factura (CFDI), la póliza de egreso del sistema contable y el padrón de proveedores. La hoja `Datos` alimenta ~40 hojas-plantilla que generan todos los documentos del expediente.

Este flujo automatiza la parte de **captura y validación**: extrae los datos de los documentos fuente, los cruza entre sí y entrega una tabla lista con cada campo ya nombrado según la celda de `Datos` a la que corresponde, más una columna de alertas de riesgo ante la ASE.

## 2. Entradas (en una sola carga vía formulario web)

| Entrada | Formato | Origen | Qué se extrae |
|---|---|---|---|
| Export de CFDIs del SAT | `.xlsx` (ej. `MARZO PROCESOS.xlsx`) | Descarga del portal del SAT (metadata de facturas recibidas) | UUID, fecha de emisión, RFC y razón social del emisor, conceptos, subtotal, descuento, IVA, retenciones ISR/IVA, total, estado (vigente/cancelado), forma y método de pago |
| Pólizas de egreso del mes | `.pdf` (una o varias, ej. `E030000057.pdf`) | Sistema contable municipal | Número de póliza, fecha de pago, beneficiario, UUID(s) referenciado(s), número de requisición, referencia de pago, fuente de financiamiento |

URL del formulario (mientras el contenedor Docker corre en esta máquina):
`http://localhost:5678/form/92de0de1-f857-4451-98c0-e9f0c27d57b1`

## 3. Salida

Un archivo `reporte_cruce_adjudicaciones.xlsx` que se descarga automáticamente al enviar el formulario. Una fila por cada combinación póliza↔UUID, con columnas nombradas según su celda destino en la hoja `Datos` del maestro (ej. "FECHA PAGO (Datos C106)", "UUID (Datos C111)", "IMPORTE (Datos B62)"), más:

- **MODALIDAD SUGERIDA**: clasificación contra los umbrales 2026 del Apartado "H".
- **REQUIERE ANEXO 1**: "SÍ" cuando la factura tiene más de 2 conceptos o retención de ISR (regla del maestro).
- **ALERTAS**: hallazgos de riesgo (ver §5).
- Fila final **— RESUMEN —**: pólizas procesadas y CFDIs del export que no tienen póliza en el lote.

## 4. Cómo funciona (arquitectura de nodos)

```
[Formulario de carga]  ← el usuario sube .xlsx del SAT + .pdf de pólizas
        │
[Separar archivos]     ← Code: clasifica cada binario por extensión (pdf / xlsx)
        │
[¿Es PDF?]             ← IF: bifurca el lote
   ├─ sí → [Texto de pólizas (PDF)]   ← Extract From File: PDF → texto plano
   └─ no → [Filas del SAT (XLSX)]     ← Extract From File: XLSX → una fila por CFDI
                │
        [Unir ramas]   ← Merge (append, 2 entradas): espera a que AMBAS ramas terminen
                │
        [Cruce y validadores]  ← Code (núcleo): parseo de pólizas por regex,
                │                 índice de CFDIs por UUID, cruce y validadores
        [Generar reporte XLSX] ← Convert to File
                │
        [Entregar descarga]    ← Form Ending: devuelve el binario al navegador
```

Decisiones técnicas relevantes:

- **El Merge es obligatorio**: si ambas ramas conectan directo al nodo de cruce, n8n lo ejecuta una vez por rama (con datos incompletos). El Merge en modo *append* espera ambas y entrega todo junto. (Este fue un bug real corregido durante la prueba en vivo.)
- **Form Ending, no Respond to Webhook**: desde n8n ~1.6x los formularios exigen cerrar con un nodo Form en modo *completion*; se usa `respondWith: returnBinary` para que la descarga inicie sola.
- **El discriminador entre filas SAT y textos de póliza** es la presencia del campo `text` (lo produce solo la extracción de PDF).
- **Tolerancia a variantes del export SAT**: los encabezados se normalizan a minúsculas y se aceptan alias (el export de febrero trae columnas extra "Periodo"/"Version"; el de marzo no).
- **El parseo de pólizas es por expresiones regulares** sobre el texto del PDF (formato del sistema contable municipal: "Póliza No.:", "Fecha:", "Nombre:", UUID, "Cheque o Clave:", "Fuente financ.:"). Una póliza puede referenciar varios UUIDs; todos se procesan.

## 5. Validadores incluidos y su fundamento

| Validador | Regla | Fundamento / por qué importa |
|---|---|---|
| CFDI cancelado | Columna "Estado" del SAT contiene "cancelado" | Observación clásica de la ASE: pagos soportados con CFDI cancelados |
| Pago antes de factura | Fecha de póliza < fecha de emisión del CFDI | Inconsistencia documental que un auditor detecta de inmediato (en marzo real: pagos hasta 23 días antes de la factura) |
| Pago tardío | > 45 días entre factura y pago | Regla operativa embebida en el propio maestro (nota en `Datos` D110) |
| Modalidad por monto | Subtotal sin IVA vs umbrales 2026: AD ≤ $49,088.28 · Inv3 ≤ $261,804.13 · Concurso ≤ $2,727,126.30 | Art. 15 de la Ley de Adquisiciones de Puebla + Apartado "H" de la Ley de Egresos 2026 (montos SIN IVA). Nota: el maestro .xlsm aún trae la tabla 2025 — este flujo usa la 2026 verificada |
| Posible fraccionamiento | Suma mensual por RFC > umbral de AD aunque cada factura individual quede debajo | Art. 16: el monto se considera global por adjudicación; dividir compras para caer en AD es observación recurrente |
| Aritmética del CFDI | subtotal − descuento + IVA − retenciones ≠ total | Detecta capturas/facturas inconsistentes antes de que lleguen al expediente |
| Método PPD | CFDI con "Pago en Parcialidades o Diferido" | Exige complemento de pago; sin él, la deducción/soporte queda coja |
| UUID en varias pólizas | Mismo UUID referenciado por >1 póliza | Posible pago duplicado o parcialidades a verificar |
| Póliza sin CFDI / CFDI sin póliza | UUID de la póliza no está en el export, y viceversa | Expediente incompleto: la causa #1 de pliegos de observación |

**Configuración parametrizada:** los umbrales y la regla de 45 días viven en el objeto `CONFIG` al inicio del nodo "Cruce y validadores". Se actualizan una vez al año con la nueva Ley de Egresos, sin tocar el resto del código (hay una nota adhesiva en el canvas que lo recuerda).

## 6. Limitaciones conocidas de la v1

- El fraccionamiento se calcula **por mes calendario** (el universo del export subido); el Art. 16 habla de monto global por adjudicación — es una heurística de alerta, no un dictamen.
- No valida 69-B/EFOS ni opinión 32-D (requiere API externa; planeado para fase posterior).
- No consulta el estado del CFDI en vivo ante el SAT; depende de la columna "Estado" del export.
- El reporte aún se transcribe a mano al maestro .xlsm → **eso es lo que automatiza la v2** (ver abajo).
- Pólizas escaneadas (imagen sin texto) no se pueden parsear; las del sistema contable traen texto y funcionan.

## 7. v2 (siguiente eslabón): llenado automático de la hoja `Datos` del maestro

**Workflow:** `Llenado Datos maestro — Expediente ADJ 2026 (v2)` · archivo `Flujo_v2_Llenado_Maestro.json`

Agrega una tercera entrada al formulario: el **maestro .xlsm**. Por cada póliza del lote, el flujo escribe directamente en la hoja `Datos` de una copia del maestro los campos extraídos (concepto C44, importes B62/B63/B65, proveedor B53/B55/B57, RFC B72, fechas C106/C110, factura C109/C111, importe pagado C113, referencia C114, presupuesto C38) y entrega un ZIP con un .xlsm por trámite más un `ALERTAS.txt`.

Punto técnico clave: los .xlsm contienen macros VBA que las librerías comunes destruyen al guardar. La v2 **edita el XML interno del archivo sin reescribir el proyecto VBA**, por lo que las macros (`CONVERTIRNUM`, etc.) quedan intactas, y activa `fullCalcOnLoad` para que Excel recalcule todas las fórmulas dependientes al abrir. Requiere arrancar el contenedor de n8n con la variable `NODE_FUNCTION_ALLOW_BUILTIN=zlib` (instrucciones en `INSTRUCCIONES_v2.md`).

Lo que la v2 **no** llena (sigue siendo decisión humana): números de oficio/concurso/contrato (consecutivos del municipio), justificación y necesidad de la compra (C45/C46), partida COG (C47), datos de las propuestas perdedoras, y la hoja Anexo 1 (el export del SAT no trae precios unitarios por concepto).

---
*Generado por Claude (Cowork) — 12 de junio de 2026. Validado con: maestro ADJ_DIRECTA 2026 de Acajete; 65 pólizas y 308 CFDIs de marzo 2026 de Vicente Guerrero.*

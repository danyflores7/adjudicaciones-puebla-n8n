# Proyecto 2: Automaticé el expediente de adjudicación municipal que ningún contador quiere armar

## El flujo que nadie quiere hacer

Trabajo cerca del proceso contable de municipios pequeños del Estado de Puebla. Cada compra que hace un ayuntamiento (papelería, mantenimiento, servicios) tiene que terminar en un **"expediente de adjudicación"**: ~40 documentos formales (requisición, oficio de suficiencia, dictamen, contrato, acta de fallo, etc.) que la Auditoría Superior del Estado (ASE) exige y revisa. Si el expediente está incompleto o tiene una inconsistencia, llega un **pliego de observación** y, en el peor caso, responsabilidad personal del funcionario.

Hoy ese expediente se arma **a mano**: el contador toma la factura (CFDI), la póliza de pago y los documentos fiscales del proveedor, y transcribe ~40 campos en un Excel maestro que genera los documentos. Es el trabajo más tedioso, repetitivo y propenso a error de toda la tesorería — y se hace decenas de veces al mes. En 2024 la ASE Puebla emitió **1,426 pliegos de observación**; la causa #1 son expedientes incompletos.

## Qué construí

Un sistema de **4 flujos en n8n (Docker local)** que automatiza el ciclo completo, de documentos fuente a expediente listo, con validación legal e IA:

- **v1 — Cruce CFDI ↔ Pólizas:** subes el export de facturas del SAT (.xlsx) + las pólizas de pago (.pdf) y cruza cada pago con su factura por UUID. Aplica **9 validadores antifraude** que busca la ASE: CFDI cancelado, pago antes de la factura, fraccionamiento de compras (Art. 16), monto fuera de umbral de adjudicación directa, aritmética del CFDI, etc.
- **v2 — Llenado del Excel maestro:** rellena automáticamente la hoja que dispara los ~40 documentos del expediente, **preservando las macros (VBA) del archivo** — el reto técnico más difícil, resuelto editando el XML interno sin romper el proyecto VBA.
- **v3 — IA + verificación legal:** además del llenado, **genera la "necesidad" y "justificación" de cada compra con IA (DeepSeek)** a partir del concepto real de la factura, y **verifica el RFC del proveedor contra la lista 69-B del SAT** (empresas factureras / EFOS) descargándola en vivo.
- **v4 — Padrón de proveedores automático:** subes las Constancias de Situación Fiscal y opiniones de cumplimiento 32-D en PDF y genera un Excel con 28 columnas (domicilio fiscal, RFC, CURP, actividad, estatus SAT, resultado 32-D) **sin OCR** — las CSF traen texto embebido — usando IA solo para re-espaciar los textos que el PDF del SAT pega.

Cada flujo entrega su resultado descargable (Excel o ZIP de expedientes) y todos son **fail-soft**: si la API de IA o el SAT no responden, el flujo termina igual y lo reporta en un archivo de alertas.

## Por qué lo hice

Porque el costo de equivocarse no es solo tiempo, es dinero público y responsabilidad legal. Y porque es exactamente "el flujo que nadie quiere hacer": transcripción ciega de datos que **ya existen** en otros documentos, bajo presión de auditoría.

## Cuánto tiempo ahorra (estimación conservadora)

| Tarea | Manual | Automatizado |
|---|---|---|
| Armar 1 expediente (captura + redacción + validación) | 30–45 min | < 1 min |
| Alta de 1 proveedor en el padrón (28 campos) | 15–20 min | segundos |
| Lote de 30 expedientes al mes | ~18 h | minutos |

Solo en captura de expedientes, **≈ 15–18 horas al mes**; más el padrón y, sobre todo, la **detección automática de riesgos** que antes nadie revisaba uno por uno.

## Resultados concretos (probado con datos reales)

Lo validé de punta a punta en n8n con documentos reales de dos municipios poblanos (308 CFDIs y 65 pólizas de marzo 2026):

- **55 de 65 pólizas con alertas detectadas automáticamente**, incluyendo pagos registrados *antes* de la emisión de la factura y un proveedor con compras fraccionadas por $134,553 en un mes.
- Expediente .xlsm generado con la hoja maestra llena y **las macros intactas** (39 hojas recalculadas).
- Justificación legal redactada por IA a partir del concepto real ("Se requiere la adquisición de cajas de cartón para el área de archivo del municipio…").
- Padrón de proveedor extraído completo de la CSF + opinión 32-D POSITIVA cruzada por RFC.

## Qué lo hace único

- No es un reporte: **construye el entregable legal completo** (40 documentos) que va directo a la auditoría.
- Resuelve un problema técnico real: **editar un .xlsm con macros sin destruirlas**, algo que las librerías comunes rompen.
- Combina **IA generativa** (redacción de justificaciones) con **validación contra fuentes oficiales** (lista 69-B del SAT) y reglas legales parametrizadas (umbrales 2026 de la Ley de Egresos de Puebla, configurables por año).
- Multi-municipio y multi-versión: cada capacidad es un flujo independiente que se puede activar según el caso.
- Pensado para la realidad de las PYMES de gobierno: corre en un Docker ligero, sin ERP caro, y degrada con gracia si una API falla.

## Stack

n8n (Docker local) · nodos Code en JavaScript puro (parseo de PDF, cruce, edición de ZIP/XLSM con zlib) · DeepSeek API (redacción y normalización de texto) · lista 69-B del SAT (HTTP) · formularios n8n como interfaz.

## Enlaces

- Repositorio con los 4 workflows (JSON importables) + documentación técnica: **https://github.com/danyflores7/adjudicaciones-puebla-n8n**
- Documentación del flujo v1 y guía de los v2–v4 incluida en el repo.

---

*Proyecto desarrollado por Daniel Flores Rojas para el Reto AI Academy de Platzi — "Automatiza el flujo que nadie quiere hacer". Construido con apoyo de Claude (Cowork), que diseñó, programó y probó los flujos de punta a punta en n8n.*

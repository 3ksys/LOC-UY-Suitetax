# Bitácora de aplicación — Transacción (Servidor), unidades 5-6

Cambios del **Grupo A aprobados por Tekiio el 2026-09-08** (TRS-A2 y TRS-A7), aplicados ese mismo día sobre `L598 -Transacción (Servidor)_REF.js`. A diferencia de las unidades 1-4, estos **sí alteran comportamiento** y por eso requirieron aprobación previa. Se separó del [informe de análisis](2-transaccion-servidor.md) para que ese documento se lea rápido; acá no hay contenido nuevo ni recortado.

← [Informe de análisis](2-transaccion-servidor.md) · [Unidades 1-4 (refactor B/C/D)](2-transaccion-servidor-bitacora-unidades-1-4.md) · [Registro de aprobaciones](../registro-aprobaciones.md)

---

## 3.sexies Unidad 5 — TRS-A2: early return (aplicada 2026-09-08)

**Aprobación:** Tekiio, 2026-09-08, junto con TRS-A1 y TRS-A7. Es el primero de los tres que se aplica: no depende de nada y su validación es la más simple.

### Verificación previa — no se aplicó sobre la palabra de la propuesta

La propuesta afirmaba que el `afterSubmit` es un no-op para `salesorder`/`transferorder`. Se trazó el camino completo antes de tocar nada, porque si alguna escritura se hubiera pasado por alto **el early return la eliminaría en silencio** — y eso sería un cambio de comportamiento real, no formal.

| Paso del `afterSubmit` | Con `salesorder` / `transferorder` |
|---|---|
| `record.load()` | **corre** — ~10 GU |
| Bloque de manejo de líneas | salteado por su guard de tipo |
| Bloque del nro. de comprobante | salteado por su guard de tipo |
| `desaplicarYAplicarNC` | **no-op** — todo su cuerpo está dentro de `if (recType == "creditmemo")` |
| `objRecord.save()` | **corre** — ~20 GU, sin escribir nada |

Entre medio, dos `log.debug`. Confirmado: un `load`+`save` completo para dejar el registro igual.

**El llenado de sucursal vacía, que sí aplica a estos tipos, no se toca.** Ocurre en `beforeSubmit`, en un `setValue` que está *antes y por fuera* del guard de exclusión por tipo. Y el cierre de `beforeSubmit` solo tiene los dos borrados de retenciones, guardados por `vendorcredit` y resguardo.

### Lo aplicado

Un early return **antes del `load`**, que es donde empieza el costo. Los dos guards por tipo de más abajo **quedan a propósito**: ahora son redundantes, pero dicen lo mismo que el early return en vez de contradecirlo, y sostienen el comportamiento si alguna vez esta salida se mueve o se revierte.

Se agrega un `log.audit` con la rama tomada, por el mismo criterio que en STC-A1: allí un camino feliz silencioso fue justamente lo que oculta que el ahorro no se materializaba, hasta que se midió el governance.

### Lo que este cambio NO ahorra, y por qué hay que decirlo

El análisis original citaba, además del load+save, que *"el save re-dispara los UserEvents del registro"*. **Es falso** y quedó cerrado el 2026-09-08 (ver §7.4): quitar el save **no** elimina una segunda ejecución de otros scripts, porque esa segunda ejecución nunca ocurría.

El ahorro es el load+save en sí, que alcanza de sobra. Se anota porque **un beneficio inflado en la propuesta es un beneficio que la medición va a desmentir**, y perder credibilidad en la medición cuesta más que el beneficio que se gana citando de más.

### Criterio de caracterización

| Qué | Esperado |
|---|---|
| Log del `afterSubmit` | `TRS-A2 early-return recordType=salesorder id=<n> eventType=<create\|edit>` |
| APM, este script | `Usage Count = 0` y `Record Operations = 0` en ese guardado |
| El registro guardado | **idéntico** al de una orden guardada antes del cambio, incluida `custbody_l598_sucursal` |
| Ejecuciones por script en el Execution Log | **las mismas que antes** (una por script) — porque la cascada no existía. Si aparecieran menos, la premisa de §7.4 estaría mal y habría que reabrirla |

La última fila es el control que convierte a §7.4 en falsable: si el early return hiciera desaparecer ejecuciones de otros scripts, la conclusión de que no hay cascada quedaría refutada.

✔ **Sintaxis:** `node --check` OK.

## 3.septies Unidad 6 — TRS-A7: paginación de las 3 saved searches (aplicada 2026-09-08)

**Aprobación:** Tekiio, 2026-09-08. Aprobaron la paginación; **quedó sin responder** la otra mitad del pedido — si el volumen de 1.000 filas es alcanzable en la operación real. No bloquea, porque el resultado solo cambia por encima de ese volumen, pero define la **prioridad**: si nunca se llega, es robustez preventiva.

### Alcance verificado

De los **10** `getRange` del script, solo **3** truncan — las tres saved searches del `afterSubmit`. Los otros 7 usan `end: 1`: lookups de un resultado, sin riesgo.

| Saved search | Columnas | Qué alimenta |
|---|:--:|---|
| `customsearch_l598_articulos` | 3 | nombre y unidad de medida por línea de artículo |
| `customsearch_l598_timebill` | 4 | ídem para líneas de tiempo |
| `customsearch_l598_cod_impuestos` | 5 | indicador de facturación, cód. percepción, flags |

### Por qué NO se usaron los helpers de `utilities`

La propuesta decía reusar `utilities.searchSaved` / `searchSavedPro`, que efectivamente paginan. Al leerlos aparecieron tres costos que la propuesta no había previsto — y el tercero es el que decide:

| # | Costo | Impacto |
|:-:|---|---|
| 1 | `searchSavedPro` llama `armarArreglosSS()` sin condición: recorre **cada fila por cada columna** con un `getValue` | Mapeamos por índice de columna, así que ese array se descarta. Hasta **1.000 × 5 = 5.000 `getValue` tirados** por búsqueda — y peor justamente en el caso de volumen alto que TRS-A7 viene a cubrir |
| 2 | `searchSaved` emite 2 `log.audit` por llamada, uno con `JSON.stringify` del array de ids | Es el patrón que **TRS-B4 acaba de sacar** del camino caliente de este mismo script |
| 3 | Los dos capturan la excepción y la devuelven como `objRespuesta.error` | Este `afterSubmit` **no tiene `try/catch`**: hoy un fallo de búsqueda es un error no manejado y **ruidoso**. Adoptarlos sin chequear ese flag convertiría el fallo en **silencioso**, con líneas incompletas viajando al CFE. Es el mismo defecto que STC-A2 |

El punto 3 es el argumento, no el rendimiento: **chequear el flag implica escribir el guard de todos modos**, y entonces la reutilización deja de ahorrar código.

**Lo aplicado** es un loop de paginado local, `correrSavedSearchPaginada`, usado por las tres. Preserva la semántica de error actual, no agrega pasadas sobre el result set, y corta en la primera página incompleta — lo que evita la llamada extra que hace el paginado de `utilities` cuando el total es múltiplo exacto de 1.000.

**El costo asumido:** la lógica de paginado queda repetida una cuarta vez en el proyecto. Es el más barato de los cuatro, y está declarado en el comentario del helper para que se pueda discutir.

> ⚠️ **Esto se aparta de lo que la propuesta le dijo a Tekiio.** Conviene mencionárselo: lo aprobado fue *paginar*, y se paginó; lo que cambió es el mecanismo, por razones que no se conocían al escribir la propuesta.

### Dos hallazgos sobre `L598 - Utilities.js`

Salieron de leer los helpers y **no son de este script**: corresponden al análisis propio de Utilities.

1. **`operadorBusqueda()` hace `switch` sobre nombres en MAYÚSCULA** (`'ANYOF'`, `'IS'`) y **no tiene rama `default`**: el `var operator = ''` inicial se devuelve tal cual si no hay match. Pasarle `search.Operator.ANYOF` — que vale `'anyof'` — produce un operador vacío, el `createFilter` falla dentro del `try` del helper y queda como `error: true`. Es **el mismo desajuste de mayúsculas contra un enum de NetSuite que TRS-A4**. Verificado que los llamadores actuales del proyecto pasan las mayúsculas correctas, así que **no hay bug activo** — pero es una trampa esperando al próximo.
2. **`objRsponseFunction` se asigna sin declarar** en los dos helpers (`objRsponseFunction = new Object()`): es un **global implícito** en un módulo compartido por todos los scripts de la localización.

### Criterio de caracterización

Por debajo de 1.000 filas el output debe ser **idéntico**, y ese es el caso que se puede probar hoy: guardar una transacción normal y comparar las columnas de línea contra el baseline. El caso de >1.000 filas no es reproducible sin saber si el volumen existe — justamente la pregunta que quedó abierta.

✔ **Sintaxis:** `node --check` OK.


## TRS-A5 aplicado — 2026-10-30

- **Cambio (`c46af58`):** en `getNumberLiteral` del `_REF`, el `alert("La Cantidad debe ser un valor Numérico.")` (API de navegador, inexistente en el servidor) pasó a `log.error(proceso, ...)`. La función sigue devolviendo `"NO DISPONIBLE"`, igual que antes (el `ReferenceError` caía al catch y salía ese valor) y igual que en CRT-A6.
- **Aprobación:** Tekiio Producto (respuesta en el Tablero de la planilla de seguimiento: «SE PUEDE PROCEDER A APLICAR EL CAMBIO»). Fecha no registrada.
- **Verificación:** `tools/arnes-grupo-a.js`, sección TRS-A5. Con `'abc'`, `NaN` y `undefined` el retorno es idéntico y el log pasa de `alert is not defined` a `La Cantidad debe ser un valor Numérico.`; 7 números válidos dan la misma salida. **Sin probar en la cuenta.**
- **Subido a la cuenta:** archivo 15552 (`L598 -Transacción (Servidor)_REF.js`), de 84.665 a 84.882 bytes, igual al local.
- **TRS-A4 no se aplicó:** Producto pidió confirmar el contexto funcional antes de corregir; ver [registro](../registro-aprobaciones.md).

## TRS-D1 — 2026-11-26

- **Cambio (`efae94c`):** opción B de la [propuesta](../propuestas/TRS-D1-dueno-unico-tax-codes.md). `setearCodigoImpuestosLineas` pasa a `resolverCodigoImpuestosLineas`: mismo algoritmo (índice de taxdetails, propagación al encabezado `Group`, Discount desde la línea anterior ya resuelta, mismo try/catch), pero en lugar de `setSublistValue` devuelve un `Map` línea → `{taxCode, taxRate}`. El helper `leerCodigoImpuesto` lo usan las lecturas de `recolectarLineasDeSublistas` (`codImpuesto`, `objLine.TaxCode`) y de `escribirColumnasDeLineas` (`transCodImpuesto`) para `item`; las demás sublistas y las líneas sin resolver leen el valor guardado. `escribirMontoEscrito` corre antes y no lee la columna: sin cambios.
- **Aprobación:** Desarrollo (opción B) y Producto (Ezequiel Martínez), Tablero 2026-11-25, con la condición de mantener las 5 funcionalidades: columnas en `item`/`expense` con Group y Discount (las escribe `Seteo de Tax Codes`), toggle de NC, opciones de save, beforeSubmit de STC y las demás funciones del Servidor.
- **Validación:** `tools/arnes-grupo-a.js`, sección TRS-D1 (`afterSubmit` real, antes `efae94c~1`, después `efae94c`). 11 escenarios (ítems simples, grupo, Discount, línea sin td, guardado distinto del td, `time`/`itemcost`/`expense`, taxdetails vacío, salesorder, ingroup en línea 0, Discount en línea 0 con creditmemo, Discount tras Discount): la única diferencia es que desaparecen las escrituras de código/tasa; monto escrito, `ind_facturacion`, `cod_perc_ret_cred`, artículo, `nro_comprobante`, apply, opciones de save, logs y orden, idénticos.
- **Riesgos abiertos:** (a) si `Seteo de Tax Codes` no corrió o falló, la columna guardada puede quedar desactualizada (antes TRS la corregía); los cálculos de TRS usan igual el valor resuelto; (b) un `setSublistValue` que en NetSuite lanzaba (valor inválido o nulo) cortaba el resto de las líneas; en memoria no lanza. No reproducible en el simulador.
- **Pendiente:** subir a la cuenta y caracterizar con una factura con grupo y descuento. TRS-A1 queda como cambio aparte (monto escrito, `nro_comprobante` y toggle de NC por resolver; caso de prueba §4 de la propuesta).

## TRS-A1, paso 1: diagnóstico de solo lectura — 2026-11-26

- **Contexto:** la aprobación de Tekiio (2026-09-08) es el camino completo diagnóstico → medición APM → híbrido, igual que STC-A1. Con TRS-D1 aplicado (`efae94c`), TRS-A1 queda desbloqueado y arranca por el diagnóstico.
- **Cambio (`6e29d29`):** parámetro checkbox `custscript_l598_trs_diag_a1_ref` (constante `PARAM_DIAG_A1`; desvío de deploy, ver header). Apagado o inexistente: no corre nada. Marcado:
  - **beforeSubmit:** al final y dentro de try/catch, corre sobre `newRecord` la misma cadena del afterSubmit (monto escrito, resolución de códigos, recolección, 3 saved searches, cruces, columnas de línea). Las escrituras pasan por un envoltorio (`diagA1Registro`) que las anota sin aplicarlas. Log `DIAG-TRS-A1 beforeSubmit` (JSON, partido en `(i/n)` si supera 3900 caracteres).
  - **afterSubmit:** el mismo envoltorio en modo "escribe y anota"; log `DIAG-TRS-A1 afterSubmit` antes del save, con `nroComprobante`.
  - Se omite en DELETE y en salesorder/transferorder.
- **Formato:** `clave` (`tipo:id`, `nuevo` en CREATE), tranid, externalid, ts, contexto, total/subsidiary, cantidad de taxdetails y apply; `codigos` = `[línea, itemtype, ref, guardado, resuelto, tasa]`; `escrituras` = `[sublista|'body', línea, campo, valor]` en orden.
- **Costo con el parámetro marcado (estimado):** ~50 GU extra en beforeSubmit (65 GU con líneas time, ~30 GU en vendorbill). El afterSubmit no agrega governance.
- **Validación:** `tools/arnes-grupo-a.js`, sección TRS-A1 diagnóstico (antes `6e29d29~1`, después `6e29d29`), 7 escenarios × beforeSubmit/afterSubmit: con el parámetro apagado todo idéntico; marcado, escrituras, saves y orden idénticos, solo logs y búsquedas extra. El envoltorio cubre todos los métodos que usa la cadena (`getValue`, `setValue`, `getLineCount`, `getSublistValue`, `setSublistValue`).
- **Ruido conocido con el parámetro marcado:** la corrida en seco repite los log.error propios de la cadena (en CREATE con `ID Interno Transaccion : null`).
- **Pruebas a correr en la cuenta (parámetro marcado):**
  1. Disponibilidad de taxdetails en beforeSubmit: alta por UI, edición sin cambios, edición de cantidad/artículo y transformaciones, en invoice, creditmemo y cashsale.
  2. Pregunta 10 (monto escrito): descuento de cabecera, envío, total con 1 decimal; comparar `total` y monto entre BS y AS.
  3. Toggle de NC: creditmemo aplicada a una factura, alta y edición; ver si las aplicaciones quedan intactas.
  4. Caso 3K de grupo mixto (§4 de la propuesta TRS-D1): invoice con grupo de miembros con tax codes distintos.
- **Pendiente:** crear el parámetro en el Script record del `_REF`, subir el archivo y correr la matriz; después APM e híbrido.

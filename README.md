# Andina Retail · Proyecto final (freddy)

Réplica de la plataforma completa de Andina Retail a escala 1:1.000: Azure SQL + ADF + Databricks con Unity Catalog, con las 8 respuestas de negocio consultables en la capa `gold` más la extensión E1 (`rendimiento_tiendas`).

## Cómo se ejecuta

1. El pipeline maestro `pl_pede_andina_diario` recibe `fecha = 2026-11-23` y ejecuta `pl_pede_ingesta` (Azure SQL → `bronze/pedidos_ingesta/<fecha>/`).
2. La actividad de Databricks lanza el job `job-pede-andina-e4` (`e4_01_bronce.py` → `e4_02_plata.py` → `e4_03_oro.py`).
3. Clics y logs entran aparte por `e4_00_clics_logs_horario.py` desde el job horario `job-pede-andina-e4-horario` (en pausa).
4. Las respuestas se consultan en Databricks SQL, warehouse `21ab31c8b6dad82b`, sobre `pede_dev.gold`.

## Recursos usados

| Tipo | Nombre |
|---|---|
| Resource group | `rg-pede-freddy-dev-cus-001` |
| Storage | `stpedefreddydldevcus001` |
| Key Vault | `kv-pede-freddy-dev-001` |
| Azure SQL | `sql-pede-freddy-dev-cus-001` / `sqldb-andina-ventas-dev` |
| Data Factory | `adf-pede-freddy-dev-cus-001` |
| Databricks workspace | `dbw-pede-freddy-dev-cus-001` |
| Unity Catalog | `pede_dev` |
| Job diario | `job-pede-andina-e4` (`110690538663602`) |
| Job horario | `job-pede-andina-e4-horario` (`530709052823278`) |
| SQL Warehouse | `Serverless Starter Warehouse` (`21ab31c8b6dad82b`) |

Fuente de las 8 preguntas: `sesion-08/lab/notebooks/e4_03_oro.py:9`.

## ¿A qué servicio hacer las consultas?

Las respuestas están en **Azure Databricks → SQL Editor**, usando **Databricks SQL** sobre el catálogo de **Unity Catalog** `pede_dev`, esquema `gold`.

- Servicio: Azure Databricks (SQL Editor / Databricks SQL).
- Warehouse: `Serverless Starter Warehouse`.
- Warehouse ID: `21ab31c8b6dad82b`.
- Catálogo: `pede_dev`.
- Esquema de respuestas: `gold`.
- La base `sqldb-andina-ventas-dev` en Azure SQL solo guarda el origen transaccional 1:1.000 (5 tablas); **no** contiene las tablas de oro.

Desde la CLI:

```bash
source ~/pede-vars.sh
databricks statement-execution-v2 execute-statement 21ab31c8b6dad82b "<SQL>" -o json
```

O en el portal: **Databricks → SQL Editor → seleccionar `Serverless Starter Warehouse` → pegar la consulta → Run**.

---

## Resumen rápido

| # | Pregunta | Tabla de oro | Respuesta corta |
|---|---|---|---|
| 1 | ¿Cuánto vendimos? | `ventas_diarias` | E-commerce 1.425 pedidos / S/5.339.767,44; tiendas S/1.003.274,99 |
| 2 | ¿Cuánto vale cada cliente? | `clientes_valor` | 467 clientes con compra pagada; valor promedio S/11.434,19 |
| 3 | ¿Qué productos mueven el negocio? | `productos_rotacion` | Lidera Tablet Andina 33: S/179.826,28 |
| 4 | ¿Por qué la web no convierte? | `embudo_web` | 5,49% de conversión; solo 21,04% de carritos llegan a checkout |
| 5 | ¿Los pagos cuadran? | `conciliacion_pagos` | 1.425 cuadran, 0 desajustes; 137/140 facturas legibles |
| 6 | ¿El dólar nos comió el margen? | `ventas_importados_usd` | Margen US$339.952,49 (44,34%) |
| 7 | ¿A quién le escribimos? | `segmentos_campania` | 231 ofrecer, 216 mantener, 53 retener |
| 8 | ¿Qué dato entró, cuándo y quién puede verlo? | `auditoria_cargas` | 34 tablas auditadas; owner `silvahfreddy@gmail.com` |

---

## 1. ¿Cuánto vendimos?

**Tabla:** `pede_dev.gold.ventas_diarias`.

**Respuesta:** e-commerce 1.425 pedidos pagados por S/5.339.767,44 (web 838 / S/3.207.204,88; app 587 / S/2.132.562,56). Tiendas físicas 1.293 tickets por S/1.003.274,99. Total general: S/6.343.042,43.

```sql
SELECT canal, SUM(operaciones) AS operaciones, SUM(importe) AS importe
FROM pede_dev.gold.ventas_diarias
GROUP BY canal
ORDER BY importe DESC;
```

---

## 2. ¿Cuánto vale cada cliente?

**Tabla:** `pede_dev.gold.clientes_valor`.

**Respuesta:** 467 clientes tienen pedidos pagados. Suman S/5.339.767,44; valor promedio S/11.434,19; ticket promedio medio S/3.762,14. El cliente de mayor valor es el 437 (Tacna), con 12 pedidos y S/61.836,61.

```sql
SELECT COUNT(*) AS clientes,
       SUM(importe) AS importe_total,
       ROUND(AVG(importe), 2) AS valor_promedio,
       ROUND(AVG(ticket_promedio), 2) AS ticket_promedio_medio
FROM pede_dev.gold.clientes_valor;

SELECT customer_id, ciudad, pedidos, importe, ticket_promedio
FROM pede_dev.gold.clientes_valor
ORDER BY importe DESC
LIMIT 5;
```

---

## 3. ¿Qué productos mueven el negocio?

**Tabla:** `pede_dev.gold.productos_rotacion`.

**Respuesta:** lidera `Tablet Andina 33` con 37 unidades, S/179.826,28, 69 vistas semanales y 18 adiciones al carrito. El top 5 está dominado por Tecnología.

```sql
SELECT product_id, producto, categoria, unidades, importe, vistas_semana, carritos_semana
FROM pede_dev.gold.productos_rotacion
ORDER BY importe DESC
LIMIT 5;
```

---

## 4. ¿Por qué la web no convierte?

**Tabla:** `pede_dev.gold.embudo_web`.

**Respuesta:** 6.071 sesiones → 2.424 búsquedas → 1.583 carritos → 333 checkouts. Conversión total 5,49%. El cuello está entre carrito y checkout: solo 21,04% de los carritos llegan a checkout. Por dispositivo: web 5,56%, app 5,36%.

```sql
SELECT SUM(sesiones) AS sesiones,
       SUM(con_busqueda) AS busquedas,
       SUM(con_carrito) AS carritos,
       SUM(con_checkout) AS checkouts,
       ROUND(100 * SUM(con_checkout) / SUM(sesiones), 2) AS conversion_pct,
       ROUND(100 * SUM(con_checkout) / NULLIF(SUM(con_carrito), 0), 2) AS checkout_por_carrito_pct
FROM pede_dev.gold.embudo_web;

SELECT device,
       SUM(sesiones) AS sesiones,
       SUM(con_busqueda) AS busquedas,
       SUM(con_carrito) AS carritos,
       SUM(con_checkout) AS checkouts,
       ROUND(100 * SUM(con_checkout) / SUM(sesiones), 2) AS conversion_pct
FROM pede_dev.gold.embudo_web
GROUP BY device
ORDER BY sesiones DESC;
```

---

## 5. ¿Los pagos cuadran?

**Tabla:** `pede_dev.gold.conciliacion_pagos`.

**Respuesta:** 1.425 pedidos cuadran, 0 tienen desajuste de pago o factura. Hay 69 cancelados y 6 pendientes (75 sin pago). Se cruzaron 137 facturas legibles de 140; 3 quedaron ilegibles y no se pueden cruzar.

```sql
SELECT situacion, COUNT(*) AS pedidos
FROM pede_dev.gold.conciliacion_pagos
GROUP BY situacion
ORDER BY pedidos DESC;

SELECT legible, COUNT(*) AS facturas
FROM pede_dev.silver.facturas
GROUP BY legible;
```

---

## 6. ¿El dólar nos comió el margen?

**Tabla:** `pede_dev.gold.ventas_importados_usd`.

**Respuesta:** no: en 31 días de importados, S/2.889.872,31 se convirtieron en US$766.700,21; costo US$426.747,72; margen US$339.952,49 (44,34%). Tipo de cambio entre 3,7494 y 3,7790. En 11 días se usó el último TC publicado.

```sql
SELECT COUNT(*) AS dias,
       MIN(tipo_cambio) AS tc_min,
       MAX(tipo_cambio) AS tc_max,
       SUM(CASE WHEN tc_publicado_ese_dia THEN 0 ELSE 1 END) AS dias_tc_arrastrado,
       SUM(importe_pen) AS importe_pen,
       SUM(importe_usd) AS importe_usd,
       SUM(costo_usd) AS costo_usd,
       SUM(margen_usd) AS margen_usd,
       ROUND(100 * SUM(margen_usd) / NULLIF(SUM(importe_usd), 0), 2) AS margen_pct
FROM pede_dev.gold.ventas_importados_usd;
```

---

## 7. ¿A quién le escribimos en la próxima campaña?

**Tabla:** `pede_dev.gold.segmentos_campania`.

**Respuesta:** 500 clientes con puntaje: 231 `ofrecer`, 216 `mantener`, 53 `retener`. Categorías sugeridas: Hogar 183, Tecnología 161, Electro 156.

```sql
SELECT segmento, COUNT(*) AS clientes
FROM pede_dev.gold.segmentos_campania
GROUP BY segmento
ORDER BY clientes DESC;

SELECT categoria_sugerida, COUNT(*) AS clientes, ROUND(AVG(prob_compra), 3) AS prob_media
FROM pede_dev.gold.segmentos_campania
GROUP BY categoria_sugerida
ORDER BY clientes DESC;
```

---

## 8. ¿Qué dato entró, cuándo y quién puede verlo?

**Tabla:** `pede_dev.gold.auditoria_cargas`.

**Respuesta:** 34 tablas auditadas: 15 de bronce (192.600 filas), 12 de plata (188.626) y 7 de oro (3.032, sin contar la propia auditoría). Últimas escrituras el `2026-11-23T23:34Z`, con `fecha_proceso = 2026-11-23`. El dueño del esquema `gold` es `silvahfreddy@gmail.com`; `SHOW GRANTS` devuelve 0 filas, es decir, acceso por propiedad de Unity Catalog sin grants explícitos.

> Observación: la guía menciona 11 tablas de plata, pero hay 12 porque `ventas_tienda` es necesaria para responder la pregunta 1. Ningún control se vio afectado.

```sql
SELECT zona, COUNT(*) AS tablas, SUM(filas) AS filas
FROM pede_dev.gold.auditoria_cargas
GROUP BY zona
ORDER BY zona;

SELECT zona, tabla, filas, ultima_escritura, ultima_operacion, fecha_proceso
FROM pede_dev.gold.auditoria_cargas
ORDER BY ultima_escritura DESC
LIMIT 10;

SHOW GRANTS ON SCHEMA pede_dev.gold;
DESCRIBE SCHEMA EXTENDED pede_dev.gold;
```

---

## Validación de la corrida

- Pipeline: `pl_pede_andina_diario`, run `5e88507f-b61a-4454-a28e-52a46f30516e`, estado `Succeeded`, fecha `2026-11-23`.
- Controles clave: 1.425 pedidos pagados; S/5.339.767,44 e-commerce; S/1.003.274,99 tiendas; 75 sin pago; 0 desajustes; 137 facturas cruzadas; 333 sesiones con checkout; 500 clientes segmentados.
- Clics en bronce: 35.043. Eventos únicos en plata: 34.530. Logs: 146.282.

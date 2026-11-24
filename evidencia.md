# Evidencia · Proyecto final Andina Retail

**Alumno:** Freddy Silva Hurtado  
**Fecha:** 2026-11-23  
**Repo:** `pf-andina-freddy`

## 1 · Azure Data Factory

| Métrica | Esperado | Obtenido |
|---|---|---|
| `pl_pede_ingesta` | Succeeded | Succeeded, `runId 686b835e-b9d3-44d9-87f3-de13cc8d1418` |
| Iteraciones del ForEach | 5 | 5 |
| Parámetro `fecha` | `yyyy-MM-dd` | `2026-11-23` |
| `pl_pede_andina_diario` | Succeeded | Succeeded, `runId 5e88507f-b61a-4454-a28e-52a46f30516e` |
| Duración del pipeline maestro | — | `683913 ms` |
| Trigger `tg_pede_ingesta_0130` | Stopped | Stopped, inicio `2026-11-24T01:30:00` (SA Pacific Standard Time) |

Capturas: `capturas/s07-image.png`, `capturas/s07-image-1.png`, `capturas/s07-image-2.png`.

## 2 · Databricks

| Dato | Valor |
|---|---|
| Job diario | `job-pede-andina-e4` (`110690538663602`) |
| Tareas | `e4_01_bronce.py` → `e4_02_plata.py` → `e4_03_oro.py` |
| Run maestro | `5e88507f-b61a-4454-a28e-52a46f30516e`, Succeeded |
| Job horario | `job-pede-andina-e4-horario` (`530709052823278`), pausado |
| Catálogo | `pede_dev` |
| Tablas | 15 bronce, 12 plata, 8 oro (incluye `auditoria_cargas`) |

Capturas: `capturas/s06-image-5.png`, `capturas/s06-image.png`.

## 3 · Tablas de oro consultadas

Las 8 preguntas, sus respuestas y la SQL usada están en `README.md`. Consultas ejecutadas en Databricks SQL, warehouse `Serverless Starter Warehouse` (`21ab31c8b6dad82b`).

| Control | Esperado | Obtenido |
|---|---|---|
| Pedidos pagados e-commerce | 1.425 | 1.425 |
| Importe e-commerce pagado | 5.339.767,44 | 5.339.767,44 |
| Importe tiendas físicas | 1.003.274,99 | 1.003.274,99 |
| Pedidos sin pago | 75 (69 cancelados + 6 pendientes) | 75 (69 cancelados + 6 pendientes) |
| Facturas legibles | 137 de 140 | 137 de 140 |
| Sesiones con checkout | 333 | 333 |
| Eventos únicos | 34.530 de 35.043 | 34.530 de 35.043 |
| Desajustes de pago/factura | 0 | 0 |

## 4 · Secretos

`adf/linkedservices-ls_pede_sql_freddy.json` usa `"type": "AzureKeyVaultSecret"` y el nombre del secreto `sqladminpede-password`; no contiene su valor. El scope de Databricks se documenta en `scope.json` con los identificadores anonimizados con prefijo `111`.

## 5 · Costo

Consulta `ActualCost` de Azure Cost Management sobre `rg-pede-freddy-dev-cus-001`, periodo `MonthToDate 2026-11`, ejecutada el 2026-11-23. Total: **USD 7,796173**.

| Categoría | Costo USD |
|---|---:|
| Azure Databricks | 7,791969 |
| Storage | 0,002270 |
| NAT Gateway | 0,001877 |
| Key Vault | 0,000057 |
| Bandwidth | 0,000000 |

Evidencia: `capturas/costo-rg.svg` y respuesta cruda `capturas/costo-rg.json`.

## 6 · Extensión E1 · Novena tabla de oro

Pregunta nueva: **¿Qué tiendas físicas concentran la facturación?** Tabla: `pede_dev.gold.rendimiento_tiendas`, creada desde `pede_dev.gold.ventas_diarias` (fuentes existentes 2 y 8). Código en `notebooks/e4_03_oro.py`, sección 10.

| Métrica | Obtenido |
|---|---:|
| Tiendas auditadas | 38 |
| Operaciones | 1.293 |
| Importe total | 1.003.274,99 |
| Participación total | 100,00% |

Top 5 por importe:

| # | Tienda | Ciudad | Operaciones | Importe | Ticket promedio | Participación |
|---|---|---|---:|---:|---:|---:|
| 1 | Andina Jesús María | Lima | 44 | 39.578,24 | 899,51 | 3,94% |
| 2 | Andina Comas | Lima | 39 | 35.458,72 | 909,20 | 3,53% |
| 3 | Andina La Molina | Lima | 41 | 35.369,08 | 862,66 | 3,53% |
| 4 | Andina San Isidro | Lima | 44 | 34.915,93 | 793,54 | 3,48% |
| 5 | Andina Surco | Lima | 41 | 33.827,95 | 825,07 | 3,37% |

Consulta de verificación ejecutada en Databricks SQL: `SELECT COUNT(*), SUM(operaciones), SUM(importe), ROUND(SUM(participacion_pct),2) FROM pede_dev.gold.rendimiento_tiendas` → `38 / 1.293 / 1.003.274,99 / 100,00`.

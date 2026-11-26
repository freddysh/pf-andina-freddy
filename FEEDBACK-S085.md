# Feedback · Proyecto Final Andina Retail

**Estudiante:** Freddy Silva Hurtado
**Usuario de GitHub:** `freddysh`
**Repo:** freddysh/pf-andina-freddy
**Extensión:** E1
**Nota final:** **90 / 100**

| Criterio | Puntaje | Máximo |
|---|---|---|
| Repo y entrega | 10 | 10 |
| Ingesta con ADF | 15 | 15 |
| Orquestación observable | 12 | 15 |
| Bronce, plata, oro (UC) | 15 | 15 |
| Números de control | 13 | 15 |
| Seguridad y secretos | 5 | 10 |
| Extensión propia | 15 | 15 |
| Decisiones y defensa | 5 | 5 |
| **TOTAL** | **90** | **100** |

---

## Lo que hiciste bien

Freddy, la E1 pasó de pendiente a implementada (`gold.rendimiento_tiendas`): buen cierre. Además el maestro tiene user properties y annotations, todo está parametrizado, el trigger está Stopped, los 7 números cuadran y la captura de costo está en SVG.

- **Ingesta con ADF:** completa y parametrizada.
- **Orquestación:** maestro con user properties y annotations, trigger 01:30 Lima.
- **Bronce, plata, oro:** 15 / 12 / 8, con la idempotencia del bronce y el job en Succeeded.
- **Números de control:** los 7 cuadran en tu evidencia.
- **Seguridad:** contraseña por Key Vault (`sqladminpede-password`), secret scope `kv-freddy` documentado y cero secretos.
- **Extensión propia:** E1 `rendimiento_tiendas` implementada en `e4_03_oro.py`: una novena tabla que responde qué tiendas concentran la facturación.
- **Decisiones:** 8 decisiones en 10 líneas, con la anonimización de `scope.json` declarada por iniciativa propia.

---

## Para llevarlo al siguiente nivel

- **Capturas:** las que hay se llaman s06/s07 y parecen de sesiones anteriores. Suma al menos una de la Etapa 4.
- **Orquestación:** falta la captura del Monitor con las user properties. Y como hay dos triggers declarados, aclara cuál es el que manda.
- **Números de control:** están transcritos en la evidencia; falta la captura que los respalde.
- **Seguridad:** en el README aparece «owner» suelto, sin decir qué identidad tiene qué permiso ni sobre qué recurso. La idea es mostrar privilegio mínimo.
  Un ejemplo de cómo se documenta (con tus propios recursos):

  | Identidad | Permiso | Alcance |
  |---|---|---|
  | Data Factory | Storage Blob Data Contributor | solo la cuenta de storage |
  | Data Factory | Contributor | solo el workspace de Databricks |
  | Data Factory | access policy `get` de secretos | solo el Key Vault |
  | Access connector | Storage Blob Data Contributor | solo la cuenta de storage |

  Y una línea que lo cierra: «Ninguna identidad tiene Owner ni permisos sobre otros recursos del resource group.»

---

## Mensaje final

Cumples toda la entrega, Freddy. Suma una captura de la Etapa 4, la tabla de roles y una línea sobre por qué hay dos triggers, y queda completo.

---

## Rúbrica aplicada

| # | Criterio | Pts | Qué se evalúa |
|---|---|---|---|
| 1 | Repo y entrega | 10 | Repo con docente invitado; README con nombres reales de recursos; `adf/`, `notebooks/`, `evidencia.md`, `DECISIONES.md`; captura de costo |
| 2 | Ingesta con ADF | 15 | `Lookup → ForEach → Copy + Append`; datasets SQL/CSV parametrizados; linked service del SQL parametrizado; `bronze/pedidos_ingesta/<fecha>/` con 5 tablas |
| 3 | Orquestación observable | 15 | Maestro `SetVar → Execute → Databricks Job → SetVar`; trigger 01:30 Lima con motivo; Monitor en Succeeded con user properties; annotations |
| 4 | Bronce, plata, oro (UC) | 15 | 15 bronce, 11 plata, 8 oro en `pede_dev`; notebooks en el repo; encadenados en el job diario con run Succeeded |
| 5 | Números de control | 15 | 1.425 pagados · 5.339.767,44 · 1.003.274,99 · 75 sin pago · 137/140 facturas · 333 checkout · 34.530 de 35.043 eventos |
| 6 | Seguridad y secretos | 10 | Contraseña solo en KV; LS con referencia; secret scope por KV; MSI con roles mínimos; ningún secreto en commits |
| 7 | Extensión propia | 15 | Funciona, código en el repo y prueba concreta en `evidencia.md` |
| 8 | Decisiones y defensa | 5 | Decisiones propias documentadas en `DECISIONES.md` |

---

*Revisión de proyecto final · P.E. Data Engineer · Azure (DSRP)*

# Plan de Migración de Códigos de Reglas P1 (`RIPLEY-D0302`)

**Fecha:** 2026-12-01  
**Hallazgo:** `RIPLEY-D0302` (`auditoria_1`, `S3`)  
**Alcance:** Unificación definitiva de códigos `0xXXXXh` entre `ripley` (`p1_catalog.py` / `_p1_catalog_v2.py`) y `gaff` (`gaff.core.rules`).

---

## 1. Diagnóstico Verificado en Código

- **`gaff.core.rules.CODIGOS_CANONICOS`:** 176 reglas canónicas V2 (`CATALOGO_VERSION = "2.0.0"`).
- **`ripley.core.p1_catalog.REGLAS_CANONICAS_V2`:** 176 reglas (100 % idénticas a `CODIGOS_CANONICOS`, diff vacío).
- **`MAPA_RENUMERACION_V2` (`_p1_catalog_v2.py`):** 168 mapeos V1 → V2 (100 % idénticos a `gaff.core.rules.MAPA_RENUMERACION`).
- **Remanentes V1 en `ripley`:**
  1. `P1_RULES_CATALOG` contiene **180 entradas** (las 176 canónicas V2 + **4 códigos V1 heredados**):
     - `0x0000h` → `0x0001h`
     - `0x0035h` → `0x301Dh`
     - `0x0036h` → `0x301Eh`
     - `0x0037h` → `0x010Eh`
  2. Fallbacks por defecto a `"0x0000h"` en:
     - `src/ripley/core/style_compliance.py:31`
     - `src/ripley/core/lsp_server.py:22`
  3. Duplicación estática de `_p1_catalog_v2.py` respecto a `gaff.core.rules` (sin verificación automática de deriva entre ambos repositorios).

---

## 2. Etapas de Migración

### Etapa 1 — Reemplazo de fallbacks y emisores internos V1 → V2
1. Cambiar `"0x0000h"` por `"0x0001h"` en `style_compliance.py:31` y `lsp_server.py:22`.
2. Verificar con `rg -n "0x0000h|0x0035h|0x0036h|0x0037h" src/ tests/` que ningún auditor AST, plugin ni test unitario emita códigos V1 directamente.
3. Si alguna suite docente externa pasa códigos V1 por CLI/config (`--excluir`, `ripley-check`), resolverlos mediante `MAPA_RENUMERACION_V2.get(cod, cod)` con `DeprecationWarning` antes de consultar el catálogo.

### Etapa 2 — Deprecación controlada de los 4 alias V1 en `P1_RULES_CATALOG`
1. Extraer `0x0000h`, `0x0035h`, `0x0036h`, `0x0037h` fuera del diccionario principal `P1_RULES_CATALOG` hacia un diccionario explícito `ALIAS_LEGADOS_V1` (o resolver vía `MAPA_RENUMERACION_V2` en el lookup de `p1_rules.py` y `student_extra.py`).
2. Garantizar que `len(P1_RULES_CATALOG) == len(REGLAS_CANONICAS_V2) == 176` y que `ripley rules list` / `ripley-check` solo listen códigos canónicos V2.

### Etapa 3 — Eliminación de deriva `ripley` ↔ `gaff`
1. Evaluar una de dos opciones excluyentes:
   - **Opción A (recomendada si `gaff` es dependencia obligatoria de `ripley`):** consumir `CATALOGO_REGLAS` y `MAPA_RENUMERACION` directamente desde `gaff.core.rules`, eliminando `_p1_catalog_v2.py` y conservando en `ripley` solo los textos/metadatos pedagógicos extendidos si difieren.
   - **Opción B (si `ripley` debe funcionar sin `gaff` instalado):** mantener `_p1_catalog_v2.py` generado por script desde `gaff.core.rules` y agregar un test de paridad en CI (`p1-tools` / `ripley`) que falle si `CODIGOS_CANONICOS != set(REGLAS_CANONICAS_V2)` o `MAPA_RENUMERACION != MAPA_RENUMERACION_V2`.

### Etapa 4 — Retiro definitivo de alias V1
1. Anunciar ventana de deprecación (1 cohorte / release menor) para entradas `0x0000h`, `0x0035h`, `0x0036h`, `0x0037h`.
2. Eliminar `ALIAS_LEGADOS_V1` en el siguiente release mayor.

---

## 3. Criterios de Aceptación
- `set(P1_RULES_CATALOG.keys()) == gaff.core.rules.CODIGOS_CANONICOS` (176/176, 0 códigos V1 sueltos).
- `rg -n "0x0000h|0x0035h|0x0036h|0x0037h" src/ripley/` sin hits fuera de `MAPA_RENUMERACION_V2`.
- Suite `pytest` completa de `ripley` en verde.

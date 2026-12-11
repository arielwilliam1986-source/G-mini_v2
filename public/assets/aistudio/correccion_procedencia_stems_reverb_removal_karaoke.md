# CORRECCIÓN DOCUMENTAL — PROCEDENCIA DE STEMS EN REVERB REMOVAL Y KARAOKE

**Proyecto:** `SDV-SDI_SGM`  
**Complementa y corrige:** §2 de [aclaracion_alcance_fase1_fase2_modelos_MVSEP.md](./aclaracion_alcance_fase1_fase2_modelos_MVSEP.md) *(se conservan íntegros `modelos_MVSEP_d3a21fa0.md` y `aclaracion_alcance_fase1_fase2_modelos_MVSEP.md` sin modificarlos)*  
**Referencias normativas consultadas:** `Proyecto SDV-SDI_SGM — Estado y continuidad.txt` (§3 y §4), antecedentes auditados de `SDV-SDI_SGM` (`orquestador_maestro.py`, `MANIFEST_SEP_SDV-SDI.json`, `manifest_genio.json`, `ORCHESTRATOR_SPEC.md`, `SOURCE_AUDIT.md`) y metadatos/documentación públicos de MVSEP (`/en/full_api`, `/api/app/algorithms` y `/api/app/demo` para `sep_type=22` y `sep_type=49`)  
**Estado experimental:** `C7: NOT_EXECUTED`  
**Alcance:** Exclusivamente documental — resuelve la colisión histórica sobre las señales `A, B, C, D, E` separando las ejecuciones de **Reverb Removal** y **Karaoke**. No repite el inventario de modelos MVSEP, no modifica la matriz general de candidatos, no altera las Investigaciones 1–6 ni cambia las fórmulas aprobadas.  
**Etiquetas epistémicas:** `DOCUMENTED_FACT` · `THEORETICAL_DEDUCTION` · `UNKNOWN`

---

## 1. Separación de ejecuciones (Grupo R vs. Grupo K)

En documentos previos (`Estado y continuidad.txt` §3 y `aclaracion_alcance_fase1_fase2_modelos_MVSEP.md` §2.1) coexistían bajo un mismo conjunto simbólico (`A, B, C, D, E`) salidas procedentes de dos tipos de ejecución distintos. Se documentan ambos grupos como **ejecuciones independientes**:

### 1.1 Grupo R — Reverb Removal

| Símbolo | Salida (protocolo original) |
|---|---|
| `A` | `Restored` |
| `B` | `Instrum` |
| `D_R` | `NoReverb` |

- **Fórmulas originales intactas:**
  $$SDV_1 = M - B$$
  $$SDV_2 = M - A + D_R$$
- **Relación instrumental asociada a `SDV_2`:**
  $$I = A - D_R$$

### 1.2 Grupo K — Karaoke

| Símbolo | Salida (protocolo original) |
|---|---|
| `C` | `Back vocals` |
| `D_K` | `Lead vocals` |
| `E` | `Full vocals` |

- **Fórmulas originales intactas:**
  $$SDI_1 = M - E$$
  $$SDI_2 = M - C - D_K$$

### 1.3 Distinción explícita entre `D_R` y `D_K`

Los subíndices **`R`** y **`K`** son **aclaraciones documentales** introducidas exclusivamente para distinguir **dos archivos diferentes identificados anteriormente con la misma letra `D`**:
- **`D_R`** designa la salida `NoReverb` (voz seca sin reverberación ni instrumental) generada por una ejecución de **Reverb Removal** (Grupo R), utilizada en `SDV_2 = M − A + D_R` y en la estimación instrumental `I = A − D_R`.
- **`D_K`** designa la salida `Lead vocals` generada por una ejecución de **Karaoke** (Grupo K), utilizada en `SDI_2 = M − C − D_K` junto con `C` (`Back vocals`).

La adopción de los subíndices `D_R` y `D_K` **no modifica ni sustituye** las fórmulas ni el protocolo original; únicamente evita atribuir a `Reverb Removal` los stems propios de `Karaoke` o tratar ambos archivos `D` como si fueran la misma señal.

---

## 2. Reglas de procedencia obligatorias

1. **`A`, `B` y `D_R`** pertenecen exclusivamente al **Grupo R — Reverb Removal**.
2. **`C`, `D_K` y `E`** pertenecen exclusivamente al **Grupo K — Karaoke**.
3. **`D_R` y `D_K` no son el mismo archivo ni tienen la misma procedencia.**
4. **No combinar señales de ejecuciones distintas** sin respetar de forma explícita las fórmulas correspondientes a cada grupo.
5. **No contar `A` y `D_R` como estimaciones instrumentales independientes:** en `SDV_2`, la estimación instrumental se obtiene únicamente mediante la relación algebraica `I = A − D_R`.
6. **No convertir los resultados especiales (`SDV_1`, `SDV_2`, `SDI_1`, `SDI_2`) en entradas binarias convencionales** de los consensos sin justificar previamente su compatibilidad (`target_scope`, estado de reverberación/coros y ausencia de duplicación algebraica).

---

## 3. Verificación del protocolo y contraste con MVSEP

### 3.1 Contraste con `Estado y continuidad.txt` y antecedentes de `SDV-SDI_SGM` (`DOCUMENTED_FACT`)

- **Lo que establece `Estado y continuidad.txt` §3:** Conserva exactamente las cuatro expresiones `SDV1 = M − B`, `SDV2 = M − A + D`, `SDI1 = M − E` y `SDI2 = M − C − D`, junto con las advertencias de que *«D no debe confundirse con A ni suponerse que M = A − D»* y de no generalizar `D ≈ A − B`, además de la Regla §4.8 (*no sumar el agregado C a sus propios subcomponentes*). Sin embargo, en §3 dichas letras quedaron redactadas bajo el encabezado general de *Reverb Removal* describiendo `C` como `reverberación/otros`, `D` como `voz seca, sin instrumental y sin reverberación` y `E` como `voces`.
- **Antecedentes en código y manifiestos (`SDV-SDI_SGM`):** `orquestador_maestro.py` (ll. 48–62) heredó la lectura de etiquetas `_[A]`, `_[C]`, `_[D]` dentro de una carpeta única de *Reverb Removal* para calcular `SDV2` y `SDI2`; por el contrario, `MANIFEST_SEP_SDV-SDI.json` y `manifest_genio.json` ya registraban familias separadas de **Karaoke** (`MVSEP_Karaoke`, `MDX-B_Karaoke`) y **DeReverb** (`Sucial`, `anvuew`), y las auditorías de Fase 1B (`SOURCE_AUDIT.md`, `ORCHESTRATOR_SPEC.md`) confirmaron **0 coincidencias** reales de etiquetas `[A]..[E]` en los manifiestos entregados.

### 3.2 Correspondencia con la interfaz y catálogo actual de MVSEP (`DOCUMENTED_FACT`)

Conservando íntegras las denominaciones históricas del protocolo (`Restored`, `Instrum`, `NoReverb`, `Back vocals`, `Lead vocals`, `Full vocals`), la correspondencia verificada en metadatos públicos de `mvsep.com` (`output_variants` y opciones vigentes) es:

| Grupo / Algoritmo MVSEP | Denominación histórica en protocolo | Correspondencia actual en interfaz/API MVSEP | Condición / observación verificada |
|---|---|---|---|
| **Grupo R — `Reverb Removal (noreverb)`** (`sep_type=22`) | `A`: `Restored` | `Restored` (clave `restored`) | Emitido en variantes Roformer `model_type` `5, 6, 7, 9` **solo** cuando `add_opt2="0"` (*Extract vocals*). |
| **Grupo R — `Reverb Removal (noreverb)`** (`sep_type=22`) | `B`: `Instrum` | `Instrum` (clave `instrum`) | Emitido junto con `Restored` cuando `add_opt2="0"` (*Extract vocals*). |
| **Grupo R — `Reverb Removal (noreverb)`** (`sep_type=22`) | `D_R`: `NoReverb` | `Noreverb` (clave `noreverb` en `model_type` `5, 6, 7`) / **`No reverb (dry)`** (clave `dry` en `model_type="9"`) | Aparece tanto con **`add_opt2="0"`** (*Extract vocals*) en las variantes documentadas `model_type` `5, 6, 7, 9` —donde permite obtener **`A` (`Restored`) y `D_R` dentro de una misma ejecución** junto con `B` (`Instrum`), `Reverb`/`Other` y `Vocals` (`UNKNOWN` para `model_type` `1, 2, 3, 4`)— como con **`add_opt2="1"`** (*Use as is*), configuración en la que `sep_type=22` emite únicamente el par de reverberación (`Noreverb`/`No reverb (dry)` y `Reverb`/`Other`), sin `A` ni `B`. No debe asumirse `add_opt2="1"` como única vía para obtener `D_R`. |
| **Grupo K — `MVSep Karaoke (lead/back vocals)`** (`sep_type=49`) | `C`: `Back vocals` | `Back vocals` (clave `vocals-back`) | Presente con `add_opt2="1"` (*Extract vocals first*) en las variantes documentadas, y con `add_opt2="0"` en `model_type` `6, 8`. |
| **Grupo K — `MVSep Karaoke (lead/back vocals)`** (`sep_type=49`) | `D_K`: `Lead vocals` | `Lead vocals` (clave `vocals-lead`) | Emitido en todas las variantes de `sep_type=49`. |
| **Grupo K — `MVSep Karaoke (lead/back vocals)`** (`sep_type=49`) | `E`: `Full vocals` | `Full vocals` (clave `vocals-full`) | Emitido **únicamente** cuando `add_opt2="1"` (*Extract vocals first*), junto con `Instrumental only` (`instrum-only`) y `Back vocals + instrumental` (`back-instrum`). |

### 3.3 Aspectos explícitamente señalados como `UNKNOWN`

- **`UNKNOWN` (origen histórico de la mezcla `[A]..[E]`):** No consta en los documentos del repositorio qué ejecución o flujo histórico exacto generó originalmente la asociación conjunta de `C`/`D`/`E` bajo el epígrafe de Reverb Removal en `Estado y continuidad.txt` §3 ni el nombre literal de archivos reales con etiquetas `[A]..[E]` (ya consignado como `UNKNOWN` en `SOURCE_AUDIT.md` y `ORCHESTRATOR_SPEC.md`).
- **`UNKNOWN` (identidad numérica exacta de `Full vocals` frente a `C + D_K`):** No se ha verificado experimentalmente si en `sep_type=49` (`add_opt2="1"`) la salida `Full vocals` (`E`) coincide muestra a muestra con `Back vocals + Lead vocals` (`C + D_K`) o presenta diferencias del pre-extractor vocal.
- **`UNKNOWN` (equivalencia exacta frente al residuo `Reverb` de `sep_type=22`):** No se asume ni se inventa equivalencia entre el stem `Reverb` de `sep_type=22` y el stem `C` (`Back vocals`) de `sep_type=49`.

### 3.4 Distinción documental de identificadores MVSEP (`id`, `render_id`, `sep_type`, `algorithm_id`)

Según verificación directa sobre `/en/full_api`, `/api/app/algorithms` y `/api/app/demo?algorithm_id=...` (`DOCUMENTED_FACT`), estos cuatro campos **no son equivalentes ni intercambiables entre sí**:

| Campo | Rol documental verificado en MVSEP | `Reverb Removal (noreverb)` | `MVSep Karaoke (lead/back vocals)` |
|---|---|---|---|
| `id` | Clave primaria interna del registro en `/api/app/algorithms`. | `23` | `48` |
| `render_id` | Identificador público de tipo de separación (*«Separation type value (ID)»* en `/en/full_api`). | `22` | `49` |
| `sep_type` | Parámetro de creación en API (`/en/full_api`); toma el valor correspondiente a **`render_id`** (no a `id`). | `22` | `49` |
| `algorithm_id` *(query `/api/app/demo`)* | Parámetro GET de `/api/app/demo?algorithm_id=...`. Documentado literalmente en `/en/full_api`: *«Values match `render_id` from the GET SEPARATION TYPES endpoint»*. | **`22`** (`?algorithm_id=22` → *Reverb Removal*; en cambio `?algorithm_id=23` devuelve *MDX B*) | **`49`** (`?algorithm_id=49` → *MVSep Karaoke*; en cambio `?algorithm_id=48` devuelve *MelBand Roformer*) |
| `algorithm_id` *(anidado en `/api/app/algorithms`)* | Clave foránea interna dentro de `algorithm_fields[]` / `price_rules[]` / `translations[]`; apunta a la clave primaria **`id`** (no a `render_id`). | `23` | `48` |

- **Regla de no extrapolación (`UNKNOWN`):** Fuera de `/en/full_api`, `/api/app/algorithms` y `/api/app/demo?algorithm_id=...`, cualquier otro parámetro interno o endpoint no documentado que utilice `algorithm_id` permanece como **`UNKNOWN`** y no debe asumirse equivalente.

---

## 4. Compatibilidad operativa de `A` y `D_R` en `Reverb Removal` (`sep_type=22`)

Las fórmulas originales se conservan literalmente sin modificación ni sustitución:

$$SDV_2 = M - A + D_R, \qquad I = A - D_R$$

Su aplicación operativa queda **condicionada a la disponibilidad y compatibilidad real** de las señales de entrada `A` (`Restored`) y `D_R` (`NoReverb` / `No reverb (dry)`). No se infiere compatibilidad ni validez numérica únicamente porque ambas procedan de `sep_type=22`.

### 4.1 Verificación sobre ejecución, `add_opt2` y concurrencia de salidas

1. **¿Pueden obtenerse `A` y `D_R` en una misma ejecución y configuración?**
   - **`DOCUMENTED_FACT`:** En los metadatos públicos de MVSEP (`/api/app/algorithms`, `/api/app/demo?algorithm_id=22` y `/api/separation/get` para demos públicas), `Reverb Removal (noreverb)` (`sep_type=22`) expone `add_opt2` (*Preprocess* / `extract_type`) con dos opciones:
     - **`add_opt2="0"` (`Extract vocals (needed for Mel/BS Roformer)`):** en `output_variants` y demos públicas verificadas de las variantes **`model_type` `5` (*Sucial v2*), `6` (*DeReverb room*), `7` (*DeReverb stereo*) y `9` (*MVSep Team 2026.07*)**, **una misma ejecución** genera simultáneamente 5 archivos: `Vocals`, `Instrum` (`B`), `Noreverb`/`Dry` (`D_R`), `Reverb`/`Other` y **`Restored` (`A`)**.
     - **`add_opt2="1"` (`Use as is`, valor por defecto):** en todas las variantes documentadas (`model_type` `0, 2, 3, 5, 6, 7, 8, 9`), **solo emite 2 archivos** (`Noreverb`/`Dry` y `Reverb`/`Other`), **sin** generar `Restored` (`A`), `Instrum` (`B`) ni `Vocals`.
   - **`UNKNOWN`:** En `output_variants` de `sep_type=22` no figuran registros derivados con `add_opt2="0"` para las variantes Roformer **`model_type` `1, 2, 3, 4`**; por tanto, su conjunto exacto de salidas en `add_opt2="0"` permanece **`UNKNOWN`** sin ejecución real.
2. **¿Requieren configuraciones distintas de `add_opt2`?**
   - **`DOCUMENTED_FACT`:** Para obtener conjuntamente `A` y `D_R` en una sola corrida **no** se usan configuraciones distintas de `add_opt2`, sino obligatoriamente **`add_opt2="0"`** en las variantes que emiten el bloque de 5 salidas (`5, 6, 7, 9`). Por el contrario, **`add_opt2="1"` nunca produce `A`**; combinar un `D_R` obtenido con `add_opt2="1"` junto con un `A` obtenido con `add_opt2="0"` implica **configuraciones o preprocesamientos distintos cuya compatibilidad no está garantizada**.
3. **¿Requieren ejecuciones independientes?**
   - **`DOCUMENTED_FACT` + `THEORETICAL_DEDUCTION`:** Dentro de una corrida con `add_opt2="0"` (variantes verificadas `5, 6, 7, 9`), `A` y `D_R` proceden de la **misma ejecución** de `sep_type=22` (aunque el servidor ejecute internamente un preproceso vocal previo no especificado en detalle). Si en cambio `D_R` se obtiene mediante `add_opt2="1"` (por ejemplo sobre una pista vocal separada aparte) y `A` procede de otra corrida, entonces sí constituyen **ejecuciones independientes** cuya coherencia mutua **no está garantizada** (`UNKNOWN`).

### 4.2 Condiciones requeridas para considerar compatibles `A` y `D_R` (`THEORETICAL_DEDUCTION` + `DOCUMENTED_FACT`)

Para que $I = A - D_R$ y $SDV_2 = M - A + D_R$ sean operativamente consistentes sobre un mismo caso de prueba, deben coincidir simultáneamente las siguientes condiciones (condiciones necesarias de consistencia documental, **no** prueba experimental):
1. **Mezcla de origen ($M$) idéntica:** mismo archivo original sin ediciones intermedias, misma frecuencia de muestreo (`SR`), igual número exacto de muestras, geometría estéreo L/R conservada sin *downmix* mono y sin cambios de ganancia, normalización o polaridad (`Estado y continuidad.txt` §4.1–§4.6).
2. **Mismo algoritmo y variante (`sep_type=22` y mismo `model_type`):** no cruzar `A` de un `model_type` con `D_R` de otro `model_type`.
3. **Misma configuración y preproceso (`add_opt2` homogéneo):** proceder preferentemente de la **misma ejecución con `add_opt2="0"`**; si existieran flujos separados, debería constar identidad exacta del extractor vocal previo, alineación temporal por canal y escala idéntica.
4. **Alineación estéreo independiente L/R y fidelidad de cabecera:** verificar igual duración, `SR`, ausencia de desplazamiento temporal entre `A`, `D_R` y `M`, y mantener la advertencia vigente de `Estado y continuidad.txt` §3 (*no confundir `D_R` con `A`, no asumir `M = A − D_R`, ni generalizar `D_R ≈ A − B`*).

### 4.3 Aspectos que permanecen `UNKNOWN` (compatibilidad no validada)

- **`UNKNOWN` (definición matemática exacta de `Restored (A)` en MVSEP):** MVSEP no publica en su documentación ni en `/api/app/algorithms` el cálculo interno exacto con el que construye `Restored` (por ejemplo, si equivale exactamente a `Instrum + Noreverb`, si aplica reescalado/limitación, recorte, *resampling* interno o suma ponderada con la mezcla original).
- **`UNKNOWN` (identidad numérica real de $I = A - D_R$):** Sin ejecutar modelos ni medir audio real, **no puede demostrarse** que `A − D_R` cancele limpiamente la componente vocal seca `D_R` ni que reproduzca fielmente el instrumental sin residuos de fase o desajuste de ganancia.
- **`UNKNOWN` (comportamiento en variantes `model_type` `1, 2, 3, 4` con `add_opt2="0"` y en audio real con `headroom` > `0 dBFS`):** No consta en metadatos públicos si emiten idéntico conjunto de 5 stems o si cambian profundidad de bits/escala respecto a `M`.
- **Estado de validación:** La compatibilidad operativa de `A` y `D_R` **no se declara validada experimentalmente** (`C7: NOT_EXECUTED`).

---

## 5. Límites de autorización y cumplimiento

- **Documentos anteriores conservados:** `modelos_MVSEP_d3a21fa0.md` y `aclaracion_alcance_fase1_fase2_modelos_MVSEP.md` permanecen intactos; este documento consolida la corrección documental sobre `Reverb Removal` y `Karaoke`.
- **Prohibiciones respetadas:** No se ejecutaron modelos MVSEP, no se descargó ni procesó audio, no se modificó código ni motores, no se alteraron las Investigaciones 1–6 ni `Estado y continuidad.txt`, no se reabrieron decisiones aprobadas y no se declaró `C7` ejecutado.
- **Estado experimental:** **`C7: NOT_EXECUTED`**.


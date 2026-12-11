# COMPLEMENTO CORRECTIVO — BLOQUE 1/2
## Depuración de modelos MVSEP individuales gratuitos para SDV-SDI_SGM

**Estado experimental:** `C7: NOT_EXECUTED`  
**Alcance:** Exclusivamente documental (revisión y depuración del informe previo *modelos MVSEP.md*, sin ejecutar modelos, sin procesar audio, sin pruebas auditivas y sin modificar repositorios, motores ni las Investigaciones 1–6).  
**Etiquetas epistémicas:** `DOCUMENTED_FACT` · `INFERENCE` · `RECOMMENDATION` · `UNKNOWN`

---

## 0. Correcciones estructurales respecto al informe anterior

1. **Retiro de `"Core-4"`:** `DOCUMENTED_FACT` — `"Core-4"` no existe como categoría, configuración ni arquitectura en MVSEP; se retira completamente de las recomendaciones.
2. **Eliminación total de Ensembles:** Se descartan **todos** los algoritmos Ensemble (`sep_type=26`, `28`, `30`), incluidas las opciones `26:5` y `26:10` admitidas previamente y sus salidas intermedias/`max_fft`/`min_fft`. Además, `https://mvsep.com/en/plans` indica acceso a Ensembles en el plan `Premium` y multiplier ≥ 2.
3. **Eliminación total de variantes *Fullness*:** Se excluyen todas las variantes y salidas *Fullness* (`Level 1`, `Level 2`, `Level 3`, *High Fullness*, *Max Fullness*, *Fullness Duality*), incluidas variantes que en el informe previo se habían sugerido para consensos adaptativos/híbridos.
4. **Corrección de formatos gratuitos reales (`DOCUMENTED_FACT`, `https://mvsep.com/en/plans` y `https://mvsep.com/en`):**
   - **Cuenta gratuita sin registro (*Unregistered Free*):** Únicamente `output_format=0` (**MP3 320 kbps**). Incompatible con preservación sin pérdidas de `SDV-SDI_SGM`.
   - **Cuenta gratuita registrada (*Registered Free*):** Habilita **`output_format=1` (`WAV 16-bit`)** y **`output_format=2` (`FLAC 16-bit`)** (además de MP3 y M4A). Límites globales documentados: **50 separaciones/día, 1 trabajo concurrente, máx. 10 min, máx. 100 MB, acceso API limitado**.
   - **Excluidos por requerir pago (`[Premium only]`):** **`output_format=4` (`WAV 32-bit float`)** y **`output_format=5` (`FLAC 24-bit`)**.
5. **Corrección sobre `K`:** Se retiran las tablas de `K` universales por consenso y toda regla de paridad impar obligatoria; se conservan exclusivamente los mínimos documentados de **Investigación 6** (`H2`: mínimo 4 estimaciones por rama; `H3`: mínimo 3 bajo las condiciones establecidas), sin extrapolarlos a los demás consensos.

---

## 1. Inventario depurado de modelos individuales gratuitos (no Demucs / no MDX23C / no SCNet / no Fullness)

> **Fuente verificada:** `https://mvsep.com/api/app/algorithms`, `https://mvsep.com/en/plans`, `https://mvsep.com/credits`, `https://mvsep.com/en/news` y `https://mvsep.com/en/full_api`.  
> **Nota de acceso:** Ningún algoritmo listado abajo garantiza acceso sin pérdidas *sin registro*; el uso sin pérdidas (`WAV 16-bit` o `FLAC 16-bit`) exige al menos cuenta **Registered Free** (`DOCUMENTED_FACT`).

### 1.1 Modelos principales de separación Vocal / Instrumental

1. **`BS Roformer (vocals, instrumental)`** (`id=39`, `sep_type=40`, `price_coefficient=1`)
   - **Variantes estándar gratuitas confirmadas en catálogo (`add_opt1`, sin `price_rules` restrictivos):**
     - `3`: `ver. 2024.02`
     - `4`: `viperx edition`
     - `5`: `ver 2024.04`
     - `29`: `ver 2024.08`
     - `81`: `ver 2025.07` *(default)*
   - **Variante de acceso condicionado / restricción diaria (`add_opt1="171"`, `124 bands`):**
     - En `/api/app/algorithms` (`updated_at: 2026-11-19`) registra `price_rules` con **`free_daily: 5`** (`multiplier=1.0`); sin embargo, la noticia oficial del `2026-10-15` declaraba que estaba *«temporarily available only to paid users»*. **Disponibilidad gratuita plena: `UNKNOWN / CONDICIONADA A CUOTA (máx. 5/día si la regla sigue vigente)`**. Solo con `add_opt3="0"` (`Standard`).
   - **Variantes `142` (`unwa BS Roformer HyperACE v2 instrum`) y `143` (`unwa BS Roformer HyperACE v2 vocals`):**
     - Sin `price_rules` restrictivos en catálogo (`price=1`) y sin etiqueta *Fullness* en su nombre (`DOCUMENTED_FACT`), aunque sus métricas muestran sesgo elevado de plenitud en su rama objetivo (`Instrum fullness 37.95` en `142`). Por precaución ante la regla anti-Fullness, no deben tratarse como equivalentes neutrales sin verificación (`UNKNOWN` si su entrenamiento equivale funcionalmente a *high fullness*).
   - **Opciones obligatorias:** `add_opt2="2"` (`Overlap 50%`, gratuito). `add_opt2="8"` (`87.5%`) es **de pago** (`free_daily: 0`, `2.0x`). `add_opt3="0"` (`Standard`; **prohibido `"1"`** porque genera *Level 1/2/3 Fullness*).
   - **Stems y uso:** `vocals` y `other` (instrumental). Sirve para **ambas ramas (SDI y SDV)**.
   - **Formatos / SR / Estéreo:** `WAV 16-bit` / `FLAC 16-bit` (Registered Free). `allow_resample=1`. Procesamiento estéreo estándar sin modo `Per-Channel` expuesto (`UNKNOWN` comportamiento L/R interno).

2. **`MelBand Roformer (vocals, instrumental)`** (`id=47`, `sep_type=48`, `price_coefficient=1`)
   - **Variantes estándar gratuitas confirmadas (sin *Fullness* y sin `price_rules` restrictivos):**
     - `0`: `Kimberley Jensen edition`
     - `1`: `ver 2024.08`
     - `2`: `Bas Curtiz edition`
     - `4`: `ver 2024.10` *(default)*
   - **Opciones obligatorias:** `add_opt2="2"` (`Overlap 50%`, gratuito). `add_opt2="8"` (`87.5%`) es **de pago** (`free_daily: 0`, `1.5x`).
   - **Stems y uso:** `vocals` y `other` (instrumental). Sirve para **ambas ramas (SDI y SDV)**.
   - **Formatos / SR / Estéreo:** `WAV 16-bit` / `FLAC 16-bit` (Registered Free). `allow_resample=1`. Sin modo `Per-Channel` documentado (`UNKNOWN` acoplamiento interno L/R).
   - **Advertencia:** Las variantes `3, 5, 6, 7, 8, 9, 10, 11, 12` quedan **DESCARTADAS** (todas documentadas en MVSEP como *Fullness / Max Fullness*).

3. **`BS PolarFormer (vocals, instrumental)`** (`id=121`, `sep_type=123`, `price_coefficient=1`)
   - **Variante limpia sin salidas Fullness (`add_opt1="158"`, `BS PolarFormer 62 bands`):**
     - Sin `price_rules` restrictivos (`overlap="2"` 50% gratuito; `overlap="8"` es **de pago**, `free_daily: 0`, `1.5x`).
     - `output_variants` verificado: emite únicamente `vocals` y `other` (sin stems *Fullness*).
   - **Variante `add_opt1="163"` (`BS PolarFormer 124 bands`, default):**
     - Sin `price_rules` restrictivos y con `overlap` fijo al 50% (`overlap=8` oculto).
     - **Alerta de exclusión anti-Fullness:** `output_variants` (`n=289`) y `outputs` confirman que `163` emite **siempre 4 stems**: `vocals`, `instrumental`, **`vocals-fullness-level-1`** e **`instrumental-fullness-level-1`**, sin selector para desactivar estos dos últimos. Por la Regla §2.3, sus salidas `fullness-level-1` están **prohibidas**; incluso respecto a sus salidas estándar, queda **`UNKNOWN`** si la red compartida fue co-entrenada con sesgo *Fullness*, por lo que `158` (`62 bands`) es la única variante de `BS PolarFormer` totalmente libre de la rama *Fullness* documentada.
   - **Stems y uso:** `vocals` y `other`/`instrumental`. Sirve para **ambas ramas (SDI y SDV)**.
   - **Formatos / SR / Estéreo:** `WAV 16-bit` / `FLAC 16-bit` (Registered Free). `allow_resample=1`. Sin modo `Per-Channel` documentado (`UNKNOWN` comportamiento interno L/R).

4. **`Sub Roformer (vocals, instrumental)`** (`id=143`, `sep_type=146`, `price_coefficient=1`)
   - **Variante admitida gratuita:** `add_opt1="189"` (`Sub Roformer`, default). Sin `price_rules` restrictivos; aparece en `https://mvsep.com/credits` como modelo estándar `Multiplier=1`. *(La variante `190`, `Sub Roformer high fullness by becruily`, queda **DESCARTADA**).*
   - **Stems y uso:** `vocals` y `instrum` (`Instrumental`). Sirve para **ambas ramas (SDI y SDV)**.
   - **Formatos / SR / Estéreo:** `WAV 16-bit` / `FLAC 16-bit` (Registered Free). `allow_resample=1`. Sin selector de overlap ni modo `Per-Channel` documentado (`UNKNOWN` comportamiento L/R interno).

5. **`MVSep Multichannel BS (vocals, instrumental)`** (`id=42`, `sep_type=43`, `price_coefficient=1`)
   - **Variantes gratuitas admitidas (sin `price_rules` restrictivos):**
     - `add_opt1="0"`: `BS Roformer` *(default)*
     - `add_opt1="2"`: `MelBand Roformer`
     - `add_opt1="3"`: `MelBand Roformer XL`
     - *(Descartadas: `add_opt1="1"` `MDX23C` por familia prohibida; `add_opt1="4"` `BS Roformer 124 bands` por `free_daily: 0`, solo pago).*
   - **Opciones estéreo documentadas (`add_opt2`, Processing Mode):**
     - `0`: **`Per-Channel`** (procesa cada canal individualmente).
     - `1`: **`Stereo Pairs`** *(default)* (procesa en pares estéreo).
   - **Stems y uso:** `vocals` y `other` (instrumental). Sirve para **ambas ramas (SDI y SDV)**.
   - **Formatos / SR:** `WAV 16-bit` / `FLAC 16-bit` (Registered Free). Aunque `allow_resample=1` en JSON, la descripción y noticia oficial declaran explícitamente que devuelve el mismo número de canales y el **mismo Sample Rate** que el archivo enviado (`DOCUMENTED_FACT`, sin verificar en ejecución real si aplica exactamente al plan Free en API).

6. **`BS Roformer Multi (vocals, bass, drums, guitar, piano, other)`** (`id=61`, `sep_type=63`, `price_coefficient=1`)
   - **Variante:** Única (modelo BS Roformer SW, sin sub-opciones). Figura en `https://mvsep.com/credits` con `Multiplier=1` y sin `price_rules` restrictivos (`Registered Free` confirmado en catálogo; sujeto a límite 100 MB / 10 min / 50 diarios).
   - **Stems y verificación de salida (Requisito 7.1):**
     - `output_stems` en catálogo declara 6 stems: `["vocals","bass","drums","guitar","piano","other"]`.
     - `outputs` en catálogo y una inspección de metadatos de demo oficial (`https://mvsep.com/api/app/demo?algorithm_id=63` -> `api/separation/get?hash=20261211024314-ddc5aaff1e-warp-sound.wav`) documentan **7 archivos**: `Bass`, `Drums`, `Other`, `Vocals`, `Guitar`, `Piano` e **`Instrum` (`_instrum.wav`)**.
     - **Límite epistémico crítico (`UNKNOWN`):** MVSEP **no documenta** cómo se calcula `_instrum.wav` (si es salida directa de la red, suma de `bass+drums+guitar+piano+other` o `Mix − Vocals`). Si fuese `Mix − Vocals` o suma derivada, contarlo junto con `Vocals` o los 5 stems violaría la regla de no duplicar salidas algebraicamente derivadas. Su uso como estimación instrumental independiente queda **`UNKNOWN / NO VERIFICADO`**.
   - **Uso:** `vocals` utilizable en **SDI**; uso instrumental en **SDV** condicionado a verificar origen real de `_instrum.wav`.
   - **Formatos / SR / Estéreo:** `WAV 16-bit` / `FLAC 16-bit`. `allow_resample=1`. Sin modo `Per-Channel` documentado (`UNKNOWN` L/R interno).

### 1.2 Modelos individuales auxiliares pertinentes (no vocal/instrumental binario general)

| Algoritmo MVSEP (`id` / `sep_type`) | Variantes gratuitas admitidas (sin MDX23C/SCNet/Fullness) | Disponibilidad gratuita | Stems y rol en `SDV-SDI_SGM` | Observaciones / Restricciones |
|---|---|---|---|---|
| **`MVSep Karaoke (lead/back vocals)`** (`48` / `49`, `price=1`) | `add_opt1` ∈ `{0,1,2,3}` (MelBand) y `{5,6,7}` (BS Roformer). *(Condicionada `8` BS 124b: `free_daily=5` + noticia paid -> `UNKNOWN`; excluidas `4` SCNet y `9` High Fullness)*. `add_opt2`: `0` (Use as is), `1` (Extract vocals first). | Confirmada en `{0..3, 5..7}` (Registered Free para WAV/FLAC 16-bit). | `vocals-lead`, `back-instrum`; y con `add_opt2="1"` añade `vocals-back`, `vocals-full`, `instrum-only`. | Útil como auxiliar en **SDI** (si se requiere desambiguar voz principal vs coros) o referencia en **SDV** (`instrum-only`), pero con `add_opt2="1"` ejecuta una pre-extracción vocal encadenada (`UNKNOWN` qué modelo exacto hace esa pre-extracción). |
| **`Reverb Removal (noreverb)`** (`23` / `22`, `price=1`) | `add_opt1` ∈ `{1,2,3,4,5,6,7,9}` (MelRoformer / BSRoformer). *(Excluidas `0` MDX-B y `8` MDX23C)*. `add_opt2`: `0` (Extract vocals), `1` (Use as is). | Confirmada (Registered Free para WAV/FLAC 16-bit). | `noreverb`/`dry`, `reverb` (y en `5` `extract_type=0` también `instrum`, `restored`, `vocals`). | Ya contemplado en `Estado y continuidad.txt` §3 (`SDV1/SDV2/SDI1/SDI2`). `DeReverb room (6)` documentado como modelo mono que procesa canales independientemente. |
| **`DeEffect vocals by gilliaan`** (`135` / `138`, `price=1`) | Única variante | Confirmada (Registered Free para WAV/FLAC 16-bit). | `vocals` (*Dry vocals*), `other`. | Especializado en voz seca sin reverb/delay/dobles. **No sustituye** a una guía vocal general de `SDI = M - vocal` porque remueve efectos que podrían pertenecer a la mezcla vocal original. |
| **`MVSep Crowd removal`** (`33` / `34`, `price=1`) | `add_opt1="0"` (Mel Roformer), `"2"` (BS Roformer). *(Excluidas `1,8,9` con MDX23C)*. | Confirmada (Registered Free para WAV/FLAC 16-bit). | `crowd`, `other`. | Solo aplicable como pre-estudio en grabaciones en vivo con público; no es estimador vocal/instrumental musical. |
| **`Clean Inverted Vocals`** (`137` / `140`, `price=1`) | `add_opt1="179"` (MelBand), `"180"` (BS Roformer) | Confirmada (Registered Free para WAV/FLAC 16-bit). | `vocals` (*Clean vocals*), `other`. | **Descartado como entrada primaria SDI**: limpia artefactos tras inversión de fase, alterando linealidad con `Mix`. |
# COMPLEMENTO CORRECTIVO — BLOQUE 2/2
## Tablas SDV/SDI, descartes, diversidad/redundancia, consensos e incertidumbres

---

## 2. Tabla de candidatos SDV (`SDV = Mix − estimación instrumental`)

*Requisito funcional:* Modelos individuales gratuitos que entregan una estimación instrumental (`other` o `instrum`) para restar de `Mix` (o actuar como guía instrumental de rama SDV).

| Candidato SDV (`sep_type` + variante) | Acceso gratuito confirmado | Stem entregado | Diversidad / Familia | Modo estéreo documentado | Estado y reserva técnica |
|---|---|---|---|---|---|
| **BS Roformer `81` (`ver 2025.07`)** (`sep_type=40`, `add_opt1="81"`, `overlap="2"`, `add_opt3="0"`) | Sí (Registered Free para WAV/FLAC 16-bit) | `other` (Instrumental) | BS Roformer 62 bandas (RoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** Referente estándar BS Roformer sin cuota especial. |
| **BS Roformer `3 / 4 / 5 / 29`** (`ver 2024.02`, `viperx`, `ver 2024.04`, `ver 2024.08`, `sep_type=40`, `overlap="2"`, `add_opt3="0"`) | Sí (Registered Free) | `other` (Instrumental) | BS Roformer 62 bandas (RoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido como alternativa** del mismo linaje BS Roformer (no combinar múltiples checkpoints del mismo árbol esperando independencia). |
| **MelBand Roformer `4` (`ver 2024.10`)** o **`0` (`Kimberley Jensen`) / `1` (`2024.08`) / `2` (`Bas Curtiz`)** (`sep_type=48`, `overlap="2"`) | Sí (Registered Free) | `other` (Instrumental) | MelBand Roformer (escala Mel, RoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** Aporta partición perceptual Mel frente a partición lineal BS. |
| **BS PolarFormer `158` (`62 bands`)** (`sep_type=123`, `add_opt1="158"`, `overlap="2"`) | Sí (Registered Free) | `other` (Instrumental) | BS PolarFormer (BS Roformer modificado con PoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** Única variante PolarFormer que no emite stems *Fullness*. |
| **Sub Roformer `189`** (`sep_type=146`, `add_opt1="189"`) | Sí (Registered Free) | `instrum` (Instrumental) | Subbanda tiempo-dominio + RoFormer residual | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** Diferente representación frontal (subbanda temporal). |
| **MVSep Multichannel BS `0` (`BS Roformer`) / `2` (`MelBand`) / `3` (`MelBand XL`)** (`sep_type=43`, **`add_opt2="0"` `Per-Channel`**) | Sí (Registered Free) | `other` (Instrumental) | BS Roformer / MelBand Roformer | **`Per-Channel` documentado** (y `Stereo Pairs` en `add_opt2="1"`) | **Admitido con valor crítico para auditoría `Per-Channel`**, recordando que `Per-Channel` no prueba pesos distintos L vs R (`UNKNOWN`) y posible solapamiento de arquitectura con los modelos estándar `40` y `48`. |
| **BS Roformer `171` (`124 bands`)** (`sep_type=40`, `add_opt1="171"`, `overlap="2"`, `add_opt3="0"`) | **Condicionado / `UNKNOWN`** (`free_daily: 5` en JSON vs noticia `paid users`) | `other` (Instrumental) | BS Roformer 124 bandas (RoPE) | Estéreo estándar | **En reserva por restricción de cuota:** no considerar de disponibilidad gratuita irrestricta mientras persista la cuota `5/día` o contradicción documental. |
| **BS PolarFormer `163` (`124 bands`)** (`sep_type=123`, `add_opt1="163"`) | Sí (Registered Free) | `instrumental` + `instrumental-fullness-level-1` | BS PolarFormer 124 bandas (PoPE) | Estéreo estándar | **Observado / Restringido:** emite obligatoriamente `fullness-level-1`; su inclusión solo con el stem estándar está condicionada a que `fullness-level-1` sea descartado y no implique sesgo incompatible (`UNKNOWN`). |
| **BS Roformer Multi (`sep_type=63`)** | Sí (Registered Free) | `instrum` + 5 stems instrumentales | BS Roformer SW (6 stems) | Estéreo estándar | **Condicionado / `UNKNOWN`:** existe archivo `Instrum` en demo, pero se desconoce si es cabeza independiente, suma de 5 stems o `Mix − Vocals`. |

---

## 3. Tabla de candidatos SDI (`SDI = Mix − estimación vocal`)

*Requisito funcional:* Modelos individuales gratuitos que entregan una estimación vocal (`vocals` o sub-stems vocales) para restar de `Mix` (o actuar como guía vocal de rama SDI).

| Candidato SDI (`sep_type` + variante) | Acceso gratuito confirmado | Stem entregado | Diversidad / Familia | Modo estéreo documentado | Estado y reserva técnica |
|---|---|---|---|---|---|
| **BS Roformer `81` (`ver 2025.07`)** (`sep_type=40`, `add_opt1="81"`, `overlap="2"`, `add_opt3="0"`) | Sí (Registered Free) | `vocals` | BS Roformer 62 bandas (RoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** |
| **BS Roformer `3 / 4 / 5 / 29`** (`sep_type=40`, `overlap="2"`, `add_opt3="0"`) | Sí (Registered Free) | `vocals` | BS Roformer 62 bandas (RoPE) | Estéreo estándar | **Admitido como alternativa** del mismo linaje (evitar redundancia intra-familia). |
| **MelBand Roformer `4` (`ver 2024.10`)** / `0 / 1 / 2` (`sep_type=48`, `overlap="2"`) | Sí (Registered Free) | `vocals` | MelBand Roformer (escala Mel, RoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** |
| **BS PolarFormer `158` (`62 bands`)** (`sep_type=123`, `add_opt1="158"`, `overlap="2"`) | Sí (Registered Free) | `vocals` | BS PolarFormer 62 bandas (PoPE) | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** Libre de salidas *Fullness*. |
| **Sub Roformer `189`** (`sep_type=146`, `add_opt1="189"`) | Sí (Registered Free) | `vocals` | Subbanda tiempo-dominio + RoFormer residual | Estéreo estándar (`UNKNOWN` L/R interno) | **Admitido.** |
| **MVSep Multichannel BS `0` (`BS Roformer`) / `2` (`MelBand`) / `3` (`MelBand XL`)** (`sep_type=43`, **`add_opt2="0"` `Per-Channel`**) | Sí (Registered Free) | `vocals` | BS Roformer / MelBand Roformer | **`Per-Channel` documentado** (`0`) / `Stereo Pairs` (`1`) | **Admitido** para evaluación y preservación estricta por canal (con las mismas reservas de parentesco y pesos L/R `UNKNOWN`). |
| **BS Roformer Multi (`sep_type=63`)** | Sí (Registered Free) | `vocals` | BS Roformer SW (entrenamiento multistem) | Estéreo estándar | **Admitido con reserva de parentesco:** comparte arquitectura BS Roformer, aunque entrenado conjuntamente en 6 stems (`vocals` directo sin duda de derivación). |
| **BS Roformer `171` (`124 bands`)** (`sep_type=40`, `add_opt1="171"`, `overlap="2"`, `add_opt3="0"`) | **Condicionado / `UNKNOWN`** (`free_daily: 5`) | `vocals` | BS Roformer 124 bandas (RoPE) | Estéreo estándar | **En reserva por cuota** (`free_daily: 5` y nota histórica de pago). |
| **BS PolarFormer `163` (`124 bands`)** (`sep_type=123`, `add_opt1="163"`) | Sí (Registered Free) | `vocals` + `vocals-fullness-level-1` | BS PolarFormer 124 bandas (PoPE) | Estéreo estándar | **Observado / Restringido:** incluye `fullness-level-1` por defecto (debe ignorarse dicha salida o preferir `158`). |
| **MVSep Karaoke (`49`, opts `0..3, 5..7`)** *(auxiliar)* | Sí (Registered Free) | `vocals-lead`, `vocals-back`, `vocals-full` (si `add_opt2=1`) | MelBand / BS Roformer Karaoke | Estéreo estándar | **Solo auxiliar** (útil únicamente si se analiza separación *lead/back*, no reemplaza extractor vocal binario estándar). |
| **Reverb Removal (`22`, opts Roformer `1..7,9`)** *(auxiliar)* | Sí (Registered Free) | `noreverb` / `dry`, `reverb` | MelRoformer / BSRoformer | Estéreo estándar (`DeReverb room 6` mono por canal) | **Solo protocolo Reverb (`SDV1/2`, `SDI1/2`)** de `Estado y continuidad.txt` §3. |

---

## 4. Modelos, variantes y opciones descartadas y motivo

| Elemento descartado (respecto al informe anterior o al catálogo) | Motivo exacto de descarte (Regla §2 / Proyecto) |
|---|---|
| **Todos los Ensembles (`sep_type=26`, `28`, `30`)**, incluyendo `26:5` (`Mel + BS`), `26:10` (`BS 124b + Sub`), intermedios y `max_fft`/`min_fft` | Regla §2.2 (exclusión total de Ensembles), Regla §2.1/§2.4 (`Plans`: Ensembles en plan `Premium` y multiplicadores 2x–6x) y presencia de Demucs/MDX23C/SCNet en `26:1..4,6,7`, `28` y `30`. |
| **Demucs, MDX23C y SCNet** (incluyendo `43:1`, `49:4`, `22:0,8`, `34:1,8,9`, `57:1`, `111:2`, `55:0,2`) | Exclusión obligatoria de familias prohibidas del proyecto (`SDV-SDI_SGM`). |
| **BS Roformer `85` (`unwa high instrum fullness`), `172` (`becruily high instrum fullness 124b`) y `171` con `add_opt3="1"` (`Level 1/2/3 Fullness`)** | Regla §2.3 (exclusión total de variantes y salidas *Fullness*); además `172` tiene cuota `free_daily: 5`. |
| **MelBand Roformer `3, 5, 6, 7, 8, 9, 10, 11, 12`** (`unwa Instrum v1/v1e/v1e+`, `big beta v5e`, `becruily instrum/vocals HF`, `becruily deux`, `gabox v7`, `gabox v10 flowers`) | Regla §2.3: todas documentadas en MVSEP (`/en/news` `2025-01-23` y `long_description`) como variantes orientadas a *Fullness / Max Fullness*. |
| **Sub Roformer `190`** (`Sub Roformer high fullness by becruily`) | Regla §2.3 (variante *High Fullness*). |
| **MVSep Karaoke `9`** (`BS Roformer 124 bands by becruily High Fullness`) | Regla §2.3 (variante *High Fullness*) y cuota `free_daily: 5`. |
| **BS PolarFormer `163`** (en sus salidas `vocals-fullness-level-1` / `instrumental-fullness-level-1`) | Regla §2.3 (exclusión explícita de *Fullness Level 1*). |
| **`Overlap = 8` (`87.5%`)** en BS Roformer (`40`), MelBand (`48`) y BS PolarFormer (`123`) | Regla §2.4 (`price_rules`: `free_daily: 0`, multiplicador `1.5x` o `2.0x` exclusivamente de pago). |
| **`MVSep Multichannel BS` variante `4` (`BS Roformer 124 bands`)** | Regla §2.4 (`price_rules`: `free_daily: 0`, exclusivo de pago). |
| **Formatos `output_format=4` (`WAV 32-bit`) y `5` (`FLAC 24-bit`)** | Regla §2.4 (`https://mvsep.com/en` y `/en/plans`: `[Premium only]`). |
| **Uso sin registro (`output_format=0` MP3 320k)** | Degradación con pérdida incompatible con `SDV-SDI_SGM` (solo `Registered Free` da WAV/FLAC 16-bit). |
| **Categoría `"Core-4"`** (y conteos fijos `K` de 4, 5, 6, 7 por consenso) | No existen en MVSEP ni en las investigaciones aprobadas; retirados según §2.5 y §5. |
| **BS Roformer `142` y `143` (`HyperACE v2`)** *(como candidatos estándar neutrales)* | Aunque no llevan el rótulo *Fullness*, exhiben perfiles marcados de plenitud por rama; quedan apartados de la base neutra salvo verificación específica. |
| **`Mega 53-stem Model` (`126`), `Phantom Centre` (`55`), `Clean Inverted Vocals` (`140`)** | `126`: arquitectura y ausencia de familias prohibidas `UNKNOWN`. `55`: acopla L/R por definición. `140`: re-síntesis post-inversión no lineal respecto a `Mix`. |

---

## 5. Análisis de diversidad, parentesco y redundancia (y límites de `K`)

1. **Parentesco arquitectónico real (no asumir independencia estadística):**
   - `INFERENCE`: Aunque `BS Roformer`, `MelBand Roformer`, `BS PolarFormer`, `Sub Roformer`, `BS Roformer Multi` y `MVSep Multichannel BS` tienen nombres distintos en MVSEP, **todos pertenecen a la gran familia Transformer/RoFormer de separación espectral/subbanda**.
   - `DOCUMENTED_FACT`: MVSEP describe explícitamente `BS PolarFormer` como *«based on a modified BS Roformer»* (cambia RoPE por embeddings polares PoPE), y `MVSep Multichannel BS` (`0, 2, 3`) declara usar modelos de vocales existentes (*BS Roformer*, *MelBand Roformer*, *MelBand Roformer XL*). `BS Roformer Multi` usa igualmente arquitectura BS Roformer (`SW`).
   - **Consecuencia:** Tener 4 candidatos de estas familias **no demuestra** ni garantiza cuatro estimaciones estadísticamente independientes (`INFERENCE`). Pueden compartir sesgos espectrales en transitorios, reverberación o formantes (`ρ` elevado), algo solo medible empíricamente sobre sus residuos reales (`PENDING_EXPERIMENTAL_VALIDATION`).
2. **Fuentes válidas de diversidad remanentes tras depuración:**
   - **Resolución y partición frecuencial:** `BS Roformer` (bandas lineales 62b) vs. `MelBand Roformer` (escala Mel perceptual) vs. `Sub Roformer` (subbanda en dominio temporal + RoFormer residual).
   - **Codificación contextual:** `RoPE` (BS/MelBand) vs. `PoPE` (`BS PolarFormer 158`).
   - **Objetivo de entrenamiento:** Dual binario (`vocals/instrum`) vs. multistem de 6 fuentes (`BS Roformer Multi`, solo seguro como estimador directo en `vocals`).
   - **Topología de canal:** `Stereo Pairs` vs. `Per-Channel` (`MVSep Multichannel BS 43`).
3. **Prohibición de redundancia algebraica:**
   - No contar simultáneamente `vocals` y `Mix − vocals` (ni `other`/`instrum` directo junto con `Mix − vocals`) como dos guías independientes.
   - En `BS Roformer Multi (63)`, mientras no se conozca cómo se calcula `_instrum.wav` (`UNKNOWN`), **no** debe usarse `_instrum.wav` junto con `vocals` ni junto con la suma de los 5 stems instrumentales en un mismo consenso.
   - No incluir múltiples versiones históricas del mismo árbol (ej. `BS Roformer 4 + 5 + 29 + 81` a la vez) esperando que aporten diversidad real.
4. **Reglas reales sobre `K` (Investigación 6):**
   - Se eliminan los `K` fijos propuestos anteriormente y la exigencia general de `K` impar.
   - Se mantienen exclusivamente los mínimos aprobados documentados en **Investigación 6**:
     - **`H2`:** mínimo de **4 estimaciones por rama**. *(Nota crítica tras depuración: en **SDI** se alcanzan 4 candidatos gratuitos estándar confirmados sin variantes Fullness ni cuota `free_daily=5` combinando por ejemplo `BS Roformer 81`, `MelBand Roformer 4`, `BS PolarFormer 158`, `Sub Roformer 189` — y opcionalmente `BS Roformer Multi` en `vocals` o `Multichannel BS Per-Channel`; en **SDV**, si se descarta `BS Roformer Multi _instrum` por ser `UNKNOWN` y `BS 171` por cuota `free_daily=5`, igualmente existen 4 candidatos estándar confirmados gratuitos: `BS Roformer 81`, `MelBand Roformer 4`, `BS PolarFormer 158` y `Sub Roformer 189`, más `Multichannel BS Per-Channel` cuya independencia frente a `BS/MelBand` está por verificar).*
     - **`H3`:** mínimo de **3 estimaciones** bajo las condiciones establecidas en Investigación 6.
   - **No extrapolación:** Fuera de las condiciones exactas de `H2` y `H3`, no se impone ni se extrapola un `K` universal a los seis consensos. (Únicamente permanece el hecho matemático probado en `CONSENSUS_VALIDATION.md` de `SDV-SDI_SGM` de que con `K = 2` media, mediana y `confidence_weighted_mean` son idénticas por álgebra, sin convertir eso en una regla universal de `K` impar ni de tamaño óptimo).

---

## 6. Procesamiento estéreo y compatibilidad documental con los seis consensos

### 6.1 Distinción estricta en el dominio estéreo (`DOCUMENTED_FACT` + `INFERENCE`)
- **`Per-Channel` (`MVSep Multichannel BS`, `add_opt2="0"`):** Procesa cada canal de entrada por separado a nivel de flujo de señal. **Sin embargo, esto NO demuestra que el modelo utilice pesos/parámetros distintos para L y R** (`UNKNOWN` si aplica los mismos pesos compartidos secuencialmente a cada canal).
- **`Stereo Pairs` (`add_opt2="1"`, default en `Multichannel BS` y comportamiento habitual de modelos estéreo):** Agrupa L y R conjuntamente para preservar imagen estéreo y pistas intercanales durante la inferencia neuronal.
- **Independencia de señales L/R vs. pesos del modelo en `SDV-SDI_SGM`:** El proyecto exige tratamiento L/R independiente sin downmix mono ni compartición de máscaras/pesos entre L y R dentro del motor `SDV-SDI_SGM`. Incluso si una guía proviene de un modelo estéreo, el motor local debe procesar L y R independientemente; y para verificar si la extracción MVSEP previa introduce acoplamiento L/R, `MVSep Multichannel BS` en `Per-Channel` (`add_opt2="0"`) es la única sonda gratuita explícita disponible en la plataforma.

### 6.2 Compatibilidad con los seis consensos (contrastando Investigaciones 1–6 sin modificarlas)

> **Alcance de verificación:** Las Investigaciones 1–6 aprobadas permanecen intactas. Donde el repositorio público consultado (`CONSENSUS_VALIDATION.md`, `REPORT.md`, `Estado y continuidad.txt`) no contiene el texto completo de `H1a`, `H1b`, `H2` y `H3` más allá de las condiciones explícitas comunicadas (`H2 ≥ 4 por rama`, `H3 ≥ 3 bajo condiciones establecidas`), toda restricción no documentada se mantiene como **`UNKNOWN`**.

| Consenso aprobado | Ajuste tras depuración (solo individuales gratuitos, sin Fullness, sin Ensemble) | Restricciones de compatibilidad y estado `H1a / H1b / H2 / H3` |
|---|---|---|
| **1. Promedios y ponderaciones** | Compatible con las guías gratuitas estándar depuradas (`BS 81`, `Mel 4`, `PolarFormer 158`, `Sub 189`, `Multichannel BS 43:0/2/3`). La eliminación de variantes *noisy high-fullness* reduce el riesgo de inyectar bleed positivo en sumas lineales. | Sin `K` impuesto más allá de evitar degeneración `K=2` si se pretende comparar métodos. Reglas concretas de `H1a/H1b`: **`UNKNOWN`**; `H2/H3` aplican solo según sus condiciones propias de Inv. 6. |
| **2. Consensos robustos** | Compatible con los mismos candidatos estándar depurados. La exclusión de múltiples variantes *Fullness* evita también formar artificialmente mayorías degradadas ruidosas. | En `CONSENSUS_VALIDATION.md` se probó que con `K=2` la mediana colapsa a la media; fuera de ahí, **no se asume `K` impar universal**. Compatibilidad con `H1a/H1b/H2/H3`: aplicar mínimos de Inv. 6 (`H2 ≥ 4`, `H3 ≥ 3`) únicamente donde correspondan. |
| **3. Consensos adaptativos y selección** | **Cambio mayor respecto al informe previo:** al retirar variantes *Fullness* y *Ensembles*, desaparecen los pares artificiales «Standard vs. Max Fullness». La diversidad adaptativa queda restringida a contrastes legítimos entre familias estándar (lineal BS vs. Mel vs. PoPE vs. subbanda temporal vs. `Per-Channel`). | Queda **`UNKNOWN`** si la menor dispersión extrema al quitar variantes *Fullness* reduce o mejora el beneficio de selección bin-a-bin con música real (`PENDING_EXPERIMENTAL_VALIDATION`). |
| **4. Consensos estadísticos y probabilísticos** | Compatible, con advertencia reforzada: al quedar solo 4 familias base estándar (`BS`, `Mel`, `PolarFormer 158`, `Sub`) más `Multichannel Per-Channel` (que comparte arquitectura BS/Mel) y `BS Multi` (arquitectura BS en `vocals`), la matriz de errores inter-modelo puede tener correlación significativa. | No asumir independencia estadística por mera diferencia de nombre (`INFERENCE`). Cumplir `H2 ≥ 4` / `H3 ≥ 3` donde aplique sin extrapolar. Parámetros `H1a/H1b`: **`UNKNOWN`**. |
| **5. Fusiones específicas para audio** | Compatible con la combinación multi-representación (`BS` + `Mel` + `PolarFormer` + `Sub` + `Multichannel Per-Channel`) y auxiliares condicionales gratuitos (`Reverb Removal` Roformer en el esquema de `Estado y continuidad.txt` §3; `Karaoke` Mel/BS solo si se separan coros). **Retirados:** `max_fft`/`min_fft` de Ensembles y *Fullness*. | En `BS Roformer Multi (63)`, su uso en **SDV** queda bloqueado/condicionado hasta resolver el origen de `_instrum.wav` (`UNKNOWN`). `DeReverb` no debe mezclarse sin etiqueta con stems *wet* (Regla 8 de `Estado y continuidad.txt`). |
| **6. Consensos híbridos** | Compatible usando las familias individuales gratuitas estándar y manteniendo `K` abierto según diseño de cada etapa, sin inventar paquetes rígidos ni etiquetas como `"Core-4"`. | Sujeto a las condiciones exactas de `H1a/H1b` (**`UNKNOWN`** si no constan en repo) y a los mínimos de `H2` (4 por rama) y `H3` (3 bajo sus condiciones) cuando el esquema híbrido recaiga en ellos. |

---

## 7. Incertidumbres que todavía necesitan verificación (`UNKNOWN`)

1. **`BS Roformer Multi` (`sep_type=63`) — salidas y derivación real de `Instrum`:** Aunque `outputs` y una demo pública verificada muestran 7 archivos incluyendo `_instrum.wav`, `output_stems` lista 6 stems sin `instrum` y MVSEP **no documenta** si `_instrum.wav` es cabeza directa, suma de 5 stems o `Mix − Vocals`.
2. **Disponibilidad gratuita real sin restricciones ocultas por variante:**
   - Contradicción documental para `BS Roformer 124 bands (171)` y `MVSep Karaoke 124 bands (8)`: `/api/app/algorithms` indica `free_daily: 5`, pero `/en/news` (`2026-10-15`) los declara exclusivos para usuarios de pago.
   - Riesgo funcional de `BS Roformer 142/143` (`HyperACE v2`) y `BS PolarFormer 163` (`124 bands` que fuerza salida `fullness-level-1`) respecto a la política anti-Fullness.
3. **Cuotas operativas y comportamiento de API en plan gratuito:** `Plans` indica *API Access: Limited* para *Registered Free*, 50 trabajos/día, 100 MB, 10 min y `WAV 16-bit` / `FLAC 16-bit`; no está documentado en `full_api` qué límites exactos impone ese nivel *Limited* en API ni si el parámetro web `resample_choice` funciona por API cuando el audio no está a `44.1 kHz`.
4. **Independencia estadística real entre modelos Roformer:** Ningún documento de MVSEP prueba incorrelación de errores entre `BS Roformer`, `MelBand Roformer`, `BS PolarFormer` y `Sub Roformer` sobre música real ni sobre `SDV-SDI_SGM`.
5. **Comportamiento interno L/R y compartición de pesos:** MVSEP no documenta si `40`, `48`, `123`, `146` o `63` cruzan información L/R internamente, qué hace el servidor si recibe archivos mono individuales, ni si `MVSep Multichannel BS` en modo `Per-Channel` usa exactamente los mismos pesos para L y R o si introduce variaciones de frontera por canal.
6. **Sub-especificaciones no presentes en repositorio de `H1a`, `H1b`, `H2`, `H3` (Investigación 6):** Más allá de los mínimos confirmados en la instrucción (`H2 ≥ 4 por rama`, `H3 ≥ 3 bajo condiciones establecidas`), las condiciones detalladas de `H1a`, `H1b` y los umbrales completos de `H2/H3` permanecen **`UNKNOWN`** en los archivos públicos consultados.

---

### Cierre de cumplimiento
- **Candidatos base gratuitos estándar confirmados (sin Demucs, sin MDX23C, sin SCNet, sin Fullness, sin Ensemble, sin cuotas `free_daily` conflictivas):**
  - **SDV (instrumental) y SDI (vocal):** `BS Roformer (40:81 / 3,4,5,29)`, `MelBand Roformer (48:4 / 0,1,2)`, `BS PolarFormer (123:158)`, `Sub Roformer (146:189)` y `MVSep Multichannel BS (43:0,2,3 con Per-Channel=0)` *(+ `BS Roformer Multi 63` en `vocals` para SDI)*.
- **No se ha seleccionado todavía una estructura definitiva de entradas ni declarado ganador.**
- **`C7`: `NOT_EXECUTED`.**
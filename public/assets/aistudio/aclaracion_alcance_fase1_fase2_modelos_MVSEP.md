# ACLARACIÓN CORRECTIVA DE ALCANCE — FASE 1 Y FASE 2 EN MODELOS MVSEP

**Proyecto:** `SDV-SDI_SGM`  
**Complementa a:** [modelos_MVSEP_d3a21fa0.md](./modelos_MVSEP_d3a21fa0.md) *(documento previo conservado íntegro sin modificaciones)*  
**Referencias normativas consultadas:** `Proyecto SDV-SDI_SGM — Estado y continuidad.txt` (§2, §3 y §4) e Investigaciones 1–6 (`aprobado documentalmente`)  
**Estado experimental:** `C7: NOT_EXECUTED`  
**Alcance:** Exclusivamente documental — corrige la clasificación funcional de modelos y salidas MVSEP según las **dos fases reales** del proyecto y precisa el protocolo de `Reverb Removal`, la observación de profundidad de bits/*headroom* y el uso de `Per-Channel`. No repite el inventario completo del catálogo, no modifica motores, no altera las Investigaciones 1–6 ni cambia las fórmulas aprobadas.  
**Etiquetas epistémicas:** `DOCUMENTED_FACT` · `OBSERVED_BEHAVIOR` · `THEORETICAL_DEDUCTION` · `UNKNOWN`

---

## 1. Separación obligatoria entre Fase 1 y Fase 2

El informe previo `modelos_MVSEP_d3a21fa0.md` mezclaba en sus tablas candidatos orientados a la generación de `SDV`/`SDI` con modelos multistem destinados a desagregar instrumentos. Se establece la separación funcional estricta conforme a la arquitectura del proyecto (`Estado y continuidad.txt` §2–§3):

### 1.1 FASE 1 — Generación de `SDV` y `SDI`
- **Finalidad:** Producir las estimaciones vocales e instrumentales que alimentarán las ramas independientes de los **seis consensos aprobados** (Investigaciones 1–6).
- **Criterio de entrada:** Prioriza **modelos individuales gratuitos** (bajo las exclusiones vigentes: sin Demucs, sin MDX23C, sin SCNet, sin variantes/salidas *Fullness* y sin Ensembles) que entreguen una estimación vocal y una estimación instrumental, **preferentemente procedentes de una misma separación vocal/instrumental**.
- **Definición invariable de ramas:**
  $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
- **Diversidad arquitectónica:** No es obligatorio que todos los candidatos utilicen exactamente la misma arquitectura, siempre que cumplan la finalidad de esta fase y mantengan compatibilidad de `target_scope` cuando entren en un mismo consenso.

### 1.2 FASE 2 — Separación instrumental de `SDI`
- **Finalidad:** Tomar la salida instrumental **`SDI`** (concebida en `Estado y continuidad.txt` §2 como entrada del procesamiento posterior) para descomponerla en sus **componentes instrumentales** (`bass`, `drums`, `guitar`, `piano`, `other`).
- **Reclasificación obligatoria de `BS Roformer Multi` (`sep_type=63`):**
  - Se retira de la matriz principal de candidatos de **Fase 1** y queda clasificado exclusivamente como **candidato de Fase 2**.
  - Sus salidas multistem se estudiarán únicamente en la etapa correspondiente (Fase 2); **no** deben incorporarse ni su stem `vocals` ni `_instrum.wav` a la matriz principal de candidatos de Fase 1 junto con las separaciones binarias vocal/instrumental estándar.

---

## 2. Excepción importante: `Reverb Removal` como procedimiento algebraico especial de Fase 1

Se corrige la clasificación reducida de `Reverb Removal` (`sep_type=22`, variantes Roformer admitidas sin MDX-B ni MDX23C): **no debe clasificarse ni tratarse como un simple modelo auxiliar de eliminación de reverberación**, sino como un **procedimiento especial de Fase 1** que aprovecha sus salidas intermedias mediante relaciones algebraicas ya definidas en `Proyecto SDV-SDI_SGM — Estado y continuidad.txt` §3.

### 2.1 Revisión fiel contra el protocolo de `Estado y continuidad.txt` §3 (sin inventar fórmulas)

De acuerdo con las definiciones matemáticas vigentes en `Estado y continuidad.txt` §3:

- **Definiciones de las salidas de `Reverb Removal`:**
  - $M$: Mix original.
  - $A$: señal restaurada (`Restored`).
  - $B$: componente instrumental (`instrum`).
  - $C$: reverberación / otros (`reverb`).
  - $D$: voz seca, sin instrumental y sin reverberación (`NoReverb` / `dry`).
  - $E$: voces (`vocals`).
- **Fórmulas acordadas intactas en `Estado y continuidad.txt` §3:**
  $$SDV_1 = M - B, \qquad SDV_2 = M - A + D$$
  $$SDI_1 = M - E, \qquad SDI_2 = M - C - D$$
- **Construcción algebraica de la estimación instrumental en `SDV2`:**
  Reescribiendo $SDV_2 = M - (A - D)$, la estimación instrumental empleada por este procedimiento es explícitamente:
  $$I = \text{Restored } (A) - \text{NoReverb } (D) = A - D$$
  En consecuencia, la diferencia $A - D$ constituye una **estimación instrumental utilizable** dentro del procedimiento `SDV2` (coherente con la observación empírica registrada en `Estado y continuidad.txt` §3 de que $D \approx A - B$ en pruebas particulares, recordando la advertencia expresa de ese documento: *$D$ no debe confundirse con $A$, no debe suponerse que $M = A - D$, ni generalizarse $D \approx A - B$ como identidad universal*). Igualmente se mantiene intacta la Regla §4.8 (*no sumar el agregado $C$ a sus propios subcomponentes*).

### 2.2 Reglas operativas estrictas frente a modelos binarios convencionales
1. **No duplicación / no independencia entre $A$ y $D$:** En `I = A − D`, las señales $A$ (`Restored`) y $D$ (`NoReverb`) **no pueden contarse como dos estimaciones independientes** ni introducirse por separado como si fueran dos modelos distintos en un consenso; es su **combinación algebraica** $A - D$ la que construye la única estimación instrumental asociada a `SDV2` (y análogamente $C + D$ en `SDI2`). Tampoco deben apilarse $B$, $A - D$, $E$ y $C + D$ de una misma ejecución como si constituyeran múltiples modelos independientes.
2. **Separación de resultados y estados de reverberación:** Los resultados producidos por el protocolo `Reverb Removal` (`SDV1`, `SDV2`, `SDI1`, `SDI2`) deben mantenerse separados de las entradas binarias convencionales de los consensos. **No se deben mezclar señales con diferente estado de reverberación** (p. ej. voz seca `NoReverb` $D$ frente a voz con reverberación `vocals` / *wet*) sin respetar explícitamente las relaciones algebraicas y condiciones de homogeneidad documental (`target_scope` compatible).

---

## 3. Corrección sobre profundidad de bits, formatos y *headroom*

Se corrige la exposición de formatos de salida del documento previo `modelos_MVSEP_d3a21fa0.md`, donde se presentó `WAV 16-bit` / `FLAC 16-bit` como resultado uniforme de las cuentas *Registered Free*. En uso real se ha observado que la profundidad de bits efectiva del archivo descargado **puede variar** (obteniéndose salidas de **16 bits** en unas ocasiones y de **32-bit float** cuando el resultado sobrepasa el *headroom*), sin convertir esto en una regla universal de la plataforma.

Se distinguen cuatro niveles epistémicos estrictos:

| Nivel | Estado | Alcance exacto |
|---|---|---|
| **1. Formatos ofrecidos según el plan de MVSEP** | `DOCUMENTED_FACT` | *Unregistered Free*: solo `output_format=0` (`MP3 320 kbps`). *Registered Free*: permite seleccionar `output_format=1` (`WAV 16-bit`) y `output_format=2` (`FLAC 16-bit`), además de MP3/M4A. Los selectores explícitos `output_format=4` (`WAV 32-bit float`) y `5` (`FLAC 24-bit`) figuran como `[Premium only]`. |
| **2. Profundidad de bits efectiva del archivo descargado** | `OBSERVED_BEHAVIOR` | La selección de plan o formato de salida no garantiza que todos los archivos WAV descargados compartan exactamente la misma profundidad de bits efectiva en disco. |
| **3. Comportamiento observado al superar el *headroom*** | `OBSERVED_BEHAVIOR` | En ejecuciones reales observadas, cuando la señal resultante sobrepasa el *headroom* (`0 dBFS`), MVSEP ha entregado el archivo de salida en **32-bit float** en lugar de **16 bits** *(sin extrapolarlo como regla universal garantizada para toda combinación de modelo/formato)*. |
| **4. Información todavía no verificada** | `UNKNOWN` | No está documentado ni verificado qué regla interna exacta del servidor dispara el cambio a 32-bit float, si ocurre en todos los algoritmos o solo en ciertos flujos, ni si intervienen procesos de *dithering*, cuantización adicional o recorte. **No debe afirmarse ninguna transformación no verificada** ni asumirse que todos los archivos descargados tienen necesariamente la misma profundidad de bits (la verificación real corresponde a inspección de cabecera/formato por archivo). |

---

## 4. Procesamiento estéreo `Per-Channel` vs. requisito del motor propio

Se ratifica y precisa la aclaración sobre el modo `Per-Channel` de MVSEP:
1. `Per-Channel` solo está disponible en determinados modelos (como `MVSep Multichannel BS`, `sep_type=43`, `add_opt2="0"`); **no es una opción universal** de MVSEP.
2. **No debe convertirse en requisito de admisión** para aceptar modelos candidatos de Fase 1 o Fase 2.
3. Su uso **no demuestra** independencia de pesos o parámetros entre los canales L y R (`UNKNOWN` si el modelo aplica los mismos pesos compartidos por separado a cada canal).
4. **No debe confundirse** `Per-Channel` (`add_opt2="0"`) con el procesamiento `Stereo Pairs` (`add_opt2="1"`).
5. Se mantiene invariable la exigencia del motor propio `SDV-SDI_SGM`: **no realizar *downmix* mono** y ejecutar **tratamiento estéreo L/R estrictamente independiente** en el motor local; por ello, **no deben descartarse modelos binarios estándar simplemente porque no expongan un selector `Per-Channel` en MVSEP**.

---

## 5. Clasificación funcional corregida de candidatos (Fase 1 vs. Fase 2)

*(Sin repetir los detalles de catálogo ni `id`/`add_opt` ya documentados en `modelos_MVSEP_d3a21fa0.md`, y manteniendo intactas las exclusiones de Demucs, MDX23C, SCNet, Fullness y Ensembles).*

### 5.1 Candidatos y procedimientos de Fase 1 (Generación de `SDV` y `SDI`)

| Categoría en Fase 1 | Candidato / Procedimiento | Rol en Fase 1 | Condiciones y reservas vigentes |
|---|---|---|---|
| **Modelo binario estándar** | **`BS Roformer` estándar** (`sep_type=40`, variantes estándar admitidas sin *Fullness*) | Estimación `vocals` (SDI) y `other` (SDV) de una misma separación | `overlap="2"` gratuito, `add_opt3="0"` obligatorio; no agrupar múltiples checkpoints del mismo linaje asumiendo independencia. *(Variante `171` 124b sigue en reserva por contradicción `free_daily=5` vs. pago)*. |
| **Modelo binario estándar** | **`MelBand Roformer` estándar** (`sep_type=48`, variantes estándar sin *Fullness*) | Estimación `vocals` (SDI) y `other` (SDV) de una misma separación | `overlap="2"` gratuito; variantes *Fullness* descartadas. |
| **Modelo binario estándar** | **`BS PolarFormer 158`** (`sep_type=123`, `add_opt1="158"`, 62 bandas) | Estimación `vocals` (SDI) y `other` (SDV) de una misma separación | Única variante `PolarFormer` libre de stems `fullness-level-1` (`163` permanece restringida/observada). |
| **Modelo binario estándar** | **`Sub Roformer 189`** (`sep_type=146`, `add_opt1="189"`) | Estimación `vocals` (SDI) y `instrum` (SDV) de una misma separación | Variante `190` (*high fullness*) descartada. |
| **Modelo binario estándar** | **`MVSep Multichannel BS`** (`sep_type=43`, variantes gratuitas admitidas `0, 2, 3`) | Estimación `vocals` (SDI) y `other` (SDV); sonda `Per-Channel` (`0`) o `Stereo Pairs` (`1`) | Mantener reserva por parentesco arquitectónico con `BS`/`MelBand` estándar e independencia L/R `UNKNOWN` en pesos. *(Variante `1` MDX23C y `4` de pago descartadas)*. |
| **Procedimiento especial (salidas intermedias + álgebra)** | **`Reverb Removal`** (`sep_type=22`, variantes Roformer admitidas sin MDX-B/MDX23C) | **Procedimiento especial Fase 1:** construcción instrumental $I = A - D$ (`Restored − NoReverb`) para `SDV2 = M − A + D`, junto con `SDV1 = M − B`, `SDI1 = M − E` y `SDI2 = M − C − D` | **No** contar $A$ y $D$ como estimaciones independientes; **no** mezclar señales de distinto estado de reverberación ni duplicar salidas algebraicas en un mismo consenso convencional. |

### 5.2 Candidatos de Fase 2 (Separación instrumental de `SDI`)

| Categoría en Fase 2 | Candidato | Rol en Fase 2 | Condiciones y reservas vigentes |
|---|---|---|---|
| **Modelo multistem instrumental** | **`BS Roformer Multi`** (`sep_type=63`) | Desagregación de `SDI` en stems instrumentales (`bass`, `drums`, `guitar`, `piano`, `other`) | **Excluido de la matriz principal de candidatos de Fase 1.** Su salida `_instrum.wav` conserva origen `UNKNOWN` respecto a suma de 5 stems o $Mix - Vocals$. |
| **Futuros candidatos multistem (por evaluar)** | **Otros modelos multistem elegibles** | Desagregación instrumental sobre `SDI` en Fase 2 | Evaluables posteriormente solo si cumplen gratuidad real y exclusión total de *Fullness*, Ensembles, Demucs, MDX23C y SCNet. |

*(Los modelos auxiliares puntuales ya listados en `modelos_MVSEP_d3a21fa0.md` §1.2 —como `MVSep Karaoke`, `DeEffect vocals` o `Crowd removal`— no sustituyen a las estimaciones vocales/instrumentales generales de Fase 1 ni a los extractores multistem de Fase 2).*

---

## 6. Cierre de cumplimiento y límites vigentes

- **Sin ganadores ni estructura fija:** No se declara ningún modelo o procedimiento ganador ni se fija todavía una estructura definitiva de entradas para Fase 1 o Fase 2.
- **Límites documentales estrictos:** No se han ejecutado modelos, descargado canciones, procesado audio ni realizado pruebas auditivas; no se han modificado los motores ni las Investigaciones 1–6 ni `Estado y continuidad.txt`.
- **Conservación documental:** El documento previo [modelos_MVSEP_d3a21fa0.md](./modelos_MVSEP_d3a21fa0.md) permanece intacto; esta aclaración fija de manera inequívoca la frontera entre **Fase 1** (`SDV`/`SDI`, distinguiendo modelos binarios estándar y el procedimiento algebraico `Reverb Removal`) y **Fase 2** (`BS Roformer Multi` y multistem sobre `SDI`).
- **Estado experimental:** **`C7: NOT_EXECUTED`**.

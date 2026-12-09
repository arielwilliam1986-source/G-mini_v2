# Investigación 1 — Consensos basados en promedios y ponderaciones

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 1 — Promedios y ponderaciones  
**Estado:** En investigación / Propuesta de cierre documental (pendiente de revisión y validación; **no ejecutado**, **no probado auditivamente**, **sin implementación de motor**)  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, estado y respeto a los límites del proyecto

De acuerdo con la **Estrategia Opción C** (Sección 3) y los **Límites y controles** (Sección 10) del Plan maestro:

- Este documento desarrolla exclusivamente las etapas 1 a 8 de la **Investigación 1 (Promedios y ponderaciones)**.
- **No** se ha implementado código de motor, **no** se han modificado motores archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2), **no** se han ejecutado separaciones ni procesamientos de audio, y **no** se declara ningún método ganador.
- Toda afirmación procedente de literatura externa se clasifica como **evidencia documental externa**, no como prueba auditiva ni de procesamiento real en SDV-SDI.

---

## 1. Etapa 1 — Investigación documental

### 1.1 Fundamentos teóricos de promedios y combinaciones lineales en separación de fuentes

En separación de fuentes de audio (MSS/speech enhancement), la combinación de múltiples estimadores $\{\hat{s}_k\}_{k=1}^{K}$ mediante promedios o combinaciones lineales responde al principio de reducción de varianza del error y aprovechamiento de la diversidad arquitectónica. Si el error individual de un modelo $k$ respecto a una fuente ideal $s$ es $e_k = \hat{s}_k - s$, el error de una combinación convexa $\hat{s}_{\text{ens}} = \sum_{k=1}^K w_k \hat{s}_k$ (con $w_k \ge 0, \sum w_k = 1$) cumple:

$$e_{\text{ens}} = \sum_{k=1}^K w_k e_k \implies \mathbb{E}[e_{\text{ens}}^2] = \sum_{k=1}^K w_k^2 \sigma_k^2 + \sum_{i \neq j} w_i w_j \operatorname{Cov}(e_i, e_j)$$

De esta identidad se desprenden tres consecuencias directas para SDV-SDI:
1. **Reducción de error por diversidad:** Si los modelos cometen errores no correlacionados o parcialmente independientes (por ejemplo, un modelo basado en espectrograma Mel-Band frente a uno híbrido waveform+STFT), la covarianza $\operatorname{Cov}(e_i, e_j)$ es menor que $\sigma_i \sigma_j$, por lo que el promedio reduce la varianza de artefactos (como *musical noise* o burbujeo local).
2. **Rendimiento decreciente por redundancia:** Si se añaden $m$ modelos de la misma familia o entrenados sobre particiones casi idénticas, sus errores están altamente correlacionados ($\operatorname{Cov}(e_i, e_j) \approx \sigma_i \sigma_j$) y un promedio aritmético simple sobre-pondera de facto esa familia, sesgando el consenso sin aportar información nueva.
3. **Cancelación de fase en señales complejas/temporales:** La ecuación anterior asume estimaciones coherentes en fase. Si dos estimaciones $\hat{s}_i, \hat{s}_j$ difieren en fase local $\Delta \phi(t,f)$, su promedio directo sufre atenuación por interferencia destructiva ($|w_i z_i + w_j z_j| < w_i|z_i| + w_j|z_j|$), lo que no ocurre al promediar máscaras reales positivas aplicadas posteriormente sobre un único espectro de referencia (el Mix Original).

### 1.2 Revisión crítica de la bibliografía inicial

1. **Jaureguiberry, X., Vincent, E., & Richard, G. (2016). *Fusion Methods for Speech Enhancement and Audio Source Separation*. IEEE/ACM TASLP.**
   - *Aporte:* Formaliza la fusión de estimaciones heterogéneas mediante combinaciones lineales ponderadas con pesos estáticos (optimización), ponderación bayesiana (BMA) y pesos variantes en el tiempo estimados por una red neuronal (DNN). En extracción de voz cantada y mejora de habla, todas las estrategias de fusión superaron a la selección del mejor modelo único (hasta +3 dB de SDR con pesos dinámicos en sus condiciones experimentales).
   - *Limitación para SDV-SDI:* Los pesos dinámicos por DNN requieren entrenamiento supervisado con stems limpios de referencia (*ground truth*). Además, el objetivo principal optimizado es SDR/SIR en escenarios monoaurales o de prueba específicos, sin evaluar naturalidad de reverberación estéreo ni derivación dual simétrica/asimétrica desde el Mix Original.

2. **Grais, E. M., Roma, G., Simpson, A. J. R., & Plumbley, M. D. (2016). *Combining Mask Estimates for Single Channel Audio Source Separation Using Deep Neural Networks*. Interspeech.**
   - *Aporte:* Contrasta máscaras binarias (IBM: menor interferencia/bleed, mayor distorsión musical) frente a máscaras suaves (IRM: mejor naturalidad y menos distorsión, mayor bleed residual), mostrando que combinar estimaciones de distinta naturaleza permite equilibrar el compromiso distorsión–interferencia.
   - *Limitación para SDV-SDI:* Evalúa sobre canal único (monoaural) y usa una DNN adicional para fusionar máscaras. No resuelve la preservación espacial L/R ni la ponderación sin entrenamiento supervisado.

3. **Yu, C.-Y., & Cheuk, K.-W. (2021). *Danna-Sep: Unite to separate them all*. ISMIR Workshop on Music Source Separation (arXiv:2112.03752).**
   - *Aporte:* Demuestra que una combinación lineal simple (fusión ponderada) de arquitecturas complementarias de dominios distintos —espectrograma (Modified X-UMX, U-Net con atención local) y dominio temporal/waveform (Enhanced Demucs)— supera ampliamente en SDR a cada modelo individual. Confirma que los modelos espectrales suelen sobresalir en fuentes armónicas (voz) y los de waveform en transitorios/graves.
   - *Limitación para SDV-SDI:* Fusión lineal calibrada sobre benchmarks estándar (MUSDB18) orientada a separación multi-stem clásica, no a la extracción por sustracción directa SDV/SDI con preservación estricta de reverberación y espacio vocal.

4. **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023). *Benchmarks and Leaderboards for Sound Demixing Tasks* (arXiv:2305.07489) y prácticas en MSST/MVSEP.**
   - *Aporte:* Sistematiza el uso de *ensembling* de modelos especializados por stem (e.g., BS-RoFormer, Mel-Band RoFormer, SCNet, MDX23C, HTDemucs) mediante operaciones como promedio ponderado en onda (`avg_wave`) y promedio en dominio STFT (`avg_fft`), observando en sus benchmarks (SDX 2023 / MVSEP Quality Checker) que la combinación ponderada suele mejorar el SDR respecto a modelos aislados.
   - *Limitación para SDV-SDI:* El SDR del leaderboard MVSEP mide reconstrucción sobre datasets de referencia (y principalmente stems directos), no evalúa específicamente la derivación por resta al Mix Original (`Mix - S_inst`, `Mix - S_voc`), el compromiso entre bleed vocal en SDI vs. pérdida de transitorios instrumentales, ni garantiza ausencia de cancelaciones sutiles de fase en altas frecuencias o reverberación.

### 1.3 Variantes matemáticas bajo estudio en Investigación 1

Para un canal $c \in \{L, R\}$ y una entrada de $K$ estimaciones (donde $K = K_{inst}$ para el consenso instrumental o $K = K_{voc}$ para el vocal):

| Variante | Dominio aplicable | Expresión de peso | Normalización |
| :--- | :--- | :--- | :--- |
| **1. Media aritmética** | Señal o Máscara | $w_k = \frac{1}{K}$ | Implícita ($\sum w_k = 1$) |
| **2. Media ponderada estática** | Señal o Máscara | $w_k \ge 0$ constante en $(t, f)$ | $\sum_{k=1}^K w_k = 1$ |
| **3. Ponderación por frecuencia** | STFT / Subbandas | $w_k(f) \ge 0$ (por bin o por banda crítica/octava/Mel) | $\sum_{k=1}^K w_k(f) = 1 \ \forall f$ |
| **4. Ponderación por tiempo** | Onda (ventanas) o STFT | $w_k(t) \ge 0$ (por frame/segmento temporal) | $\sum_{k=1}^K w_k(t) = 1 \ \forall t$ |
| **5. Ponderación tiempo-frecuencia** | STFT / Máscara | $w_k(t, f) \ge 0$ | $\sum_{k=1}^K w_k(t, f) = 1 \ \forall (t,f)$ |
| **6. Fusión de señales vs. Consenso de máscaras** | Comparativa transversal | $\widehat{S} = \sum w_k \widehat{S}_k$ vs. $\widehat{S} = \left(\sum w_k M_k\right) \cdot X$ | Según vía A o vía B |

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Familias de modelos, servicios y stems compatibles

Las variantes basadas en promedios y ponderaciones **no requieren un número fijo de entradas** ni un conjunto cerrado de modelos. Adicionalmente, admiten conjuntos distintos para SDV y para SDI:

- **Para el consenso instrumental $\widehat{S}_{inst}$ (que genera $SDV = Mix - \widehat{S}_{inst}$):**
  - *Objetivo acústico:* Estimar todo el acompañamiento instrumental con **cero o mínimo contenido vocal** (incluyendo voz principal, coros/armonías y colas vocales deseadas en SDV), de modo que al restarlo del Mix Original la voz quede íntegra en naturalidad, timbre y reverberación.
  - *Entradas compatibles:*
    - Stems instrumentales directos de modelos RoFormer (BS-RoFormer, Mel-Band RoFormer), SCNet, MDX23C, HTDemucs.
    - Stems instrumentales obtenidos o refinados desde modelos *Lead/Backing* o *Karaoke* **solo si** el objetivo es aislar la voz principal en SDV y se acepta o controla dónde quedan los coros (si el modelo Karaoke extrae `Lead` y deja `Backing` en el instrumental, restar ese instrumental eliminaría los coros de SDV; esto debe declararse explícitamente como decisión de diseño según el caso de uso).
    - **Nota sobre Reverb Removal:** Un modelo *De-Reverb* no es requisito universal; de hecho, si se usara un stem instrumental al que se le ha quitado reverberación, al restarlo del Mix Original esa reverberación instrumental pasaría a SDV como bleed espacial. Su uso eventual debe restringirse a análisis explícito de separación de colas vocales vs. instrumentales.
- **Para el consenso vocal $\widehat{S}_{voc}$ (que genera $SDI = Mix - \widehat{S}_{voc}$):**
  - *Objetivo acústico:* Capturar la totalidad de la energía vocal (fundamentales, consonantes/sibilantes, respiraciones y colas de reverberación vocal adheridas) con **mínimo bleed instrumental**, para que al restarlo del Mix Original el instrumental SDI quede limpio sin huecos espectrales (*hollowing*).
  - *Entradas compatibles:*
    - Stems vocales directos de modelos de alta sensibilidad vocal (e.g., Mel-Band RoFormer, BS-RoFormer, SCNet, MDX23C, HTDemucs).
    - Opcionalmente, estimaciones derivadas de modelos específicos de reverberación vocal si se busca retirar reverberación vocal remanente en SDI (bajo riesgo documentado de pérdida de *room tone* instrumental).

### 2.2 Compatibilidad entre dominios y representaciones

Al combinar estimaciones heterogéneas provenientes de MVSEP u otros motores, existen tres posibles naturalezas de salida:
1. **Señales en dominio temporal (waveform) $\hat{s}_{k,c}(n)$:** Todas las salidas estándar de modelos MVSEP (incluso modelos internos de espectrograma como RoFormer o MDX) se entregan como archivos PCM/WAV en dominio temporal.
   - *Ventaja:* Todos los archivos comparten formato de entrada común (misma frecuencia de muestreo $f_s$, longitud $N$ y canales $L, R$), lo que permite analizar tanto fusión directa en onda como transformación a un marco STFT común definido por el motor de consenso.
   - *Restricción:* Si dos modelos tienen un desplazamiento temporal de sub-muestra o retardo de ventana distinto (por padding/iSTFT de sus arquitecturas), promediar en onda sin verificación de alineamiento genera filtrado tipo peine (*comb filtering*) en agudos.
2. **Representación STFT compleja $\widehat{S}_{k,c}(t,f)$:** Se obtiene aplicando una STFT común de análisis (ventana Hann/cola perfecta) tanto al Mix Original $X_c(t,f)$ como a cada entrada $\hat{s}_{k,c}(n)$.
   - *Ventaja:* Habilita ponderación por frecuencia $w_k(f)$, tiempo $w_k(t)$ y tiempo-frecuencia $w_k(t,f)$ sobre la misma rejilla $(t,f)$ que el Mix Original.
3. **Máscaras implícitas respecto al Mix Original $M_{k,c}(t,f)$:** Dado que los servicios externos entregan stems WAV reconstruidos y no sus máscaras internas nativas, la máscara de cada modelo se reconstruye respecto a $X_c(t,f)$ mediante dos formulaciones posibles:
   - **Máscara de razón de magnitud acotada:**
     $$M_{k,c}^{(mag)}(t,f) = \operatorname{clip}\left(\frac{|\widehat{S}_{k,c}(t,f)|}{|X_c(t,f)| + \varepsilon},\ 0,\ 1\right)$$
   - **Máscara de proyección en fase del Mix (o máscara real óptima en sentido L2 sobre fase de Mix):**
     $$M_{k,c}^{(proj)}(t,f) = \operatorname{clip}\left(\frac{\operatorname{Re}\big(\widehat{S}_{k,c}(t,f) \cdot X_c^*(t,f)\big)}{|X_c(t,f)|^2 + \varepsilon},\ 0,\ 1\right)$$

*Observación clave de compatibilidad:* $M_{k,c}^{(proj)}$ incorpora implícitamente el acuerdo de fase entre la estimación $\widehat{S}_{k,c}$ y el Mix $X_c$: si una estimación tiene energía espuria en contrafase respecto al Mix, $M^{(proj)}$ la atenúa (acercándola a 0) en lugar de sumarla destructivamente, a diferencia de $M^{(mag)}$.

### 2.3 Compatibilidad de cantidades de entrada ($K_{inst}, K_{voc}$)

- **Mínimo operativo:** $K \ge 2$ para variantes de promedio/ponderación (con $K=1$ degenera en passthrough/evaluación de modelo único sin consenso).
- **Para media aritmética o ponderada estática:** $K \ge 2$ es suficiente.
- **Para ponderación por frecuencia / tiempo / T-F:** $K \ge 2$ es viable; con $K \ge 3$ de familias distintas (p. ej. Transformer por bandas + Sparse CNN + Hybrid Waveform) la complementariedad espectral es más aprovechable.
- **Independencia SDV / SDI:** $K_{inst}$ y $K_{voc}$ pueden ser distintos (por ejemplo, $K_{inst}=3$ y $K_{voc}=4$, o modelos completamente distintos).

---

## 3. Etapa 3 — Diseño conceptual

### 3.1 Principio invariable y flujo conceptual dual

El diseño mantiene de forma estricta las 6 reglas invariables:
1. $SDV$ y $SDI$ **siempre** se obtienen desde el Mix Original: nunca se calcula $SDI = Mix - SDV$ ni $SDV = Mix - SDI$.
2. El pipeline de consenso instrumental y el de consenso vocal son **ramas independientes** (pueden diferir en entradas, pesos, dominio de fusión y variante).
3. **Procesamiento estéreo independiente L/R:** cada canal $c \in \{L, R\}$ conserva su propia señal y su propio espectro $X_c(t,f)$. No existe downmix mono en ninguna etapa de cálculo.

```
                     ┌─────────────────────────────────────────┐
                     │        MIX ORIGINAL  x_L(n), x_R(n)     │
                     │        STFT: X_L(t,f), X_R(t,f)         │
                     └──────────────┬──────────────┬───────────┘
                                    │              │
          ┌─────────────────────────┘              └─────────────────────────┐
          ▼                                                                  ▼
┌──────────────────────────────┐                               ┌──────────────────────────────┐
│  RAMA INSTRUMENTAL (para SDV)│                               │    RAMA VOCAL (para SDI)     │
│  Entradas: S_inst_1..K_inst  │                               │  Entradas: S_voc_1..K_voc    │
│  [Vía A: Fusión de señal]    │                               │  [Vía A: Fusión de señal]    │
│   ó                          │                               │   ó                          │
│  [Vía B: Máscaras M_inst_k   │                               │  [Vía B: Máscaras M_voc_k    │
│   -> Consenso M_inst_c(t,f)] │                               │   -> Consenso M_voc_c(t,f)]  │
└──────────────┬───────────────┘                               └──────────────┬───────────────┘
               │  Ŝ_inst,c = M_inst,c · X_c  (Vía B)                          │  Ŝ_voc,c = M_voc,c · X_c  (Vía B)
               │  (o Ŝ_inst,c directo, Vía A)                                 │  (o Ŝ_voc,c directo, Vía A)
               ▼                                                              ▼
   SDV_c = Mix_c - Ŝ_inst,c                                       SDI_c = Mix_c - Ŝ_voc,c
   (por canal L y R)                                              (por canal L y R)
               │                                                              │
               └──────────────────────────┬───────────────────────────────────┘
                                          ▼
                   Diagnóstico de residuo (solo métrica, sin forzar suma):
                   R_c = Mix_c - (SDV_c + SDI_c) = Ŝ_inst,c + Ŝ_voc,c - Mix_c
```

### 3.2 Formulación de las 6 variantes dentro del diseño conceptual

#### Variante 1: Media aritmética
- **Vía A (Señal en tiempo):** $\widehat{S}_{c}(n) = \frac{1}{K}\sum_{k=1}^{K} \hat{s}_{k,c}(n)$.
- **Vía B (Máscara en STFT):** $M_c(t,f) = \frac{1}{K}\sum_{k=1}^K M_{k,c}(t,f)$, $\widehat{S}_c(t,f) = M_c(t,f)\cdot X_c(t,f)$.
- **Rol en el proyecto:** Línea base (*baseline*) mínima, determinista, sin hiperparámetros libres, reproducible y justa para futuras comparaciones (responde a la Pregunta 6).

#### Variante 2: Media ponderada estática
- Cada entrada $k$ recibe un peso global escalar $w_k \ge 0$ tal que $\sum_{k=1}^K w_k = 1$, compartido entre $L$ y $R$ ($w_{k,L} = w_{k,R} = w_k$) para no introducir asimetrías artificiales de balance estéreo.
- Permite priorizar modelos con mayor fiabilidad global (ej. mayor peso a un RoFormer frente a un modelo secundario) manteniendo una contribución suavizadora de los demás.

#### Variante 3: Ponderación por frecuencia
- Se particiona el eje frecuencial en $B$ subbandas (p. ej. escala sub-graves, graves, medios-graves, presencia vocal, brillo/aire; o bandas Mel/ERB con transición suave entre bandas mediante ventanas coseno solapadas):
  $$w_k(f) = \sum_{b=1}^{B} \alpha_{k,b} \, \phi_b(f), \quad \sum_{b=1}^{B} \phi_b(f) = 1, \quad \sum_{k=1}^K \alpha_{k,b} = 1 \ \forall b$$
- **Justificación acústica en SDV/SDI:**
  - En bajas frecuencias (< 80–120 Hz), casi no hay energía vocal fundamental pero sí bombo/bajo; los modelos basados en waveform o híbridos suelen comportarse mejor allí que algunos modelos espectrales puros.
  - En medios (200 Hz – 4 kHz), reside la mayor densidad vocal y riesgo de bleed mutuo; dominan arquitecturas con alta resolución frecuencial (BS/Mel-Band RoFormer).
  - En altas frecuencias (> 8–10 kHz), se concentra la sibilancia, aire vocal y platillos; es la zona más vulnerable a cancelación de fase si se promedian señales temporales con distinto desfase o a pérdida de aire si se sobrerrecorta.

#### Variante 4: Ponderación por tiempo
- Los pesos varían según frame o segmento temporal $t$: $w_k(t) \ge 0, \sum_k w_k(t) = 1$, con suavizado temporal (p. ej., filtro paso bajo / media móvil exponencial sobre $w_k(t)$) para evitar saltos abruptos.
- **Justificación y límite:** Útil en principio cuando un modelo falla en pasajes de silencio vocal (introducción/outro instrumental puro donde no debería restarse nada en SDI) o en ataques transitorios densos. Sin embargo, si $w_k(t)$ se calcula de forma adaptativa desde la propia señal, **entra en la frontera con la Investigación 3 (Consensos adaptativos y selección)**; dentro de la Investigación 1, la ponderación temporal se limita a esquemas suaves basados en envolvente de pesos predefinidos o consistencia de energía local, dejando los criterios adaptativos complejos de conmutación para la Investigación 3.

#### Variante 5: Ponderación tiempo-frecuencia
- Generalización $w_k(t,f) \ge 0, \sum_k w_k(t,f) = 1$.
- **Observación crítica:** Sin una función de peso analítica suave (p. ej. basada en razón señal-residuo local entre modelos o acuerdo inter-modelo) o un estimador entrenado (como la DNN de Jaureguiberry et al. 2016), definir $w_k(t,f)$ manualmente es intratable por exceso de grados de libertad. Si $w_k(t,f)$ se vuelve dependiente de confianza local o varianza estadística de los modelos, converge conceptualmente con las Investigaciones 3 (adaptativos) y 4 (estadísticos/probabilísticos). Por ello, en Investigación 1 se acota a formular su estructura y señalar que la estimación de $w_k(t,f)$ requiere o bien parametrización reducida o bien los mecanismos de las Investigaciones 3 y 4.

#### Variante 6: Comparación conceptual entre Consenso de Máscaras (Vía B) y Fusión Directa de Señales (Vía A)

| Dimensión | Vía A: Fusión directa de señales ($\sum w_k \hat{s}_k$) | Vía B: Consenso de máscaras ($(\sum w_k M_k) \cdot X$) |
| :--- | :--- | :--- |
| **Manejo de fase** | Promedia señales con sus propias fases estimadas; si difieren en fase, produce cancelación espectral (*combing*/pérdida de agudos). | Usa una **única fase de referencia: la fase del Mix Original** $X_c(t,f)$ (cuando $M \in \mathbb{R}_{\ge 0}$). Inmune a cancelación de fase entre modelos. |
| **Uso de reconstrucción de fase** | Puede aprovechar mejoras de fase si un modelo (p. ej. waveform) estima fase más limpia que la del Mix en interferencias severas. | Limitada a la fase del Mix Original (con máscara real). Solo altera magnitudes al restar $\widehat{S} = M \cdot X$. |
| **Consistencia con resta al Mix** | Si los modelos tienen sesgos de ganancia o offset STFT, $Mix - \sum w_k \hat{s}_k$ puede dejar residuos de polaridad o sobre-sustracción no acotada. | Con $M_{k,c} \in [0, 1]$, $(1 - M_c) \in [0, 1]$ garantiza que $SDV$ y $SDI$ son atenuaciones estrictas del Mix Original sin inversión de fase en ningún bin $(t,f)$. |
| **Mezcla de dominios distintos** | Riesgoso sin verificar alineación temporal exacta y respuesta en fase entre modelo waveform y modelo STFT. | Naturalmente compatible: toda entrada se proyecta sobre la misma rejilla STFT del Mix Original $X_c(t,f)$ antes de promediar máscaras. |
| **Artefactos típicos** | Phasing, pérdida de agudos por suma incoherente, posible filtrado peine. | *Musical noise* residual si la STFT de análisis es muy estrecha, o *bleed* de fase en solapamientos vocal-instrumento extremos. |

---

## 4. Etapa 4 — Análisis de riesgos

1. **Riesgo de cancelación de fase y *comb filtering* (Vía A — Fusión directa):**
   - *Mecanismo:* Al combinar un modelo basado en espectrograma con uno basado en waveform (o dos STFT con distinto *hop/window/padding*), pequeñas diferencias de fase ($\Delta \phi > \pi/3$) atenúan frecuencias altas y transitorios.
   - *Impacto:* Pérdida de brillo/aire vocal en SDV, pérdida de ataque en batería/platillos en SDI.
   - *Mitigación documental:* Preferir consenso de máscaras proyectadas $M^{(proj)}$ o verificar coherencia de fase entre entradas antes de fusionar en onda.

2. **Riesgo de correlación/sesgo entre modelos (Redundancia oculta):**
   - *Mecanismo:* Incluir p. ej. tres variantes casi idénticas de BS-RoFormer y un HTDemucs con media aritmética ($1/4$ cada uno) otorga un peso efectivo de $0.75$ a la familia BS-RoFormer.
   - *Impacto:* El consenso deja de ser diverso; hereda sistemáticamente los mismos fallos de la familia dominante.
   - *Mitigación documental:* Agrupar por familia arquitectónica o medir correlación de errores/residuos entre pares de modelos antes de asignar pesos estáticos.

3. **Riesgo de dilución de detalles o promedio hacia la imperfección (*Bleed averaging*):**
   - *Mecanismo:* En media aritmética, si 1 de cada 3 modelos deja pasar un bleed vocal fuerte en el stem instrumental, el promedio incorpora $1/3$ de ese bleed en $\widehat{S}_{inst}$, reduciendo la limpieza vocal de SDV o instrumental de SDI respecto al mejor modelo en ese pasaje.
   - *Nota:* Esta debilidad es precisamente la motivación para estudiar la **Investigación 2 (Consensos robustos)** y la **Investigación 3 (Selección/adaptativos)**.

4. **Riesgo de inestabilidad temporal y discontinuidades frecuenciales (Variantes 3, 4 y 5):**
   - *Mecanismo:* Cambios bruscos de peso $w_k(f)$ entre bandas adyacentes generan escalones espectrales audibles (efecto EQ artificial o *ringing*); cambios bruscos de $w_k(t)$ entre frames generan modulación/bombeo (*pumping*) o clics.
   - *Mitigación documental:* Exigir particiones suaves (*crossfade* en frecuencia mediante curvas coseno solapadas) y límites máximos de derivada temporal $|\Delta w_k / \Delta t|$.

5. **Riesgo de distorsión de la imagen estéreo (Coherencia L/R):**
   - *Mecanismo:* Si los pesos $w_k$ se adaptaran independientemente en el canal L y en el canal R según energía local, una fuente paneada podría recibir distinto modelo dominante en L que en R, desplazando su posición espacial o alterando el campo reverberante.
   - *Mitigación documental:* En Investigación 1, los pesos $w_k$, $w_k(f)$ y $w_k(t)$ se definen **compartidos entre L y R**, mientras que las estimaciones y máscaras $M_{k,L}, M_{k,R}$ se calculan por separado por canal.

6. **Riesgo de sobre-sustracción y pérdida de *fullness*:**
   - *Mecanismo:* Al derivar $SDV = Mix - \widehat{S}_{inst}$, si $\widehat{S}_{inst}$ sobre-estima energía en la banda vocal, la resta elimina armónicos o cuerpo vocal (*thinness*). Si las máscaras no están acotadas a $[0,1]$ o se suman sin normalizar $\sum w_k = 1$, pueden producirse inversiones locales de fase en la resta.

---

## 5. Etapa 5 — Criterios de evaluación

Las evaluaciones objetivas y auditivas se registrarán **por separado**. Una mejora en una métrica objetiva (p. ej. SDR) **no** implica automáticamente aprobación perceptual.

### 5.1 Métricas objetivas (sin y con referencia, según disponibilidad)

- **Cuando existan mezclas sintéticas de diagnóstico con stems de referencia** (solo como banco de pruebas controlado, no como verdad absoluta de música real):
  - **SDR / SI-SDR** (por canal L y R por separado) para SDV y SDI.
  - **SIR** (medida objetiva de rechazo de interferencia/bleed).
  - **SAR** (medida objetiva de artefactos introducidos por la separación/consenso).
- **Métricas sin referencia (*blind* / sobre música real), siempre calculables:**
  - **Análisis del residuo respecto al Mix Original:** energía relativa y distribución espectral de $R_c = Mix_c - (SDV_c + SDI_c) = \widehat{S}_{inst,c} + \widehat{S}_{voc,c} - Mix_c$. Valores extremos indican sobre-sustracción sistemática (huecos) o sub-sustracción excesiva (bleed retenido).
  - **Coherencia estéreo L/R:** preservación de correlación intercanal, diferencia de nivel interaural (ILD) por bandas y diferencia de fase interaural en comparación con el Mix Original en regiones puramente vocales (para SDV) o puramente instrumentales (para SDI).
  - **Acuerdo y diversidad entre entradas:** correlación cruzada y distancia espectral entre pares $(\widehat{S}_{i,c}, \widehat{S}_{j,c})$ para detectar redundancia de modelos.
  - **Estabilidad temporal y espectral:** detección de discontinuidades de flujo espectral (*spectral flux*) en fronteras de bandas o frames cuando se usan pesos variables.

### 5.2 Criterios de evaluación auditiva (ciega y comparativa)

Para **SDV**:
1. Naturalidad vocal y preservación de timbre (cuerpo en medios-graves, aire/brillo sin sibilancia metálica).
2. Preservación de emoción, micro-dinámica, vibrato y articulación consonántica.
3. Conservación íntegra de la reverberación y espacialidad vocal (colas de reverb naturales, sin cortes abruptos).
4. Ausencia de bleed instrumental (percusión, bajo, guitarras/sintes filtrándose).
5. Ausencia de artefactos de consenso (burbujeo, *phasiness*, filtrado peine).

Para **SDI**:
1. Limpieza vocal: ausencia de voz principal, fantasmas vocales o colas vocales reverberantes residuales.
2. *Fullness* e integridad instrumental: transitorios de batería intactos, graves sólidos, pianos/guitarras sin huecos espectrales en la zona 300 Hz – 4 kHz.
3. Coherencia de escena estéreo y espacialidad instrumental.
4. Ausencia de distorsión o bombeo temporal.

### 5.3 Protocolo de comparaciones controladas (Sección 5 del Plan)

1. **Experimento A (Aislar efecto del algoritmo de consenso):** Fijar un conjunto idéntico de $K$ entradas (ej. 3 modelos vocales y 3 instrumentales diversos) y comparar: mejor modelo individual vs. Variante 1 (aritmética) vs. Variante 2 (ponderada estática) vs. Variante 3 (por bandas) en Vía A (señal) y Vía B (máscara).
2. **Experimento B (Aislar efecto del conjunto de modelos):** Fijar la Variante 1 (media aritmética en Vía B) y variar el conjunto de modelos (misma familia vs. familias diversas; con y sin modelo de waveform).

---

## 6. Etapa 6 — Especificación técnica (Conceptual, sin implementación)

### 6.1 Contrato de entradas e infraestructura común reutilizable (Sección 6)

El módulo de consenso admite un manifiesto de entradas variable, desacoplado de la estructura fija de 15 entradas de motores anteriores:

- **Entrada obligatoria única:** `mix_original` (WAV estéreo 2 canales L/R, PCM float32/int24/int16).
- **Conjunto variable para rama instrumental (para SDV):** `inst_estimates = [{ id, model_name, family, domain_origin, file_path, weight_spec }]`, con $K_{inst} \ge 1$ ($K_{inst} \ge 2$ para consenso).
- **Conjunto variable para rama vocal (para SDI):** `voc_estimates = [{ id, model_name, family, domain_origin, file_path, weight_spec }]`, con $K_{voc} \ge 1$ ($K_{voc} \ge 2$ para consenso).

**Validaciones obligatorias previas al procesamiento (sin alterar el audio):**
1. **Frecuencia de muestreo:** todas las entradas deben tener exactamente el mismo `sample_rate` que `mix_original`. Si difiere, **rechazar con error** (prohibido remuestrear automáticamente, Sección 10).
2. **Canales:** todas las entradas deben ser estéreo (2 canales L/R). Rechazar mono o multicanal (>2).
3. **Longitud:** tolerancia de longitud exacta ($N$ muestras). Si existe discrepancia, rechazar o registrar bloqueo explícito; prohibido aplicar desplazamientos temporales o *time-stretching* ocultos.
4. **Finitud e integridad:** verificar ausencia de `NaN`, `Inf` y silencio digital completo inesperado.
5. **Trazabilidad:** calcular hash SHA-256 de `mix_original`, de cada entrada y del archivo de configuración de pesos/parámetros.

### 6.2 Parámetros del consenso (Investigación 1)

- `branch_sdv` y `branch_sdi` configurables de forma independiente:
  - `fusion_domain`: `"mask_stft"` (Vía B) | `"waveform"` (Vía A temporal) | `"complex_stft"` (Vía A espectral).
  - `mask_extraction_mode` (si Vía B): `"projected_real"` ($M^{(proj)}$) | `"magnitude_ratio"` ($M^{(mag)}$), acotado a $[0, 1]$ (o configurable $[0, M_{max}]$ para pruebas documentadas).
  - `weighting_scheme`: `"arithmetic"` | `"static"` | `"frequency_bands"` | `"time_smooth"`.
  - `stft_params` (si STFT): `n_fft` (ej. 4096), `hop_length` (ej. 1024), `window` (`hann` con condición COLA garantizada para reconstrucción exacta del Mix cuando $M \equiv 0$).
  - `weights`: vector $w_k$ o matriz $w_{k,b}$ validada con $w \ge 0$ y $\sum_k w = 1$ en cada banda/instante.

### 6.3 Secuencia operativa por canal $c \in \{L, R\}$

Para la rama instrumental (derivación de $SDV_c$):
1. Si `fusion_domain == "waveform"`:
   $$\widehat{S}_{inst,c}(n) = \sum_{k=1}^{K_{inst}} w_k \, \hat{s}_{inst,k,c}(n), \qquad SDV_c(n) = x_c(n) - \widehat{S}_{inst,c}(n)$$
2. Si `fusion_domain == "mask_stft"`:
   - Calcular $X_c(t,f) = \text{STFT}\{x_c\}$ y $\widehat{S}_{inst,k,c}(t,f) = \text{STFT}\{\hat{s}_{inst,k,c}\}$ con idéntica ventana y hop.
   - Obtener $M_{inst,k,c}(t,f) \in [0, 1]$ (por proyección o magnitud).
   - Consensuar: $M_{inst,c}(t,f) = \sum_{k=1}^{K_{inst}} w_k(t,f) \, M_{inst,k,c}(t,f)$ (usando los mismos pesos $w_k$ en L y R).
   - Derivar desde el Mix Original:
     $$SDV_c(n) = \text{iSTFT}\Big(\big(1 - M_{inst,c}(t,f)\big) \cdot X_c(t,f)\Big)$$

Para la rama vocal (derivación de $SDI_c$): procedimiento análogo e independiente usando `voc_estimates` y $M_{voc,c}(t,f)$ para obtener:
$$SDI_c(n) = \text{iSTFT}\Big(\big(1 - M_{voc,c}(t,f)\big) \cdot X_c(t,f)\Big)$$

*Verificación de identidad:* Con $M \equiv 0$, $\text{iSTFT}(X_c) \equiv x_c(n)$ a precisión numérica de máquina ($\approx -140\text{ dB}$ en float64 / float32), garantizando que el Mix Original no sufre coloración por la transformada.

### 6.4 Salidas y procedencia

- `SDV.wav` (estéreo L/R, mismo formato/SR que `mix_original`, sin normalización, sin dither, sin limitación).
- `SDI.wav` (estéreo L/R, mismo formato/SR que `mix_original`, sin post-procesado).
- `report.json` de procedencia: hashes de entradas, configuración exacta de ambas ramas, métricas objetivas de residuo $R_c = Mix_c - (SDV_c + SDI_c)$, correlación L/R y estado de validación.

---

## 7. Etapa 7 — Auditoría documental y respuestas a las preguntas centrales

### 7.1 Respuestas explícitas a las preguntas centrales (Sección 11)

1. **¿Cómo establecer pesos sin disponer necesariamente de fuentes originales aisladas?**
   - Existen cuatro mecanismos viables sin *ground truth* por pista:
     - **(a) Ponderación uniforme ($1/K$)** sobre un conjunto curado de modelos arquitectónicamente diversos (evitando duplicar familias).
     - **(b) Priors basados en benchmarks externos + auditoría auditiva propia** sobre un conjunto de validación interno (asignando pesos estáticos o por bandas según desempeño documentado y escuchas ciegas previas).
     - **(c) Ponderación por familia inversa a redundancia**: si se usan varios modelos similares, repartir el peso de la familia entre ellos para no sesgar el promedio.
     - **(d) Criterios ciegos de consistencia local** (acuerdo respecto al Mix Original, ausencia de sobre-sustracción donde $R_c$ diverge, y estabilidad energética), aunque la estimación automática dinámica de pesos sin referencia pertenece principalmente a las Investigaciones 3 y 4.

2. **¿Cómo caracterizar la complementariedad y dependencia entre modelos?**
   - Mediante análisis de la matriz de correlación/covarianza de las diferencias $(\widehat{S}_i - \widehat{S}_j)$ por canal y por subbandas de frecuencia sobre muestras reales, además de clasificar cada entrada por **paradigma arquitectónico** (Transformer de subbandas BS/Mel-RoFormer, CNN dispersa SCNet, Híbrido Waveform+STFT HTDemucs, U-Net STFT MDX23C). Dos modelos de paradigmas distintos con baja correlación de error en bandas críticas aportan complementariedad real; dos checkpoints de la misma arquitectura tienen alta dependencia.

3. **¿Cómo combinar estimaciones provenientes de dominios distintos (waveform vs. espectrograma)?**
   - El análisis documental indica que la **fusión directa en dominio temporal (`avg_wave`)** es vulnerable a cancelación de fase si existen diferencias de retardo o respuesta en fase entre arquitecturas de waveform y de espectrograma. La estrategia más consistente con el principio invariable del proyecto es **proyectar todas las estimaciones en una STFT común sobre el Mix Original mediante máscaras de proyección real $M^{(proj)}_{k,c}$**, consensuar las máscaras y aplicar la máscara resultante al espectro complejo $X_c(t,f)$ del Mix Original. Esta hipótesis deberá someterse a comparación controlada contra `avg_wave` en fase experimental.

4. **¿Qué estrategia conviene para ponderaciones vocales e instrumentales independientes?**
   - Mantener **configuraciones completamente desacopladas**:
     - Para **SDV** (consenso de $\widehat{S}_{inst}$), priorizar modelos cuya estimación instrumental sea conservadora frente a armónicos y reverberación vocal (evitar que restos de voz queden en $\widehat{S}_{inst}$ o que se sustraiga voz como si fuera instrumental) y validar el peso en la banda media-alta (2–10 kHz).
     - Para **SDI** (consenso de $\widehat{S}_{voc}$), priorizar modelos de alta sensibilidad vocal capaces de capturar consonantes, aire y colas vocales (aunque sean algo agresivos) y evaluar el peso en graves (< 150 Hz) para evitar restar energía de bajo/bombo del Mix.

5. **¿Qué riesgos introduce la adaptación temporal o frecuencial?**
   - *En frecuencia:* escalones de ecualización artificial, artefactos de transición (*ringing*) si las bandas no tienen solapamiento suave, y sobreajuste de pesos a géneros musicales concretos.
   - *En tiempo:* bombeo (*pumping*), clics o fluctuaciones audibles de timbre/reverb cuando cambia el modelo dominante en mitad de una frase vocal o cola reverberante. Además, si la adaptación temporal responde a características instantáneas de la señal, deja de ser un promedio ponderado simple y requiere controles de estabilidad propios de la Investigación 3.

6. **¿Qué método constituye una referencia sencilla, reproducible y justa para futuras comparaciones?**
   - Se proponen **dos líneas base complementarias** (una por vía):
     - **Referencia Vía B (Máscaras):** Media aritmética ($w_k = 1/K$) de máscaras proyectadas $M^{(proj)}_{k,c} \in [0, 1]$ en STFT común sobre $X_c(t,f)$, aplicada independientemente en L y R.
     - **Referencia Vía A (Señal):** Media aritmética directa en dominio temporal (`avg_wave`: $w_k = 1/K$) restada de $Mix_c$.
   - Ambas tienen cero parámetros sintonizados ad-hoc, son 100% deterministas y permiten medir objetiva y auditivamente si cualquier ponderación compleja o consenso de las Investigaciones 2–6 aporta una ganancia real que justifique su complejidad.

### 7.2 Lista de auditoría frente a las Reglas Invariables y Sección 10

| Criterio del Plan Maestro | Verificación en Investigación 1 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados siempre del Mix Original (Regla 1) | Cumplido: $SDV = Mix - \widehat{S}_{inst}$ y $SDI = Mix - \widehat{S}_{voc}$ | Conforme |
| Consensos vocal e instrumental independientes (Regla 2) | Cumplido: ramas, entradas y pesos desacoplados | Conforme |
| Cantidad y tipo de modelos/stems variables (Regla 3) | Cumplido: soporta $K_{inst}, K_{voc}$ arbitrarios ($\ge 2$) | Conforme |
| Sin complementariedad forzada ni reconstrucción exacta (Reglas 4–5) | Cumplido: $M_{inst} + M_{voc}$ libre; residuo $R_c$ solo para diagnóstico | Conforme |
| Procesamiento estéreo L/R sin downmix mono (Regla 6) | Cumplido: cálculo por canal $L, R$ con pesos compartidos | Conforme |
| Sin normalización, EQ, limitación, dither, remuestreo ni cambio de fase (Sec. 10) | Cumplido: prohibiciones integradas en validación y especificación | Conforme |
| Sin implementación ni declaración de ganador sin prueba real (Sec. 10) | Cumplido: solo especificación documental | Conforme |

---

## 8. Etapa 8 — Cierre documental (Propuesta para aprobación)

### 8.1 Resumen de estados de los entregables de Investigación 1

- **Investigación documental (Etapa 1):** Completada (`aprobado documentalmente` pendiente de confirmación).
- **Análisis de compatibilidad y Diseño conceptual (Etapas 2–3):** Completados (`aprobado documentalmente` pendiente de confirmación).
- **Análisis de riesgos, Criterios y Especificación técnica (Etapas 4–6):** Completados (`aprobado documentalmente` pendiente de confirmación).
- **Evaluación objetiva y prueba auditiva real sobre música:** **`no ejecutado` / `no evaluado`** (bloqueado intencionalmente por Sección 10 hasta autorización explícita).
- **Implementación de motor:** **`no implementado`** (decisión de arquitectura de 1, 2 o 3 motores aplazada hasta cerrar el resto de investigaciones según Sección 3).

### 8.2 Decisiones registradas

1. Se adopta la **Media aritmética en Vía B (máscaras proyectadas $M^{(proj)} \in [0,1]$ sobre STFT común)** junto con **Media aritmética en Vía A (`avg_wave`)** como el par de referencia base para comparar todas las investigaciones futuras.
2. En consensos por promedio/ponderación, los pesos $w_k$, $w_k(f)$ y $w_k(t)$ se mantendrán **simétricos entre canales L y R** para no distorsionar el campo estéreo del Mix Original, evaluando las estimaciones $L$ y $R$ de forma independiente.
3. La variante 5 (**ponderación tiempo-frecuencia $w_k(t,f)$ libre o aprendida**) queda documentada en su formulación pero se restringe su diseño operativo a lo que resuelvan las **Investigaciones 3 (adaptativos)** y **4 (estadísticos)**, para no introducir heurísticas ad-hoc no justificadas.
4. No se asume la participación obligatoria de modelos *De-Reverb* ni *Karaoke*; su eventual inclusión como entrada en SDV o SDI requiere justificación específica por caso.

### 8.3 Cuestiones abiertas y limitaciones heredadas

- **Sin prueba auditiva ni numérica propia aún:** La superioridad reportada en literatura (Jaureguiberry 2016, Danna-Sep 2021, Solovyev 2023) entre `avg_wave` y `avg_fft` / máscaras se basa en métricas de separación estándar (SDR), no en la calidad perceptual específica de resta al Mix Original ($SDV/SDI$) ni en preservación de reverberación vocal.
- **Limitación intrínseca de los promedios:** Cualquier promedio lineal sigue siendo sensible a modelos atípicos (*outliers* con mucho bleed) y no selecciona dinámicamente el mejor modelo por pasaje; estas dos limitaciones justifican directamente avanzar a la **Investigación 2 (Consensos robustos)** y la **Investigación 3 (Consensos adaptativos y selección)**.
- **Definición final de pesos por banda:** Queda abierta la calibración empírica de $w_k(f)$ hasta que se autoricen experimentos controlados con un conjunto específico de modelos de MVSEP.

---
*Documento listo para revisión y cierre formal de la Investigación 1 antes de iniciar la Investigación 2 — Consensos robustos.*

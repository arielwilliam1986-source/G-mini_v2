# Investigación 6 — Consensos híbridos (exploratoria)

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 6 — Consensos híbridos (exploratoria)  
**Predecesoras cerradas (`aprobado documentalmente`):**  
- Investigación 1 — Promedios y ponderaciones  
- Investigación 2 — Consensos robustos  
- Investigación 3 — Consensos adaptativos y selección  
- Investigación 4 — Consensos estadísticos y probabilísticos  
- Investigación 5 — Fusiones específicas para audio  
**Estado:** **`en investigación`** *(investigación documental y exploratoria inicial; correcciones **H6-01 a H6-07** aplicadas, **no aprobada documentalmente**, pendiente de auditoría técnica independiente; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)*  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, principio de parsimonia y reglas invariables

De acuerdo con la **Estrategia Opción C** (Sección 3), el **Principio arquitectónico invariable** (Sección 2), la definición específica de **Investigación 6** (Sección 4) y los **Límites y controles** (Sección 10) del Plan maestro:

1. **Carácter exploratorio y no obligatorio de la hibridación (Sección 4 del Plan Maestro):**
   - La Investigación 6 **no asume** que combinar dos o más familias de consenso sea necesariamente superior a emplear un método individual de las Investigaciones 1 a 5.
   - No se considera una obligación ni una familia cerrada preexistente: **todo diseño híbrido propuesto debe justificar explícitamente qué aporta cada etapa, qué riesgos o complejidad introduce y por qué —o bajo qué condiciones concretas— superaría o no a una solución más simple**.
   - Si en futura evaluación experimental controlada una variante simple iguala o supera perceptualmente a un diseño híbrido, el principio de parsimonia exige conservar la solución simple.
2. **Reglas acústicas invariables del proyecto SDV-SDI:**
   - **Derivación directa desde el Mix Original:**
     $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
   - **Independencia entre ramas:** `branch_sdv` (consenso instrumental) y `branch_sdi` (consenso vocal) permanecen completamente desacopladas; pueden usar familias, hibridaciones o soluciones simples distintas, así como distintos conjuntos y cardinalidades de modelos ($K_{inst}, K_{voc}$).
   - **No complementariedad forzada:** prohibido acoplar denominadores entre ramas o exigir $M_{inst} + M_{voc} = 1$ o $SDV + SDI = Mix$.
   - **Procesamiento estéreo independiente L/R:** todo análisis de descriptores, matrices, pesos y síntesis se realiza por separado para $c \in \{L, R\}$ (prohibido el *downmix* mono o el intercambio destructivo entre canales).
   - **Protección prioritaria de detalles musicales minoritarios legítimos:** ninguna composición híbrida debe encadenar etapas que castiguen reiteradamente consonantes, respiraciones, transitorios o colas de reverberación presentes en una minoría de modelos.
3. **Límites estrictos respetados:**
   - Trabajo **exclusivamente documental y exploratorio**: **no** se implementan motores, **no** se modifican los motores archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2), **no** se ejecutan separaciones ni pruebas sobre audio real, **no** se fijan valores empíricos arbitrarios como calibrados y **no** se declara ganador ningún método o arquitectura híbrida.

---

## 1. Etapa 1 — Investigación documental, paradoja de la complejidad y análisis crítico de hibridaciones

### 1.1 Revisión crítica de la bibliografía verificada sobre combinación multi-etapa y parsimonia

La literatura científica en combinación de estimadores, aprendizaje automático y separación de fuentes aporta resultados clave que obligan a analizar la hibridación con extremo escepticismo técnico:

1. **Paradoja de la complejidad frente a combinaciones simples (*Forecast Combination Puzzle*):**
   - **Clemen, R. T. (1989).** *Combining forecasts: A review and annotated bibliography.* International Journal of Forecasting, 5(4), 559–583. DOI: [10.1016/0169-2070(89)90012-5](https://doi.org/10.1016/0169-2070(89)90012-5); y **Timmermann, A. (2006).** *Forecast Combinations.* En *Handbook of Economic Forecasting*, Vol. 1, pp. 135–196.
     - *Demostrado en las fuentes:* Un promedio simple o ponderado fijo con cero o pocos parámetros estimados posee **varianza de estimación nula o mínima**. Por el contrario, esquemas más sofisticados que estiman múltiples pesos, covarianzas o parámetros de adaptación desde muestras finitas o entornos no estacionarios inyectan **error de muestreo en los propios pesos**, provocando frecuentemente que el método complejo rinda **peor fuera de muestra** que el promedio simple.
     - *Implicación crítica para Investigación 6:* Apilar etapas paramétricas de Inv. 3, Inv. 4 e Inv. 5 multiplica el número de hiperparámetros y cantidades estimadas localmente; sin una ganancia estructural ortogonal genuina, la hibridación añade varianza de estimación y fragilidad de calibración.

2. **Apilamiento jerárquico (*Stacked Generalization*) vs. riesgo de fuga y sobreajuste:**
   - **Wolpert, D. H. (1992).** *Stacked Generalization.* Neural Networks, 5(2), 241–259. DOI: [10.1016/S0893-6080(05)80023-1](https://doi.org/10.1016/S0893-6080(05)80023-1); y **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions.* Bayesian Analysis, 13(3), 917–1007.
     - *Demostrado en las fuentes:* Combinar modelos o reglas en dos niveles mediante un meta-combinador puede reducir el sesgo generalizador respecto a modelos individuales **únicamente cuando** el meta-nivel se entrena o valida sobre predicciones estrictamente fuera de muestra (*out-of-fold* / *PSIS-LOO*) con datos etiquetados.
     - *Limitación crítica para SDV-SDI:* En inferencia ciega sobre canciones nuevas no existe verdad conocida ($S_c$) para ajustar meta-pesos por canción; por tanto, cualquier segunda etapa en modo ciego no puede aprender fiabilidad absoluta y debe restringirse a regularización determinista, análisis del Mix Original o descuento estructural de redundancia.

3. **Híbridos secuenciales documentados en separación de fuentes (*Blending + Wiener* y *Multi-Domain + Gating*):**
   - **Uhlich, S., Porcu, M., Giron, F., Enenkl, M., Kemp, T., Takahashi, N., & Mitsufuji, Y. (2017).** *Improving Music Source Separation Based on Deep Neural Networks Through Data Augmentation and Network Blending.* IEEE ICASSP 2017, pp. 261–265; y **Nugraha, A. A., Liutkus, A., & Vincent, E. (2016).** *Multichannel Audio Source Separation with Deep Neural Networks.* IEEE/ACM TASLP, 24(10), 1652–1664.
     - *Demostrado en las fuentes:* Uhlich et al. (2017) implementan en DSD100 un híbrido de dos etapas: (i) combinación lineal ponderada (Inv. 1) de salidas espectrales de redes diversas (FFNN + LSTM), seguida de (ii) filtrado de Wiener multicanal (Inv. 4 / LGM), observando mejora en SDR respecto a las redes individuales y a la mezcla sin posfiltrado dentro de su protocolo supervisado.
     - *Limitación crítica para SDV-SDI:* Los modelos MVSEP externos no entregan PSDs calibradas de todas las fuentes competidoras sino stems WAV individuales; trasladar esa segunda etapa a una atenuación de Wiener basada en varianza inter-modelo arriesga apagar colas de reverberación vocal en SDV, además de que acoplar PSDs de voz e instrumento violaría la Regla Invariable 4 (no complementariedad forzada).
   - **Jaureguiberry, X., Vincent, E., & Richard, G. (2016).** *Fusion Methods for Speech Enhancement and Audio Source Separation.* IEEE/ACM TASLP, 24(7), 1266–1279; **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR MDX 2021; **Défossez, A. (2021).** *Hybrid Spectrogram and Waveform Source Separation.* ISMIR MDX 2021; y **Rouard, S., Massa, F., & Défossez, A. (2023).** *Hybrid Transformers for Music Source Separation.* IEEE ICASSP 2023.
     - *Demostrado en las fuentes:* Confirman la complementariedad física entre representaciones temporales (transitorios/graves) y espectrales (armónicos/medios-agudos) y el valor de pesos variantes en el tiempo cuando las arquitecturas se especializan por región.
     - *Limitación crítica para SDV-SDI:* Los ensambles publicados miden SDR en separación directa de stems, no sustracción dual independiente $Mix - \widehat{S}$ con preservación de reverberación estéreo L/R.
   - **Ko, A. H.-R., Sabourin, R., & Britto Jr., A. S. (2008).** *From dynamic classifier selection to dynamic ensemble selection.* Pattern Recognition, 41(5), 1718–1731; **Britto Jr., A. S., Sabourin, R., & Oliveira, L. E. S. (2014).** *Dynamic selection of classifiers — A comprehensive review.* Pattern Recognition, 47(11), 3665–3680; **Huber, P. J. (1964)**; **Ledoit, O., & Wolf, M. (2004)**; **Le Roux, J., et al. (2008, 2010)**; **Ephraim, Y., & Malah, D. (1984)**; **Cappé, O. (1994)**; **FitzGerald, D. (2010)**; **Driedger, J., et al. (2014)**; **Torcoli, M., Kastner, T., & Herre, J. (2021).**
     - *Demostrado y límite conjunto:* *Dynamic Ensemble Selection* (DES) combina una etapa de selección dinámica de subconjunto (Inv. 3) con una etapa de agregación interna (Inv. 1/Inv. 2), pero en audio ciego carece de etiquetas locales de competencia y está restringido por consistencia STFT, suavidad temporal contra *musical noise* y brecha entre métricas objetivas y percepción humana.

### 1.2 Síntesis estructural de las Familias 1 a 5: qué aporta cada una y qué problema deja abierto

Para evaluar si alguna hibridación está técnicamente justificada, primero se contrastan las capacidades y puntos ciegos exactos establecidos en las Investigaciones 1 a 5:

| Familia cerrada | Eje funcional que resuelve | Fortaleza principal documentada | Limitación estructural que deja abierta sin otra familia |
| :--- | :--- | :--- | :--- |
| **Inv. 1 — Promedios y ponderaciones** | **Agregación lineal estática / por banda** | Cero sobreajuste dinámico; preserva detalles minoritarios en proporción a $w_k$; referencia justa y estable | Punto de ruptura $0$ ante fallo severo aislado; si hay $K-1$ clones redundantes, sobre-vota la familia repetida; pesos ciegos al régimen temporal |
| **Inv. 2 — Consensos robustos** | **Resistencia marginal a atípicos** | Limpia errores extremos aislados (p. ej. ráfagas de *bleed* de $1$ modelo) en mediana/Huber | Confunde desacuerdo estadístico con error acústico (riesgo alto sobre reverberación o consonantes minoritarias); ciego a clones mayoritarios; requiere $K \ge 3$ |
| **Inv. 3 — Adaptativos y selección** | **Enrutamiento contextual por régimen del Mix** | Adapta pesos según transitorios/armónicos/actividad vocal del Mix sin votar por mayoría; admite $K \ge 2$ | No descuenta automáticamente modelos clones redundantes en su *prior* $\pi_k(b)$; sensible a falsos positivos/negativos de $a_{\text{voc}}$ o HPSS y a cambios bruscos |
| **Inv. 4 — Estadísticos y probabilísticos** | **Estructura de covarianza, redundancia y regularización** | Descuenta clones arquitectónicos ($\widehat{\mathbf{R}}_{\text{reg},c}$ en 1B); encoge con seguridad hacia $\boldsymbol{\pi}(b)$ (2B) | Modo común $\parallel \mathbf{1}$ inobservable en inferencia ciega; no decide por sí mismo cuándo priorizar transitorios vs. armónicos del Mix; Wiener/L2 arriesga apagar colas |
| **Inv. 5 — Fusiones específicas para audio** | **Física de la representación y dominio de fusión** | Controla fase, consistencia STFT ($\delta_{\text{STFT}}$), cancelación ($\rho_{\text{cancel}}$), compuertas $|X_c|\to 0$ y separación multi-resolución onda/STFT | Define **sobre qué objeto matemático se opera** (`waveform`, `complex_stft`, `soft_mask_proj`, `log_ratio`, `multi_res_subband`), pero **no** determina los pesos $w_k$ ni corrige redundancia o *outliers* |

### 1.3 Diagnóstico de combinaciones híbridas: ejes ortogonales legítimos vs. anti-patrones

Del cruce de la tabla anterior se deduce una distinción fundamental: **la mayoría de las combinaciones ingenuas entre Inv. 1–5 son redundantes o destructivas, pero tres arquitecturas híbridas intra-rama por ejes ortogonales poseen justificación técnica verificable (sujeta a validación auditiva futura), junto con un patrón de especialización asimétrica entre ramas a nivel de sistema**:

#### A. Tres arquitecturas híbridas intra-rama con justificación técnica ortogonal (explorables por ablación)
1. **Eje Ortogonal H1 — Selección de Dominio/Subbanda (Inv. 5) $\times$ Regla de Ponderación (Inv. 1 o Inv. 3):**
   - *Por qué existe necesidad real:* Inv. 5 demostró que modelos temporales (*waveform*) y modelos espectrales (*RoFormer/SCNet*) tienen fortalezas físicas en rangos distintos y que una STFT única obliga a equilibrar el compromiso tiempo-frecuencia entre **resolución temporal** ($\Delta t$) y **resolución frecuencial** ($\Delta f$). Sin embargo, Inv. 5 por sí sola no asigna qué modelos pesan más en cada subbanda o régimen temporal.
   - *Qué aporta cada etapa:* Inv. 5 define la descomposición por subbandas/multi-resolución compatible (asignando ventanas STFT largas de $\Delta f$ fino a bajas frecuencias y armónicos densos, y ventanas STFT más cortas de $\Delta t$ fino o ramas en dominio temporal alineadas a frecuencias altas y eventos transitorios); Inv. 1 aporta pesos estáticos por banda ($\pi_k(b)$) de mínima varianza, o Inv. 3 modula esos pesos según transitoriedad $p_{\text{perc},c}(t,b)$ dentro de cada banda.
   - *Nota metodológica:* Toda arquitectura de Inv. 1–4 ya opera necesariamente sobre una representación de Inv. 5; lo que hace híbrida a **H1** es combinar **bancos complementarios de distinta resolución tiempo-frecuencia o dominio** (Inv. 5 `multi_res_subband`) con un esquema de ponderación adaptado por banda o régimen (Inv. 1/Inv. 3).

2. **Eje Ortogonal H2 — Descuento Estructural de Redundancia por Macro-Ventana (Inv. 4 Mod. 1B) $\rightarrow$ Enrutamiento Contextual Suave (Inv. 3):**
   - *Por qué existe necesidad real:* En Inv. 3, el punto de anclaje $\pi_k(b)$ entra multiplicativamente en el *softmax*: si el usuario aporta $K=4$ modelos donde $3$ son variantes muy correlacionadas de una misma familia y $1$ es un modelo diverso (p. ej. un modelo *waveform*), Inv. 3 por sí solo parte de un *prior* uniforme $\pi_k=1/4$ que otorga $75\%$ del voto base al bloque redundante. Inversamente, Inv. 4 Mod. 1B por sí solo descuenta clones por ventana larga $(m,b)$, pero es ciego a si en el instante $t$ hay un golpe de batería o una sílaba vocal sostenida.
   - *Qué aporta cada etapa:*
     - **Etapa 1 (Inv. 4 Mod. 1B, lenta / macro-ventana):** Calcula $\widehat{\mathbf{R}}_{\text{reg},c}(m,b)$ sobre diferencias centradas y genera pesos estructurales anti-redundancia $\boldsymbol{\pi}_c^{\text{eff}}(m,b) \in \Delta_{K,w_{\min}}$ regulados por $\alpha_{\text{red},c}(m,b) \in [0,1]$ **sin penalizar varianza del disidente**, equilibrando el peso del bloque redundante frente al modelo diverso.
     - **Etapa 2 (Inv. 3 Mod. 1, rápida / contextual):** Toma $\boldsymbol{\pi}_c^{\text{eff}}(m,b)$ como *prior* estructural actualizado por macro-ventana en el *softmax* mix-driven ($\log \pi_{k,c}^{\text{eff}} + \beta \tilde{S}_{k,c}$) con suavizado $\lambda_t$.
     - **Etapa 3 (Inv. 5):** Aplica los pesos finales $w_{k,c}(t,f)$ en una única representación coherente (`soft_mask_proj`, `complex_stft` o `multi_res_subband`).
   - *Comportamiento de degradación limpia:* Si $\text{ESS}_{\text{diff}}$ indica alta diversidad, si ocurre `zero_discrepancy_consensus`, si falla la estimación estadística o si $K < 4$, se fija $\alpha_{\text{red},c} = 0$, reduciéndose exactamente a Inv. 3 puro.

3. **Eje Ortogonal H3 — Filtrado Contextual de Competencia (Inv. 3 DES) $\rightarrow$ Agregación Convexa o Huber Suave (Inv. 1 / Inv. 2):**
   - *Por qué existe necesidad real:* Inv. 2 (Huber/mediana) aplicado a todos los modelos puede atenuar o descartar un detalle minoritario si la mayoría falla, mientras Inv. 3 DES seleccionado sobre $M_{\text{top}}$ modelos puede aún contener un pico de artefacto puntual dentro de los modelos preseleccionados cuando $|\mathcal{C}_c(t,b)| \ge 3$.
   - *Qué aporta cada etapa:*
     - **Etapa 1 (Inv. 3 DES):** Excluye únicamente modelos con incompatibilidad física/contextual respecto al Mix (por ejemplo $e^{\text{sil}}$ o $e^{\text{proj}}$ elevado con perfiles declarados), manteniendo $\mathcal{C}_c(t,b)$ con piso de retención.
     - **Etapa 2 (Inv. 1 o Inv. 2 Huber suave):** Si $|\mathcal{C}_c| \le 2$, promedia linealmente (Inv. 1) —porque Inv. 2 es inválido con $K=2$—; si $|\mathcal{C}_c| \ge 3$, puede evaluarse si una variante **Huber IRLS suave** acotada sobre $\mathcal{C}_c$ (con escala protegida $\hat{\sigma}_c \ge \sigma_{\min,c}$ y **sin** pesos redescendentes nulos) atenúa un fallo aislado residual mejor que la media lineal dentro del subconjunto competente.

#### B. Especialización asimétrica entre ramas (`branch_sdv` $\neq$ `branch_sdi`, nivel de sistema SDV-SDI)
- **Clasificación arquitectónica correcta (Regla Invariable 2):** A diferencia de H1, H2 y H3 (que combinan etapas dentro de una misma rama), la especialización asimétrica entre `branch_sdv` y `branch_sdi` **no constituye una cuarta arquitectura híbrida secuencial (`H4`)**, sino una propiedad de composición a nivel del sistema dual SDV-SDI. Cada rama selecciona su propia topología de forma autónoma (una familia simple de Inv. 1–5 o una de las arquitecturas H1–H3) según su objetivo acústico: por ejemplo, una ruta conservadora preservadora de fase/aire en `branch_sdv` (p. ej. Inv. 1/Inv. 3 sobre `soft_mask_proj` o `multi_res_subband`) frente a una ruta con mayor control de residuos en `branch_sdi` (p. ej. Inv. 3 con compuerta $a_{\text{voc}}$ conservadora o exploración acotada de `log_ratio_geom` con piso alto). Al permanecer completamente desacopladas, el riesgo de propagación de errores entre SDV y SDI es **cero**.

#### C. Anti-patrones híbridos explícitamente desaconsejados o prohibidos
| Anti-patrón híbrido | Por qué es erróneo, redundante o destructivo | Consecuencia esperada en SDV-SDI |
| :--- | :--- | :--- |
| **AP-1: Doble o triple supresión en cascada** (`Mediana/Tukey Inv. 2` $\to$ `Wiener Inv. 4` $\to$ `Log-ratio sin piso Inv. 5`) | Tres mecanismos independientes castigan cualquier celda donde un modelo diverja o tenga baja amplitud | Borrado severo e irreversible de respiraciones, sibilancias, aire y colas de reverberación en SDV |
| **AP-2: Reutilización circular / doble conteo** (`Acuerdo Inv. 2/4` $\to$ `Prior Bayesiano conjugado Inv. 4 Mod. 2A`) | Confunde desacuerdo empírico inter-modelo con independencia estadística o *prior* externo independiente | Falsa sobreconfianza ($\sigma_{\text{post}}^2 \to 0$) y amplificación de sesgos mayoritarios |
| **AP-3: Uso indiscriminado de Inv. 2 robusto con $K=2$ o con $K=3$ de calidad heterogénea** | Con $K=2$, Inv. 2 degenera en media o no identifica atípicos. Con $K=3$ heterogéneo ($2$ inferiores que mutilan un detalle + $1$ superior que lo preserva), los estimadores no actúan igual: **`median`** descarta el extremo minoritario (punto de ruptura 1/3); **`tukey_biweight`** es redescendente y puede asignarle **peso nulo** ($w_k^{(T)}=0$, especialmente si $\text{MAD}=0$ fuerza $\hat{\sigma}=\sigma_{\min}$); en cambio, **`huber_irls`** es no redescendente ($w_k^{(H)} > 0$ siempre) y **no expulsa sistemáticamente** al disidente, aunque lo atenúa según $\delta/|u|$. | Riesgo **condicionado** de pérdida o atenuación de detalles legítimos (consonantes, transitorios, reverberación) cuando solo $1$ de $3$ modelos los conserva; no ocurre cuando el error aislado está en un modelo inferior y el superior coincide con la mayoría central |
| **AP-4: Encadenar múltiples suavizados o pesos dinámicos rápidos de Inv. 3 + Inv. 4 en `"waveform"` muestra-a-muestra** | A pesos dados, $\sum_k w_{k,c}(n)\hat{s}_{k,c}(n)$ define un operador **lineal variante en el tiempo (LTV)** (y no lineal globalmente cuando los pesos dependen de la señal); por tanto, **no viola necesariamente la linealidad puntual**, sino la **invarianza temporal (LTI)** y la suavidad de la envolvente, y carece de selectividad frecuencial | **Modulación de amplitud** generadora de bandas laterales y aspereza tímbrica, **discontinuidades y clics** si hay saltos por bloque sin *crossfade*, y **pérdida de coherencia de fase / filtrado peine (*comb filtering*)** ante micro-desfases dependientes de la frecuencia |
| **AP-5: Cualquier acoplamiento SDV $\leftrightarrow$ SDI** (usar $\widehat{S}_{voc}$ para normalizar $\widehat{S}_{inst}$ o viceversa) | Viola las Reglas Invariables 1, 2, 4 y 5 del Plan Maestro | Impone complementariedad forzada $M_{inst}+M_{voc}=1$ y propaga errores entre ramas |

---

## 2. Etapa 2 — Análisis de compatibilidad y matriz de decisión "Híbrido vs. Solución Simple"

### 2.1 Compatibilidad por cardinalidad de entradas ($K_{inst}, K_{voc}$)

| Cardinalidad acreditada por rama | ¿Qué híbridos intra-rama son viables? | Qué está prohibido o bloqueado | Alternativa simple preferida por defecto |
| :--- | :--- | :--- | :--- |
| **$K = 1$** | Ninguno (*passthrough*) | Toda combinación de consenso | Modelo único directo |
| **$K = 2$** | Únicamente **H1** (`multi_res_subband` + Inv. 1 o Inv. 3 si hay complementariedad declarada onda/espectro) | Inv. 2 (degenera en media), Inv. 4 en modo ciego (subdeterminado), **H2** y **H3** | **Inv. 1** (Media aritmética o ponderada estática/por banda en `soft_mask_proj`, `complex_stft` o `waveform`) |
| **$K = 3$** | **H1** plenamente viable; **H3** solo con media lineal (Inv. 1) o Huber suave no redescendente con $\sigma_{\min}>0$ si $|\mathcal{C}_c|=3$ | **H2** (sin redundancia de $K \ge 4$); en Inv. 2, evitar `tukey_biweight` y $\text{MAD}=0$ sin piso; precaución en `median` con calidad heterogénea | **Inv. 1** o **Inv. 3** simple (enrutamiento por banda/régimen sin capa estadística extra) |
| **$K \ge 4$** | **H1, H2, H3** técnicamente compatibles (con tope $\le 2$ etapas algorítmicas + $1$ dominio) | Prohibidos los anti-patrones **AP-1 a AP-5** | Mantener **Inv. 1 / Inv. 3 / Inv. 4** individual salvo ganancia demostrada por ablación |

*(Nota de sistema: la especialización asimétrica entre ramas `branch_sdv` $\neq$ `branch_sdi` es compatible con cualquier combinación de cardinalidades $K_{inst}, K_{voc} \ge 1$ al configurarse ambas ramas de forma independiente, sin constituir una cuarta topología híbrida intra-rama).*

### 2.2 Compatibilidad entre representaciones de audio (Inv. 5) y etapas algorítmicas híbridas

| Representación (Inv. 5) | Compatible con H1 (Multi-resolución) | Compatible con H2 (Inv. 4 $\to$ Inv. 3) | Compatible con H3 (DES $\to$ Inv. 1/2) | Restricción técnica obligatoria |
| :--- | :--- | :--- | :--- | :--- |
| **`waveform`** (Vía A temporal) | Rama temporal o subbanda transitoria alineada dentro de H1 (nunca como ventana STFT corta para graves) | Solo por **macro-segmentos largos** ($T_{\text{seg}} \ge 1\text{ s}$) con *crossfade* largo | Solo DES por macro-segmentos + suma lineal (prohibido Huber muestra-a-muestra) | Prohibida conmutación abrupta sin *crossfade* o variación rápida muestra-a-muestra de pesos |
| **`complex_stft`** (Vía A compleja) | Subbandas espectrales dentro de H1 | **Sí** (pesos reales $w_k \in \Delta_K$ suavizados en $(t,b)$) | **Sí** (usar media lineal o Huber complejo sobre $\|Z_k - \theta\|_2$, nunca mediana real/imag separada) | Sujeta a cancelación inter-modelo ($\rho_{\text{cancel}}$) si $|\Delta\phi| > 90^\circ$ y a $\delta_{\text{STFT}}$ |
| **`soft_mask_proj` / `soft_mask_mag`** (Vía B) | **Sí** (bajas/armónicos o subbandas altas según banco) | **Sí** (entorno más estable numéricamente) | **Sí** (ordenamiento bien definido en $[0,1]$) | Hereda aproximación $\angle X_c$, pérdida de cuadratura en $M^{(proj)}$ y $\delta_{\text{STFT}}$ |
| **`log_ratio_geom`** (Inv. 5 acotado) | Exploratorio en `branch_sdi` únicamente | **Condicionado:** evitar con $w_{\min}$ muy bajo por veto multiplicativo | **No recomendado** con Huber/mediana (riesgo de doble supresión tipo AP-1) | Requiere pisos $\varepsilon_{\text{num}}, \varepsilon_{\text{den}}, E_{\text{floor}}$ altos; desaconsejado en SDV |
| **`multi_res_subband`** (Inv. 5) | **Núcleo nativo de H1** | **Sí** (calculando $\widehat{\mathbf{R}}_{\text{reg},c}$ y pesos por subbanda dentro de cada banco) | **Sí** (por subbanda dentro de cada banco) | Verificar NOLA, retardo diferencial nulo y continuidad en zonas de cruce |

### 2.3 Criterios explícitos para preferir una solución simple sobre un híbrido

Una arquitectura **simple** (una única familia de Inv. 1 a Inv. 5) **debe preferirse** automáticamente frente a cualquier diseño híbrido cuando se cumpla cualquiera de estas condiciones:
1. **Ausencia de redundancia arquitectónica real:** Si el conjunto de modelos ya es diverso ($K \le 3$ arquitecturas distintas, o $\text{ESS}_{\text{diff}}$ cercano a $K-1$), añadir la Etapa 1 de descuento de redundancia (**H2**) añade ruido de estimación matricial sin beneficio real (*Timmermann, 2006*).
2. **Ausencia de especialización por régimen o metadatos de perfil ($\Phi_k = 0$):** Si los modelos tienen comportamiento estacionario homogéneo a lo largo del tema y carecen de perfiles diferenciados por subbanda/transitorio, la capa adaptativa de Inv. 3 no aporta enrutamiento informado y conviene quedarse en **Inv. 1** (pesos estáticos/por banda) o **Inv. 4 Mod. 1B** simple.
3. **Ausencia de anomalías aisladas confirmadas:** Si las estimaciones individuales no presentan picos erráticos localizados ni fallos de seguimiento intermitentes, añadir IRLS robusto (Inv. 2) dentro de **H3** incrementa coste y riesgo sobre detalles finos frente a la agregación lineal de Inv. 1.
4. **Falta de $\mathcal{D}_{\text{cal}}$ representativo para meta-combinación:** Ningún híbrido que dependa de pesos calibrados *offline* (p. ej. *Stacking* + Wiener) debe usarse en inferencia ciega sobre géneros o mezclas fuera de distribución; en modo ciego sin calibración verificada prevalecen formulaciones conservadoras con menor cantidad de hiperparámetros libres.
5. **Regla de ablación negativa:** Si en pruebas auditivas controladas el híbrido no produce una mejora clara, repetible y libre de nuevos artefactos respecto al mejor componente individual de Inv. 1–5, se rechaza el híbrido.

---

## 3. Etapa 3 — Diseño conceptual de arquitecturas híbridas acotadas

### 3.1 Flujo conceptual desacoplado por rama y canal (Reglas Invariables 1–6)

    MIX ORIGINAL x_L(n), x_R(n)  ──► Descriptores de solo lectura (por canal L y R aparte)
           │
           ├───────────────────────────────────────────────────────────┐
           ▼                                                           ▼
    ┌──────────────────────────────────────────┐   ┌──────────────────────────────────────────┐
    │ RAMA INSTRUMENTAL (branch_sdv)           │   │ RAMA VOCAL (branch_sdi)                  │
    │ Canales L y R estrictamente autónomos    │   │ Canales L y R estrictamente autónomos    │
    │ Entradas: S_inst_1 .. K_inst (acredit.)  │   │ Entradas: S_voc_1 .. K_voc (acreditadas) │
    │                                          │   │                                          │
    │ Selector de topología independiente:     │   │ Selector de topología independiente:     │
    │  • Ruta Simple (Inv. 1 / 2 / 3 / 4 / 5)  │   │  • Ruta Simple (Inv. 1 / 2 / 3 / 4 / 5)  │
    │  • ó Híbrido Acotado (H1, H2 o H3)       │   │  • ó Híbrido Acotado (H1, H2 o H3)       │
    │    [máx. 2 etapas algorítmicas + dom.]   │   │    [máx. 2 etapas algorítmicas + dom.]   │
    └──────────────────┬───────────────────────┘   └──────────────────┬───────────────────────┘
                       │ S_inst_hat_c                                 │ S_voc_hat_c
                       ▼                                              ▼
            SDV_c = Mix_c - S_inst_hat_c                   SDI_c = Mix_c - S_voc_hat_c
          (c in {L, R}, sin acoplar a SDI)               (c in {L, R}, sin acoplar a SDV)

*(La especialización asimétrica a nivel de sistema surge de elegir de manera independiente la topología simple o híbrida `H1`/`H2`/`H3` de `branch_sdv` y de `branch_sdi`, sin constituir una cuarta topología intra-rama).*

### 3.2 Formulación matemática precisa de las tres arquitecturas híbridas candidatas

En todas ellas, cada canal $c \in \{L, R\}$ se calcula de forma autónoma, las representaciones físicas respetan la compuerta $E_{\text{floor}}$ de Inv. 5 y las salidas finales se obtienen estrictamente por resta al Mix Original:

#### Arquitectura H1 — Fusión Multi-Resolución por Subbandas con Ponderación por Banda/Régimen (`h1_domain_subband_adaptive`)
- **Combinación de familias:** Inv. 5 (`multi_res_subband`) + Inv. 1 (pesos por banda $\boldsymbol{\pi}(b)$) o Inv. 3 (pesos suaves dependientes del régimen $w_{k,c}(t,b)$).
- **Principio físico tiempo-frecuencia (diferenciación $\Delta f$ vs. $\Delta t$):**
  Por el límite de incertidumbre de Gabor ($\Delta t \cdot \Delta f \ge \frac{1}{4\pi}$), una STFT con longitud de ventana $N_{\text{fft}}$ presenta resolución frecuencial $\Delta f = f_s / N_{\text{fft}}$ y resolución temporal $\Delta t \propto N_{\text{fft}} / f_s$. En consecuencia:
  - **Ventana larga ($N_{\text{fft}}$ grande):** otorga **alta resolución frecuencial** ($\Delta f$ pequeño) y **baja resolución temporal** ($\Delta t$ grande). Es la asignación físicamente adecuada para **bajas frecuencias y zona armónica fundamental densa**, donde los parciales graves están muy próximos en Hz y una ventana corta los mezclaría.
  - **Ventana corta ($N_{\text{fft}}$ pequeña) o rama en dominio temporal (`waveform`):** otorga **alta resolución temporal** ($\Delta t$ pequeño, o sin cuantización STFT fija en el caso temporal) a costa de **menor resolución frecuencial** ($\Delta f$ mayor). Es adecuada para **frecuencias medias-altas / altas y ataques transitorios breves** (percusión aguda, sibilancias, consonantes), evitando *temporal smearing* y pre-eco; **no** debe asignarse automáticamente una STFT de ventana corta a las bajas frecuencias.
- **Bancos complementarios y condiciones de síntesis (sin fijar parámetros empíricos arbitrarios):**
  Cada entrada acreditada $\hat{s}_{k,c}(n)$ y el Mix $x_c(n)$ se descomponen en $R \ge 2$ bancos complementarios definidos mediante un banco de filtros de análisis-síntesis $H_r(\omega)$ con suma exacta en reconstrucción lineal o compensación de fase lineal (y longitudes de ventana / frecuencias de cruce tratadas como hiperparámetros **pendientes de calibración en E1**, sin prefijar valores empíricos):
  1. *Descomposición multi-resolución STFT por rango frecuencial:* banco $r=1$ con ventana STFT larga ($\Delta f$ fino) sobre subbandas bajas y armónicas fundamentales; bancos $r \ge 2$ con ventanas STFT progresivamente más cortas ($\Delta t$ fino) sobre subbandas medias-altas y altas.
  2. *Alternativa híbrida tiempo-espectro (opcional en E1):* separar una banda o componente transitoria en dominio temporal (`waveform` sin cuantización STFT fija) mediante filtro de fase lineal / retardo compensado, combinada con bancos STFT en las subbandas restantes.
  - **Condiciones obligatorias de síntesis:** (i) en cada banco STFT, cumplimiento estricto de la condición **NOLA** con cobertura completa de tramas y `istft_unmodified_roundtrip_check == true` sobre la señal sin modificar; (ii) ausencia o compensación exacta de retardo diferencial de grupo entre bancos de distinta resolución; (iii) suma unitaria continua en las zonas de cruce ($\sum_{r=1}^R H_r(\omega) = 1$ en fase lineal, o pareja de potencia $|H_1(\omega)|^2+\dots+|H_R(\omega)|^2=1$ con filtros de síntesis conjugados/alineados), verificando $\sum_{r=1}^R x_c^{(r)}(n) = x_c(n)$ antes de ponderar; y (iv) registro de $\delta_{\text{STFT}}$ tras modificar pesos.
- **Ponderación dentro de cada banco $r$ y subbanda $b \in \mathcal{B}_r$:**
  - En modo base (**H1a**, Inv. 5 + Inv. 1): se aplican pesos estáticos por subbanda $\pi_k(b) \in \Delta_K$ sobre la representación asignada al banco (`soft_mask_proj`, `complex_stft` o `waveform` en rama temporal alineada).
  - En modo adaptativo (**H1b**, Inv. 5 + Inv. 3): se modulan los pesos mediante el *softmax* consistente con *prior* de Inv. 3:
    $$\tilde{w}_{k,c}^{(r)}(t,b) = \frac{\pi_k(b)\exp\big(\beta^{(r)} \tilde{S}_{k,c}^{(r)}(t,b)\big)}{\sum_{j=1}^K \pi_j(b)\exp\big(\beta^{(r)} \tilde{S}_{j,c}^{(r)}(t,b)\big)}$$
    suavizado temporalmente ($\lambda_t^{(r)}$) en $(t,b)$ dentro del propio banco $r$, y reconstruyendo $\widehat{S}_c = \sum_{r=1}^R \widehat{S}_c^{(r)}$ tras la síntesis individual de cada banco.
- **Qué aporta cada etapa y por qué podría justificar complejidad frente a Inv. 1/3/5 aislados:** Inv. 5 separa el compromiso $\Delta f / \Delta t$ entre graves/armónicos y agudos/transitorios que una STFT única no puede resolver simultáneamente; Inv. 1/Inv. 3 decide qué familia arquitectónica pesa más en cada región sin forzar pesos iguales $1/K$.

#### Arquitectura H2 — Prior Estructural Anti-Redundancia + Enrutamiento Contextual Suave (`h2_antiredundancy_prior_gating`)
- **Combinación de familias:** Inv. 4 Método 1B (descuento estructural de redundancia por macro-ventana) $\rightarrow$ Inv. 3 Variante 1 (*Prior-Consistent Softmax Gating* + suavizado) $\rightarrow$ Inv. 5 (representación única `soft_mask_proj` o `complex_stft`).
- **Requisitos mínimos:** $K \ge 4$ entradas acreditadas con $\widehat{\mathbf{R}}_{\text{reg},c}(m,b)$ bien condicionada ($\kappa \le \text{max\_cov\_cond}$).
- **Formulación paso a paso sin circularidad:**
  1. **Etapa 1 — Estimación estructural de redundancia en macro-ventana $(m,b)$ (Inv. 4 Mod. 1B) y definición operacional de $\alpha_{\text{red},c}(m,b)$:**
     Sobre ventanas macro estables $m$ (de duración $T_{\text{win\_sec}}$ suficientemente larga frente al frame STFT para evitar variabilidad muestral), en regiones activas ($E_{X,c}(m,b) > E_{\text{floor}}$), se calcula la matriz regularizada de correlaciones de diferencias centradas $\widehat{\mathbf{R}}_{\text{reg},c}(m,b)$ (Inv. 4, Sec. 3.2–3.3) y se evalúa $\text{ESS}_{\text{diff},c}(m,b) \in [1, K-1]$ (o el estado degenerado `zero_discrepancy_consensus` cuando $\widehat{\mathbf{\Omega}}_c(m,b) = \mathbf{0}$ o $\min_k \widehat{\Omega}_{kk,c} \le \sigma_{\text{deg}}^2$, para el cual Inv. 4 registra $\text{ESS}_{\text{diff}} = 0$). Cuando la ventana es estadísticamente válida y no hay consenso idéntico, se resuelve el problema cuadrático convexo estricto en $\Delta_{K,w_{\min}}$:
     $$\mathbf{w}_c^{\text{struct}}(m,b) = \arg\min_{\mathbf{w}\in\Delta_{K,w_{\min}}} \Big[\mathbf{w}^T \widehat{\mathbf{R}}_{\text{reg},c}(m,b)\,\mathbf{w} + \gamma_{\text{prior}}\|\mathbf{w} - \boldsymbol{\pi}(b)\|_2^2\Big]$$
     - **Definición operacional explícita de $\alpha_{\text{red},c}(m,b)$:**
       - *Entradas utilizadas:* cardinalidad $K$, banderas de validez estadística (`stat_fallback`, energía $E_{X,c}(m,b) > E_{\text{floor}}$, $\min_k \widehat{\Omega}_{kk,c} > \sigma_{\text{deg}}^2$, $\kappa(\widehat{\mathbf{\Omega}}_{\text{reg},c}) \le \text{max\_cov\_cond}$, finitud y convergencia QP), indicador `zero_discrepancy_consensus`, medida espectral $\text{ESS}_{\text{diff},c}(m,b)$, y dos umbrales calibrables $1 \le \tau_{\text{ess}}^{\text{low}} < \tau_{\text{ess}}^{\text{high}} \le K-1$ (**ambos pendientes de calibración experimental**).
       - *Dominio, límites y regla de cálculo:* $\alpha_{\text{red},c}(m,b) \in [0, 1]$ (adimensional):
         $$\alpha_{\text{red},c}(m,b) = \begin{cases} 0, & \text{si } K < 4,\ \text{o } \texttt{stat\_fallback} = \texttt{true},\ \text{o } \texttt{zero\_discrepancy\_consensus} \\ \operatorname{clip}\!\left(\dfrac{\tau_{\text{ess}}^{\text{high}} - \text{ESS}_{\text{diff},c}(m,b)}{\tau_{\text{ess}}^{\text{high}} - \tau_{\text{ess}}^{\text{low}}},\ 0,\ 1\right), & \text{en caso contrario} \end{cases}$$
       - *Comportamiento ante alta diversidad:* Cuando $\text{ESS}_{\text{diff},c}(m,b) \ge \tau_{\text{ess}}^{\text{high}}$ (acercándose a $K-1$), resulta $\alpha_{\text{red},c}(m,b) = 0$; al no existir evidencia de redundancia de clones, se desactiva la corrección matricial para no añadir varianza de estimación (Clemen, 1989; Timmermann, 2006).
       - *Comportamiento ante `zero_discrepancy_consensus`:* Aunque Inv. 4 asigna convencionalmente $\text{ESS}_{\text{diff}} = 0$ a la coincidencia exacta entre modelos, ello **no** representa redundancia asimétrica sino consenso idéntico con matriz de correlación indefinida; por tanto, es obligatorio forzar determinísticamente **$\alpha_{\text{red},c}(m,b) = 0$** para impedir que $\text{ESS}_{\text{diff}} = 0$ dispare falsamente $\alpha_{\text{red}} = 1$.
       - *Comportamiento ante fallos estadísticos y fallbacks:* Ante baja energía ($E_{X,c} \le E_{\text{floor}}$), mal condicionamiento ($\kappa > \text{max\_cov\_cond}$), varianza degenerada, `NaN`/`Inf` o no convergencia del QP (`stat_fallback_to_prior = true`), se fuerza determinísticamente **$\alpha_{\text{red},c}(m,b) = 0$**, descartando $\mathbf{w}_c^{\text{struct}}(m,b)$ y haciendo $\boldsymbol{\pi}_c^{\text{eff}}(m,b) = \boldsymbol{\pi}(b)$.
     - El *prior* estructural efectivo se define como mezcla convexa acotada:
       $$\boldsymbol{\pi}_c^{\text{eff}}(m,b) = \big(1 - \alpha_{\text{red},c}(m,b)\big)\,\boldsymbol{\pi}(b) + \alpha_{\text{red},c}(m,b)\,\mathbf{w}_c^{\text{struct}}(m,b) \in \Delta_{K,w_{\min}}$$
       *(Garantía de piso:* como $\pi_k(b) \ge w_{\min}$ y $w_{k,c}^{\text{struct}} \ge w_{\min}$, $\pi_{k,c}^{\text{eff}}(m,b) \ge w_{\min} > 0$ siempre, y suavizado opcional entre macro-ventanas válidas adyacentes evita saltos).*
  2. **Etapa 2 — Modulación contextual por régimen del Mix (Inv. 3 Var. 1):**
     Para cada frame $t \in m$ y subbanda $b$, el *prior* $\pi_k(b)$ de Inv. 3 es sustituido únicamente por $\pi_{k,c}^{\text{eff}}(m,b)$ (que proviene exclusivamente de la geometría de correlación entre modelos en la macro-ventana, **nunca** de un puntaje circular de acuerdo con la mediana ni de una atribución Bayesiana):
     $$\tilde{w}_{k,c}(t,b) = \frac{\pi_{k,c}^{\text{eff}}(m,b) \cdot \exp\big(\beta\,\tilde{S}_{k,c}(t,b)\big)}{\sum_{j=1}^K \pi_{j,c}^{\text{eff}}(m,b) \cdot \exp\big(\beta\,\tilde{S}_{j,c}(t,b)\big)}$$
     aplicando después el suavizado espacio-temporal $(h_f, \lambda_t)$ de Inv. 3 Sec. 3.3 y la interpolación convexa a bins $f$ con piso de seguridad.
  3. **Etapa 3 — Operador físico de audio (Inv. 5):**
     Se evalúa $\widehat{S}_c$ en `soft_mask_proj` (con compuerta $E_{\text{floor}}$) o `complex_stft`, preservando fase/marco común de referencia respecto a $X_c$.
- **Condiciones exactas de reducción matemática limpia:**
  - **Reducción exacta a Inv. 3 (Variante 1):** ocurre cuando $\alpha_{\text{red},c}(m,b) = 0$ (por alta diversidad, $K<4$, `zero_discrepancy_consensus` o `stat_fallback`), lo que hace $\boldsymbol{\pi}_c^{\text{eff}}(m,b) = \boldsymbol{\pi}(b)$ sin alterar la formulación base de Inv. 3.
  - **Reducción exacta a Inv. 4 Mod. 1B:** requiere **simultáneamente** que **(i) $\beta = 0$** (anulando la modulación contextual, de modo que $\tilde{w}_{k,c}(t,b) = \pi_{k,c}^{\text{eff}}(m,b)$) **y (ii) $\alpha_{\text{red},c}(m,b) = 1$** (para que $\boldsymbol{\pi}_c^{\text{eff}}(m,b) = \mathbf{w}_c^{\text{struct}}(m,b)$), empleando además idéntico suavizado entre subbandas y macro-ventanas que Inv. 4 (p. ej. sin mezcla adicional entre subbandas, $h_f(b,b')=\delta_{b,b'}$). Si únicamente se fija $\beta = 0$ mientras $0 < \alpha_{\text{red},c}(m,b) < 1$, H2 **no** coincide con Inv. 4 Mod. 1B puro, sino con la mezcla convexa regularizada $(1-\alpha_{\text{red},c})\boldsymbol{\pi}(b) + \alpha_{\text{red},c}\mathbf{w}_c^{\text{struct}}(m,b)$.
  - **Reducción exacta a Inv. 1 ($\boldsymbol{\pi}(b)$):** ocurre cuando simultáneamente $\alpha_{\text{red},c}(m,b) = 0$ y $\beta = 0$ (con $h_f(b,b')=\delta_{b,b'}$).

#### Arquitectura H3 — Selección de Subconjunto Competente + Agregación Suave (`h3_des_bounded_aggregation`)
- **Combinación de familias:** Inv. 3 Variante 2 (DES por afinidad y consistencia respecto al Mix) $\rightarrow$ Inv. 1 (media ponderada) o variante acotada de Inv. 2 (Huber IRLS suave sobre $\mathcal{C}_c$).
- **Requisitos mínimos y salvaguarda anti-doble-supresión:**
  - Prohibido usar Tukey *biweight*, mediana dura o `log_ratio_geom` en Etapa 2 tras DES (regla anti-AP-1).
  - La selección $\mathcal{C}_c(t,b)$ en Etapa 1 se apoya en $S_{k,c}^{\text{tot}}(t,b)$ (descriptores del Mix + $e^{\text{proj}}, e^{\text{quad}}$ + $e^{\text{sil}}/e^{\text{decay}}$), **nunca** en distancia al promedio ni a la mediana.
- **Formulación matemática y especificación precisa de Huber en H3:**
  1. **Etapa 1 (Inv. 3 DES):** Se determina el subconjunto competente $\mathcal{C}_c(t,b) = \{k : S_{k,c}^{\text{tot}}(t,b) \ge S_{\max,c}(t,b) - \Delta_{\text{comp}}\}$ con cardinalidad $M_c(t,b) = |\mathcal{C}_c(t,b)| \ge 1$ y pesos contextuales normalizados de DES $\tilde{w}_{k,c}^{\text{des}}(t,b) > 0$ ($\sum_{k\in\mathcal{C}_c} \tilde{w}_{k,c}^{\text{des}}(t,b) = 1$, y $\tilde{w}_{k,c}^{\text{des}} = 0$ fuera de $\mathcal{C}_c$).
  2. **Etapa 2 condicionada por cardinalidad efectiva $M_c(t,b)$:**
     - **Caso A ($M_c(t,b) \in \{1, 2\}$ o modo `"linear_within_des"`):** La agregación dentro de $\mathcal{C}_c(t,b)$ es estrictamente **lineal ponderada (Inv. 1)** con pesos $\tilde{w}_{k,c}^{\text{des}}(t,b)$ suavizados por $\lambda_t$ (idéntica a Inv. 3 Var. 2).
     - **Caso B ($M_c(t,b) \ge 3$ y modo `"huber_within_des"`, solo en `soft_mask_proj`, `soft_mask_mag` o `complex_stft`):**
       - *Variantes nuevas identificadas respecto a Inv. 2 Sec. 6.3A:* Mientras que Inv. 2 aplica Huber IRLS sobre todos los $K$ modelos con pesos estáticos $\pi_k$ e inicialización en la mediana $\theta_c^{(0,\text{med})}$, **`huber_within_des` introduce explícitamente**: (i) restricción al subconjunto competente $k \in \mathcal{C}_c(t,b)$, (ii) ponderación mediante los pesos adaptativos $\tilde{w}_{k,c}^{\text{des}}(t,b)$ en lugar de $\pi_k$, e (iii) inicialización por defecto en la media ponderada de Etapa 1 $\theta_c^{(0,\text{des})}(t,f) = \sum_{k\in\mathcal{C}_c}\tilde{w}_{k,c}^{\text{des}}(t,b)\,y_{k,c}(t,f)$ (manteniendo opcionalmente en ablación E3 la inicialización alternativa por mediana sobre $\mathcal{C}_c$, $\theta_c^{(0,\text{med})}$, fiel a Inv. 2).
       - *Función objetivo ponderada de Huber:* Para $y_{k,c}(t,f) \in [0,1]$ (Vía B) o $\in \mathbb{C}$ (`complex_stft`), se minimiza:
         $$J_H^{\text{des}}(\theta) = \sum_{k \in \mathcal{C}_c(t,b)} \tilde{w}_{k,c}^{\text{des}}(t,b)\,\rho_H\!\left(\frac{\|y_{k,c}(t,f) - \theta\|}{\hat{\sigma}_c(t,f)}\right), \qquad \rho_H(u) = \begin{cases} \tfrac{1}{2}u^2, & |u| \le \delta \\ \delta\big(|u| - \tfrac{1}{2}\delta\big), & |u| > \delta \end{cases}$$
         con umbral $\delta > 0$, norma $|\cdot|$ en Vía B o euclídea compleja $\|\cdot\|_2$ en `complex_stft`, y pesos IRLS estrictamente positivos (no redescendentes):
         $$u_{k,c}^{(r)} = \frac{\|y_{k,c} - \theta_c^{(r)}\|}{\hat{\sigma}_c}, \qquad w_{k,c}^{(H)}(u_{k,c}^{(r)}) = \min\!\left(1,\ \frac{\delta}{\max(u_{k,c}^{(r)},\ \text{den\_eps})}\right), \qquad \theta_c^{(r+1)} = \frac{\sum_{k\in\mathcal{C}_c}\tilde{w}_{k,c}^{\text{des}} w_{k,c}^{(H)}(u_{k,c}^{(r)})\,y_{k,c}}{\sum_{k\in\mathcal{C}_c}\tilde{w}_{k,c}^{\text{des}} w_{k,c}^{(H)}(u_{k,c}^{(r)})}$$
       - *Escala robusta y protección ante degeneración (heredadas de Inv. 2 Sec. 6.3A–B):* Para impedir que un único pico atípico dentro de $\mathcal{C}_c$ infle la escala o que $\text{MAD}=0$ colapse el denominador (frecuente con $M_c=3$), la escala local se calcula mediante MAD respecto a la mediana de $\mathcal{C}_c$ ($\theta_c^{\text{med},\mathcal{C}}$; mediana geométrica en `complex_stft`) y se protege con piso estricto $\sigma_{\min,c} > 0$:
         $$\hat{\sigma}_{0,c} = 1.4826 \cdot \operatorname{median}_{k \in \mathcal{C}_c(t,b)} \big\|y_{k,c}(t,f) - \theta_c^{\text{med},\mathcal{C}}\big\|, \qquad \hat{\sigma}_c(t,f) = \max\big(\hat{\sigma}_{0,c},\ \sigma_{\min,c}\big)$$
         donde en `complex_stft` se usa el piso relativo de Inv. 2 $\sigma_{\min,c} = \alpha_{\min}\cdot\max(\operatorname{median}_{k\in\mathcal{C}_c}\|Z_{k,c}\|_2,\ \varepsilon_{\text{amp}})$. En cada iteración se comprueba además que el denominador $W_{\text{sum},c}^{(r)} = \sum_{k\in\mathcal{C}_c}\tilde{w}_{k,c}^{\text{des}} w_{k,c}^{(H)} > \text{den\_eps}$ y la finitud de $\theta_c^{(r+1)}$.
       - *Criterio de comparación con la inicialización y fallback determinista:*
         1. Si $W_{\text{sum},c}^{(r)} \le \text{den\_eps}$ o algún iterado resulta no finito (`NaN`/`Inf`), se aborta IRLS de forma determinista y se retorna directamente $\theta_c^{(0)}$ (incrementando `irls_fallback_zero_weight` o `h3_huber_fallback_to_init`).
         2. Si IRLS converge dentro de `max_iters` ($\|\theta_c^{(r)} - \theta_c^{(r-1)}\| < \text{tol}$ con candidato finito $\tilde{\theta}_c$, acotado a $[0,1]$ en Vía B) o si alcanza `max_iters` sin converger (registrando `irls_non_converged`), se toma $\tilde{\theta}_c$ (si es finito; en caso contrario se retorna $\theta_c^{(0)}$) y **se compara el objetivo ponderado $J_H^{\text{des}}(\tilde{\theta}_c)$ frente a $J_H^{\text{des}}(\theta_c^{(0)})$**: únicamente se adopta $\tilde{\theta}_c$ si $J_H^{\text{des}}(\tilde{\theta}_c) < J_H^{\text{des}}(\theta_c^{(0)})$ (o $\le$ tras convergencia); en caso contrario, **fallback determinista inmediato a $\theta_c^{(0)}$**. Como en Inv. 2, esta selección por menor $J_H^{\text{des}}$ ante agotamiento de `max_iters` garantiza no empeorar la inicialización, pero **no equivale a convergencia del estimador**. *(Cuando $\theta_c^{(0)} = \theta_c^{(0,\text{des})}$, el fallback coincide exactamente con la variante `"linear_within_des"`).*
  - *Ventaja teórica exploratoria frente a Inv. 2 puro:* evitar que modelos incompetentes para la región entren a la votación robusta; *riesgo pendiente:* doble filtro si DES excluye erróneamente un modelo minoritario y Huber atenúa otro.

---

## 4. Etapa 4 — Análisis de riesgos específicos de los consensos híbridos

1. **Riesgo de doble o triple castigo a detalles musicales minoritarios (riesgo crítico en SDV-SDI):**
   - *Mecanismo:* Un detalle frágil (respiración, consonante suave, cola larga de reverberación) que aparece en $1$ de $K$ modelos puede ser primero sub-ponderado por un indicador imperfecto en Etapa 1 (p. ej. falso negativo de $a_{\text{voc}}$ en Inv. 3) y nuevamente atenuado en Etapa 2 por Huber (Inv. 2) o por un operador multiplicativo de Inv. 5.
   - *Mitigación conceptual:* Limitar las etapas algorítmicas a **como máximo 2** más 1 dominio de representación; prohibir las combinaciones acumulativas listadas en el Anti-patrón AP-1; mantener pisos positivos ($w_{\min} > 0$) y evaluar obligatoriamente pasajes minoritarios en escucha A/B contra Inv. 1.
2. **Propagación de errores y desajuste entre escalas temporales de etapas:**
   - *Mecanismo:* En H2, $\mathbf{w}_c^{\text{struct}}(m,b)$ cambia a escala de macro-ventanas mientras $\tilde{S}_{k,c}(t,b)$ varía por trama; si hay un cambio brusco de $\boldsymbol{\pi}_c^{\text{eff}}$ en la frontera de $m$, modula la salida de Inv. 3. En H3, variar bruscamente $M_c(t,b)$ de $2$ a $3$ podría activar o desactivar IRLS generando cambios súbitos de textura espectral.
   - *Mitigación conceptual:* Suavizado temporal obligatorio entre macro-ventanas en H2 y aplicación de histéresis/suavizado $\lambda_t$ sobre los pesos finales $w_{k,c}(t,b)$ en H3.
3. **Explosión paramétrica y sobreajuste (*Forecast Combination Puzzle* compuesto):**
   - *Mecanismo:* Mientras Inv. 1 tiene $0$ o $K-1$ parámetros estáticos, una composición H2 o H3 combina parámetros de covarianza ($\delta_{\text{lw}}, \gamma_{\text{prior}}, w_{\min}, T_{\text{win\_sec}}$), parámetros contextuales ($\beta, \lambda_t, \tau_{\text{proj}}, \tau_{\text{flux}}, E_{\text{floor}}$) y parámetros físicos de STFT/cruces. Calibrarlos sin disciplina puede ajustar el híbrido a canciones de prueba perdiendo generalización (Clemen, 1989; Timmermann, 2006).
   - *Mitigación conceptual:* Protocolo estricto de ablación (Sección 5.3) donde cada parámetro extra debe justificar su contribución audible frente a la versión sin esa etapa.
4. **Inconsistencia STFT acumulada y coloración en frecuencias de cruce (H1):**
   - *Mecanismo:* Combinar dos o más bancos STFT (o una rama temporal con bancos STFT) junto con pesos adaptativos locales puede acumular error de proyección $\delta_{\text{STFT}}(c)$ y generar irregularidades de fase, retardo diferencial o ganancia en las zonas de transición entre bancos de distinta resolución tiempo-frecuencia.
   - *Mitigación conceptual:* Verificación obligatoria de suma unitaria/reconstrucción exacta de los filtros de cruce en señal sin modificar (`istft_unmodified_roundtrip_check == true` y retardo diferencial nulo entre bancos) y medición diagnóstica de $\delta_{\text{STFT}}(c)$ por banco y total.
5. **Pérdida de interpretabilidad diagnóstica ("efecto caja negra"):**
   - *Mecanismo:* Al encadenar decisiones estadísticas, contextuales y multi-resolución resulta difícil identificar qué etapa provocó un *bleed* residual o una pérdida de *fullness*.
   - *Mitigación conceptual:* Registro trazable por etapa en `report.json` (pesos intermedios $\mathbf{w}^{\text{struct}}$, conjunto $\mathcal{C}_c$, pesos finales $\mathbf{w}^{\text{hyb}}$ y contadores de activación/fallback individuales).
6. **Complejidad computacional y memoria:**
   - Asintóticamente, H1 multiplica el coste STFT por el número de bancos $R$; H2 suma el cálculo de $\widehat{\mathbf{\Omega}}_c$ ($O(K^2\cdot|m|\cdot|b|)$) más QP ($O(K^3)$) por macro-ventana y el suavizado 2D por trama; H3 suma DES más IRLS iterativo. El impacto real en tiempo de ejecución depende de implementación futura y no debe afirmarse sin mediciones.

---

## 5. Etapa 5 — Criterios de evaluación y protocolo obligatorio de ablación

### 5.1 Principio de comparación: ablación obligatoria frente a familias simples
En **Investigación 6**, comparar un híbrido únicamente contra modelos individuales resulta **metodológicamente insuficiente** porque no permite distinguir si el resultado procede de la hibridación o de una sola de sus etapas. Todo experimento futuro debe incluir:
1. Los **modelos individuales** acreditados.
2. Las **líneas base simples cerradas** correspondientes a cada componente aislado (Inv. 1 media aritmética/banda, Inv. 2 Huber, Inv. 3 puro, Inv. 4 Mod. 1B puro, Inv. 5 dominio simple).
3. El **diseño híbrido completo**.

### 5.2 Métricas objetivas específicas de hibridación (diagnósticas, no concluyentes)
Además de heredar $\delta_{\text{STFT}}(c)$ (`float | null`, `below_norm_floor`), $\bar{\rho}_{\text{cancel}}$ (`float | null`, `silent_bin` / `all_bins_silent`), $\text{ESS}_{\text{diff}}$ y análisis de residuo $R_c = Mix_c - (SDV_c + SDI_c)$ de Inv. 4 e Inv. 5:
- **Contribución diferencial entre etapas ($\Delta w_{\text{stage}}$):**
  - Distancia media $L_2$ entre el *prior* base $\boldsymbol{\pi}(b)$ y la salida de Etapa 1 ($\|\mathbf{w}^{(1)} - \boldsymbol{\pi}\|_2$), y entre Etapa 1 y los pesos finales híbridos ($\|\mathbf{w}^{\text{hyb}} - \mathbf{w}^{(1)}\|_2$). Si $\Delta w_{\text{stage}} \approx 0$, esa etapa es funcionalmente inerte y debe suprimirse.
- **Tasa de desacuerdo y atenuación diferencial sobre minorías:** Porcentaje de tramas/bandas en colas de decaimiento y transitorios donde el híbrido diverge respecto a Inv. 1 más que sus etapas individuales (alerta temprana de doble supresión).
- **Tasa de activación de fallbacks por etapa:** Frecuencia con que una etapa degenera en la variante simple inferior (p. ej. $\alpha_{\text{red}} = 0$ por alta diversidad, `zero_discrepancy_consensus` o `stat_fallback` en H2, o $|\mathcal{C}_c| \le 2$ / fallback a $\theta^{(0)}$ en H3).

### 5.3 Criterios de evaluación auditiva y experimentos por ablación (E1–E3)
La evaluación auditiva sigue siendo **prioritaria y eliminatoria** (naturalidad vocal, reverberación y aire en SDV; limpieza vocal sin *hollowing* en SDI; integridad de transitorios; coherencia estéreo L/R sin *stereo jitter* ni coloración en frecuencias de cruce):

1. **Experimento E1 (Ablación de H1 — Multi-resolución $\times$ Ponderación):**
   Comparar sobre un conjunto mixto ($K \ge 2$: p. ej. HTDemucs + BS/Mel-Band RoFormer) en escucha ciega: Inv. 1 en STFT única vs. Inv. 3 en STFT única vs. Inv. 5 `multi_res_subband` con pesos uniformes vs. **H1a/H1b** (`multi_res_subband` con ventana larga para bajas/armónicos y ventana corta o rama temporal alineada para altas/transitorios + pesos por banda/régimen). Verificar si la separación tiempo-frecuencia aporta mejora audible real en graves armónicos y ataques sin generar coloración en las zonas de cruce.
2. **Experimento E2 (Ablación de H2 — Anti-Redundancia + Enrutamiento Contextual):**
   Evaluar dos regímenes de entradas con $K=4$: (a) **conjunto desbalanceado** ($3$ variantes espectrales altamente correlacionadas + $1$ modelo diverso) y (b) **conjunto equilibrado** ($4$ familias distintas). Comparar Inv. 1 vs. Inv. 3 solo vs. Inv. 4 Mod. 1B solo vs. **H2**. Permite verificar si H2 supera a Inv. 3 en el escenario (a) y si iguala o empeora respecto a Inv. 3/Inv. 1 en el escenario (b) por error de estimación.
3. **Experimento E3 (Ablación de H3 y comprobación de riesgo de anti-patrón):**
   Comparar Inv. 1 vs. Inv. 2 (Huber) vs. Inv. 3 DES vs. **H3** (`des_bounded_aggregation`), incluyendo un control negativo de anti-patrón tipo AP-1, evaluando explícitamente consonantes suaves, respiraciones y colas de reverberación vocal en SDV.

---

## 6. Etapa 6 — Especificación técnica conceptual (Sin implementación)

### 6.1 Contrato heredado y precondiciones
Hereda sin cambios la infraestructura común y las validaciones de entrada definidas en Investigaciones 1–5: frecuencia de muestreo $f_s$ idéntica al Mix, estéreo real $2$ canales L/R exactos, longitud exacta $N$, finitud (`NaN`/`Inf`), trazabilidad `source_mix_sha256`, `target_scope` homogéneo por rama, y acreditación previa de alineación temporal y polaridad por procedencia (`declared_offset_samples == 0`, `declared_trim_samples == 0`, `known_residual_lag_samples == 0`, NCC solo auxiliar, prohibición de alteración automática).

### 6.2 Esquema declarativo configurable y reglas de seguridad deterministas (por rama independiente)
*(Nota de fase documental: ningún parámetro numérico debe fijarse como valor calibrado definitivo hasta la ejecución del laboratorio E1–E3).*

- `hybrid_topology` (declarada independientemente para `branch_sdv` y para `branch_sdi`): `"none_single_family"` (desactivado por defecto hasta justificación) | `"h1_domain_subband_adaptive"` | `"h2_antiredundancy_prior_gating"` | `"h3_des_bounded_aggregation"`. *(La especialización asimétrica a nivel de sistema `branch_sdv` $\neq$ `branch_sdi` resulta de elegir topologías o familias distintas en cada rama, sin añadir un quinto valor al enumerado).*
- `stage_domain` (Inv. 5): `"soft_mask_proj"` | `"soft_mask_mag"` | `"complex_stft"` | `"multi_res_subband"` | `"log_ratio_geom"` (restringido y desaconsejado con Huber/Wiener).
- `stage_structural` (Inv. 4 Mod. 1B, solo en H2): parámetros heredados de Inv. 4 (`shrinkage_mode`, `min_variance_floor`, `min_model_weight`, `prior_shrinkage_gamma`, `max_cov_cond`, `deg_variance_tol`, `analysis_window`), más `redundancy_ess_low` ($\tau_{\text{ess}}^{\text{low}}$) y `redundancy_ess_high` ($\tau_{\text{ess}}^{\text{high}}$, ambos **pendientes de calibración experimental**).
- `stage_contextual` (Inv. 3, en H1b/H2/H3): parámetros heredados de Inv. 3 (`band_scheme`, `beta`, `lambda_t`, `smoothing_mode`, perfiles $\theta_{k,d}(b)$, pesos de penalización $\omega_m$, `mix_energy_floor`, `margin_comp` $\Delta_{\text{comp}}$).
- `stage_aggregator` (en H3): `"linear_within_des"` | `"huber_within_des"` (con `huber_delta`, `min_scale_floor`, `rel_scale_alpha_min` para `complex_stft`, `max_iters`, `conv_tol`, `den_eps`, `h3_huber_init_mode`: `"des_weighted_mean"` [por defecto] | `"subset_median_inv2"` [comparativo en E3]; prohibiendo explícitamente Tukey *biweight* y Wiener posterior).
- `complexity_and_compatibility_guards`:
  1. Validación estática de incompatibilidades antes de procesar (rechazar combinaciones prohibidas como AP-1 `tukey + wiener`, H2 con $K < 4$, o `waveform` con conmutación abrupta o variación rápida muestra-a-muestra).
  2. **Degradación determinista en cascada hacia la alternativa simple:**
     - Si en H2 falla el condicionamiento de $\widehat{\mathbf{R}}_{\text{reg},c}$, si ocurre `zero_discrepancy_consensus` o si $\text{ESS}_{\text{diff},c} \ge \tau_{\text{ess}}^{\text{high}}$, fijar $\alpha_{\text{red},c} = 0$ y ejecutar únicamente Inv. 3 (o Inv. 1 si además $\beta = 0$ y $h_f(b,b')=\delta_{b,b'}$).
     - Si en H3 resulta $|\mathcal{C}_c(t,b)| \le 2$, conmutar determinísticamente a agregación lineal ponderada (Inv. 1); en `huber_within_des`, si hay denominador nulo, iterado no finito o el candidato final no mejora estrictamente $J_H^{\text{des}}$ respecto a $\theta_c^{(0)}$, aplicar **fallback determinista a $\theta_c^{(0)}$**.
     - En todo cociente respecto a $X_c$ con $|X_c(t,f)|^2 \le E_{\text{floor}}$, aplicar `low_energy_fallback_mode` (`"zero_output"` o `"direct_complex_blend"`), nunca *passthrough* del Mix.
- `stereo_mode`: `"strict_independent_lr"` (invariable).

### 6.3 Trazabilidad obligatoria por etapa (`report.json`)
Por rama (`branch_sdv`, `branch_sdi`) y canal (`L`, `R`):
- `hybrid_topology` efectiva y lista de etapas activas vs. desactivadas/degradadas a ruta simple.
- Verificación de reconstrucción NOLA / *roundtrip* de $X_c$ y retardo diferencial nulo (por cada banco en H1).
- Diagnósticos por etapa: $\text{ESS}_{\text{diff}}$, $\alpha_{\text{red}}$, tasa de `zero_discrepancy_consensus` y tasa de `stat_fallback_to_prior` (Etapa estructural H2); tasas de activación de DES y modos de suavizado (Etapa contextual); iteraciones y contadores `irls_non_converged`, `irls_fallback_zero_weight`, `h3_huber_fallback_to_init` (H3); métricas de audio con estados `null` ($\delta_{\text{STFT}}$, $\bar{\rho}_{\text{cancel}}$, `silent_bin_count`, `low_energy_fallback_bins`).
- Índice diferencial $\Delta w_{\text{stage}}$ respecto a la alternativa simple $\boldsymbol{\pi}(b)$ y diagnóstico de residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Publicado vs. Deducción vs. Hipótesis vs. No Determinable aún

| Aspecto técnico | Evidencia publicada en literatura externa | Deducción matemática / arquitectónica directa | Hipótesis exploratoria para SDV-SDI (no probada aún) | Aspecto no determinable sin audio real |
| :--- | :--- | :--- | :--- | :--- |
| **Complejidad híbrida vs. promedio simple** | Promedios simples igualan o superan a esquemas complejos con varianza de estimación (Clemen, 1989; Timmermann, 2006); *Stacking* requiere validación *out-of-fold* (Wolpert, 1992; Yao et al., 2018) | Sumar etapas con parámetros estimados en ventanas cortas aumenta la varianza de los pesos $w_k$ y añade puntos de fallo | Una hibridación solo se justifica si resuelve un eje ortogonal ausente en la etapa simple; de lo contrario la alternativa simple rendirá igual o mejor | Qué tan severo resulta el error de estimación de H2/H3 frente a Inv. 1 en música polifónica real |
| **Multi-resolución $\times$ Ponderación (H1)** | Complementariedad onda/espectro reportada en *Danna-Sep* (2021), Demucs/HTDemucs (2021, 2023) y Band-Split/RoFormer (2023) | En una STFT única no pueden coexistir $\Delta t$ corto en transitorios/agudos y $\Delta f$ fino en graves/armónicos; bancos complementarios con NOLA, suma unitaria y retardo diferencial nulo resuelven el compromiso analítico | **H1** podría combinar $\Delta f$ fino en graves/armónicos con $\Delta t$ fino (o rama temporal alineada) en transitorios mejor que una STFT única | Si las zonas de cruce en H1 introducen coloración o discontinuidad perceptible en escucha A/B |
| **Anti-redundancia $\times$ Gating (H2)** | Ledoit & Wolf (2004) estabilizan covarianzas; Jaureguiberry et al. (2016) muestran ganancia de pesos dinámicos en condiciones supervisadas | Usar $\widehat{\mathbf{R}}_{\text{reg},c}$ por macro-ventana desacopla el descuento de clones ($\mathbf{1}^\perp$) del enrutamiento local sin reutilizar $S_c$ ni caer en doble conteo Bayesiano; reducir a Inv. 4 Mod. 1B exige $\beta=0$ y $\alpha_{\text{red}}=1$ | **H2** protegería un modelo diverso minoritario mejor que Inv. 3 puro cuando hay $3+$ modelos clones en el conjunto | Si en conjuntos reales MVSEP existe suficiente redundancia problemática que compense la complejidad de H2 |
| **DES $\times$ Agregación y riesgo de doble castigo (H3 y AP-1)** | *DES* selecciona subconjuntos competentes en clasificación (Ko et al., 2008; Britto et al., 2014); Huber (1964) acota influencia; Uhlich et al. (2017) combinan *blending* + Wiener en MSS | Encadenar rechazo duro (Tukey/mediana), Wiener por dispersión y log-ratio multiplica atenuaciones locales sobre minorías y no garantiza consistencia STFT | **H3** con Huber suave solo se justifica si hay fallos extremos dentro de $\mathcal{C}_c$; AP-1 destruirá reverberación y consonantes en SDV | Equilibrio real entre rechazo de *bleed* residual en SDI y pérdida de naturalidad/aire en SDV |

### 7.2 Verificación de conformidad con el Plan Maestro

| Regla / Control del Plan Maestro | Cumplimiento en Investigación 6 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados del Mix Original (Regla 1) | Cumplido: $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ | Conforme |
| Independencia entre consenso vocal e instrumental (Regla 2) | Cumplido: topologías, etapas y parámetros desacoplados por rama (incluyendo especialización asimétrica a nivel de sistema) | Conforme |
| Cardinalidad variable de modelos y stems (Regla 3) | Cumplido: compatibilidad explícita para $K=1$, $K=2$, $K=3$ y $K \ge 4$ | Conforme |
| Sin complementariedad ni suma exacta forzada (Reglas 4–5) | Cumplido: prohibido AP-5; $R_c$ solo como diagnóstico | Conforme |
| Procesamiento estéreo L/R independiente (Regla 6) | Cumplido: `strict_independent_lr` obligatorio en todas las etapas | Conforme |
| Carácter exploratorio sin asumir superioridad (Sec. 4) | Cumplido: criterios de no-hibridación, anti-patrones y protocolo de ablación E1–E3 | Conforme |
| Límites de Sección 10 (documental, sin código, audio ni ganador) | Cumplido: sin código, sin audio, sin tocar motores archivados ni declarar ganador | Conforme |

---

## 8. Etapa 8 — Estado preliminar, limitaciones, cuestiones abiertas y bibliografía

### 8.1 Estado administrativo y experimental actual
- **Estado documental:** **`en investigación`** *(investigación documental y exploratoria de Investigación 6; correcciones **H6-01 a H6-07** aplicadas, **no aprobada documentalmente**, pendiente de auditoría técnica independiente y eventual aprobación del usuario conforme a la Opción C)*.
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

### 8.2 Limitaciones y cuestiones abiertas
1. **Justificación empírica pendiente mediante ablación:** Ninguna de las tres arquitecturas híbridas exploradas (**H1, H2, H3**) ni su composición asimétrica entre ramas cuenta aún con evidencia auditiva sobre música real que demuestre superioridad frente a las variantes individuales de Inv. 1–5. La adopción o descarte de cada una queda estrictamente sujeta a los Experimentos E1–E3.
2. **Parámetros sin calibrar:** Permanecen abiertos todos los parámetros heredados de Inv. 2–5, los umbrales de activación de redundancia ($\tau_{\text{ess}}^{\text{low}}, \tau_{\text{ess}}^{\text{high}}$), los parámetros de los bancos complementarios en H1 (tamaños de ventana $N_{\text{fft}}^{(r)}$, frecuencias de cruce y alternativa de rama temporal) y la comparación en H3 entre inicialización `des_weighted_mean` frente a `subset_median_inv2`.
3. **Decisión de integración aplazada (Sección 3 del Plan Maestro):** La definición sobre consolidar el sistema futuro en uno, dos o tres motores configurables queda aplazada hasta completar el cierre documental de Investigación 6 y la fase experimental autorizada.

### 8.3 Bibliografía y fuentes consultadas

1. **Bates, J. M., & Granger, C. W. J. (1969).** *The Combination of Forecasts.* Operational Research Quarterly, 20(4), 451–468.
2. **Britto Jr., A. S., Sabourin, R., & Oliveira, L. E. S. (2014).** *Dynamic selection of classifiers — A comprehensive review.* Pattern Recognition, 47(11), 3665–3680.
3. **Cappé, O. (1994).** *Elimination of the musical noise phenomenon with the Ephraim and Malah noise suppressor.* IEEE Transactions on Speech and Audio Processing, 2(2), 345–349.
4. **Clemen, R. T. (1989).** *Combining forecasts: A review and annotated bibliography.* International Journal of Forecasting, 5(4), 559–583. DOI: [10.1016/0169-2070(89)90012-5](https://doi.org/10.1016/0169-2070(89)90012-5).
5. **Défossez, A. (2021).** *Hybrid Spectrogram and Waveform Source Separation.* ISMIR Workshop on Music Demixing (MDX 2021). DOI: [10.48550/arXiv.2111.03600](https://doi.org/10.48550/arXiv.2111.03600).
6. **Driedger, J., Müller, M., & Disch, S. (2014).** *Extending Harmonic-Percussive Separation of Audio Signals.* Proceedings of the 15th International Society for Music Information Retrieval Conference (ISMIR), pp. 611–616.
7. **Ephraim, Y., & Malah, D. (1984).** *Speech enhancement using a minimum mean-square error short-time spectral amplitude estimator.* IEEE Transactions on Acoustics, Speech, and Signal Processing, 32(6), 1109–1121.
8. **FitzGerald, D. (2010).** *Harmonic/Percussive Separation using Median Filtering.* Proceedings of the 13th International Conference on Digital Audio Effects (DAFx-10).
9. **Grais, E. M., Roma, G., Simpson, A. J. R., & Plumbley, M. D. (2016).** *Combining Mask Estimates for Single Channel Audio Source Separation Using Deep Neural Networks.* Interspeech 2016. DOI: [10.21437/Interspeech.2016-216](https://doi.org/10.21437/Interspeech.2016-216).
10. **Huber, P. J. (1964).** *Robust Estimation of a Location Parameter.* The Annals of Mathematical Statistics, 35(1), 73–101.
11. **Jaureguiberry, X., Vincent, E., & Richard, G. (2016).** *Fusion Methods for Speech Enhancement and Audio Source Separation.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(7), 1266–1279. DOI: [10.1109/TASLP.2016.2553441](https://doi.org/10.1109/TASLP.2016.2553441).
12. **Ko, A. H.-R., Sabourin, R., & Britto Jr., A. S. (2008).** *From dynamic classifier selection to dynamic ensemble selection.* Pattern Recognition, 41(5), 1718–1731.
13. **Le Roux, J., Ono, N., & Sagayama, S. (2008).** *Explicit consistency constraints for STFT spectrograms and their application to phase reconstruction.* Proceedings of SAPA@INTERSPEECH 2008.
14. **Le Roux, J., Kameoka, H., Ono, N., & Sagayama, S. (2010).** *Fast signal reconstruction from magnitude STFT spectrogram based on spectrogram consistency.* Proceedings of the 13th International Conference on Digital Audio Effects (DAFx-10).
15. **Ledoit, O., & Wolf, M. (2004).** *A well-conditioned estimator for large-dimensional covariance matrices.* Journal of Multivariate Analysis, 88(2), 365–411.
16. **Luo, Y., & Yu, J. (2023).** *Music Source Separation with Band-Split RNN.* IEEE/ACM Transactions on Audio, Speech, and Language Processing (arXiv:2209.15174).
17. **Nugraha, A. A., Liutkus, A., & Vincent, E. (2016).** *Multichannel Audio Source Separation with Deep Neural Networks.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(10), 1652–1664.
18. **Rouard, S., Massa, F., & Défossez, A. (2023).** *Hybrid Transformers for Music Source Separation.* IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2023). DOI: [10.1109/ICASSP49357.2023.10096956](https://doi.org/10.1109/ICASSP49357.2023.10096956).
19. **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).** *Benchmarks and Leaderboards for Sound Demixing Tasks.* DOI: [10.48550/arXiv.2305.07489](https://doi.org/10.48550/arXiv.2305.07489).
20. **Timmermann, A. (2006).** *Forecast Combinations.* En G. Elliott, C. W. J. Granger, & A. Timmermann (Eds.), *Handbook of Economic Forecasting*, Vol. 1, pp. 135–196. Elsevier.
21. **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 29, 1530–1541.
22. **Uhlich, S., Porcu, M., Giron, F., Enenkl, M., Kemp, T., Takahashi, N., & Mitsufuji, Y. (2017).** *Improving Music Source Separation Based on Deep Neural Networks Through Data Augmentation and Network Blending.* IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2017), pp. 261–265.
23. **Wolpert, D. H. (1992).** *Stacked Generalization.* Neural Networks, 5(2), 241–259. DOI: [10.1016/S0893-6080(05)80023-1](https://doi.org/10.1016/S0893-6080(05)80023-1).
24. **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions.* Bayesian Analysis, 13(3), 917–1007.
25. **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR Workshop on Music Demixing (MDX 2021). URL: [https://arxiv.org/abs/2112.03752](https://arxiv.org/abs/2112.03752).

---
*Documento exploratorio de Investigación 6 actualizado tras auditoría técnica (`en investigación`, hallazgos H6-01 a H6-07 resueltos; no aprobada documentalmente, no ejecutado, no evaluado auditivamente, no implementado) conforme al Plan Maestro SDV-SDI.*

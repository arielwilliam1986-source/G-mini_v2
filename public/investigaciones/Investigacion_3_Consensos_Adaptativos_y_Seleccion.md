# Investigación 3 — Consensos adaptativos y selección de estimaciones

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 3 — Consensos adaptativos y selección  
**Predecesoras cerradas:**  
- Investigación 1 — Promedios y ponderaciones (`aprobado documentalmente`)  
- Investigación 2 — Consensos robustos (`aprobado documentalmente`)  
**Estado:** **`aprobado documentalmente`** *(cierre documental aprobado tras auditoría técnica independiente final `READY_FOR_DOCUMENTARY_APPROVAL`; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)*  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, principios invariables y límites de esta etapa

De acuerdo con la **Estrategia Opción C** (Sección 3), las **Reglas invariables** (Sección 2) y los **Límites y controles** (Sección 10) del Plan maestro:

1. **Principios acústicos invariables del proyecto:**
   - **SDV** y **SDI** se derivan siempre de forma independiente desde el **Mix Original**:
     $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
   - **No** se impone complementariedad perfecta ($M_{inst} + M_{voc} = 1$) ni reconstrucción exacta ($SDV + SDI = Mix$).
   - Se preserva el **tratamiento estéreo independiente L/R** (`independent_lr_gating` como modo estrictamente conforme a la regla de independencia L/R). Cualquier modo con decisión de pesos acoplada entre canales (`shared_read_only_regime`) se delimita explícitamente como **variante experimental de decisión acoplada** de solo lectura sobre descriptores, sin mezclar ni promediar nunca señales de audio L y R.
   - Se priorizan la **naturalidad**, la **espacialidad**, la **reverberación** y la **preservación de detalles musicales legítimos** por encima de métricas estadísticas agregadas.
   - **Una estimación minoritaria puede contener detalles musicales válidos** (consonantes, respiraciones, transitorios, colas de reverberación o detalles instrumentales finos) que las demás estimaciones perdieron.
2. **Límites estrictos respetados:**
   - Esta entrega corresponde **exclusivamente a investigación documental**.
   - **No** se implementan motores, **no** se modifican motores existentes o archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2), **no** se ejecutan separaciones ni pruebas sobre audio real, **no** se alteran archivos de audio y **no** se declara ningún método ganador ni se recomienda su adopción definitiva sin evidencia experimental.
3. **Estatus administrativo:**
   - Esta investigación cuenta con **cierre documental aprobado (`aprobado documentalmente`)** tras auditoría técnica independiente final; dicha aprobación **no** constituye validación auditiva, **no** declara método ganador y **no** autoriza implementación de motores.

---

## 1. Etapa 1 — Investigación documental y fundamentos científicos

### 1.1 Motivación estructural desde las Investigaciones 1 y 2

Las dos líneas predecesoras dejaron al descubierto una limitación dual que justifica investigar métodos adaptativos y selectivos:

1. **Rigidez de los pesos estáticos (Investigación 1):** Una media aritmética o ponderada fija por modelo o por banda ($w_k$ o $w_k(f)$) asume que la competencia relativa de cada modelo es estacionaria en el tiempo. Sin embargo, en música real, un modelo espectral puede ser superior en un pasaje vocal sostenido y denso, mientras un modelo en dominio temporal o híbrido preserva mejor un ataque de batería o una consonante oclusiva en el compás siguiente (Yu & Cheuk, 2021; Luo & Yu, 2023).
2. **La paradoja del detalle minoritario en consensos robustos (Investigación 2):** Los estimadores robustos basados en dispersión inter-modelo (mediana, recorte, Huber, Tukey) atenúan o descartan desacuerdos estadísticos. Como se analizó documentalmente en Investigación 2, cuando **solo 1 de $K$ modelos** conserva una cola de reverberación vocal, un suspiro o una sibilancia delicada mientras $K-1$ modelos la suprimen, la estadística de consenso puro tiende teóricamente a tratarla como *outlier* y atenuarla o descartarla.

Los **consensos adaptativos y la selección de estimaciones** abordan este límite permitiendo que la regla de decisión $w_{k,c}(t,f)$ (pesos suaves dependientes del contexto) o $\hat{k}_c(t,f)$ (selección discreta o de subconjunto competente) varíe en tiempo, frecuencia o región musical según **señales del Mix Original**, **propiedades locales de las estimaciones** y **restricciones de continuidad**.

### 1.2 Revisión crítica de la bibliografía científica y distinción de dominios

La literatura en separación de fuentes, mejora de habla y aprendizaje de conjuntos (*ensembles*) ofrece fundamentos valiosos, pero **no es trasladable de forma automática** a SDV-SDI_SGM. A continuación se analiza la evidencia publicada y sus condiciones de validez:

1. **Fusión dinámica y límites oráculo en separación de fuentes:**
   - **Jaureguiberry, X., Vincent, E., & Richard, G. (2016).** *Fusion Methods for Speech Enhancement and Audio Source Separation.* IEEE/ACM TASLP, 24(7), 1266–1279.
     - *Demostrado en la bibliografía:* En mejora de habla y extracción de voz cantada, combinar estimaciones heterogéneas mediante pesos variantes en el tiempo predichos por una red neuronal superó consistentemente tanto a los modelos individuales como a la selección de un único mejor modelo global (reportando mejoras de hasta $\sim 3\text{ dB}$ de SDR frente a selección simple en sus condiciones experimentales).
     - *Limitaciones para SDV-SDI:* Los pesos dinámicos se entrenaron de forma supervisada contra señales limpias de referencia (*ground truth*) optimizando SDR/SIR monoaurales, sin evaluar derivación por resta al Mix Original ni conservación de reverberación vocal estéreo.
   - **Manilow, E., Seetharaman, P., Pishdadian, F., & Pardo, B. (2017).** *Predicting Algorithm Efficacy for Adaptive Multi-Cue Source Separation.* IEEE WASPAA 2017.
     - *Demostrado en la bibliografía:* Propone un **predictor entrenado de forma supervisada** (red neuronal entrenada sobre mezclas con referencia conocida) para estimar el SDR esperado de algoritmos clásicos basados en pistas (repetición, espacialización, armonicidad) usando en inferencia únicamente el Mix y la salida separada, permitiendo conmutar entre algoritmos dentro de ese conjunto cerrado.
     - *Limitaciones para SDV-SDI:* Depende de entrenamiento supervisado previo sobre un conjunto cerrado de algoritmos clásicos y mezclas sintéticas; el SDR predicho no mide naturalidad perceptual de colas de reverberación ni garantiza generalización fuera de su dominio de entrenamiento hacia arquitecturas modernas no vistas.

2. **Especialización por dominio y por subbanda espectral:**
   - **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR Workshop on Music Source Separation (arXiv:2112.03752).
     - *Demostrado en la bibliografía:* Documenta complementariedad en métricas SDR de *benchmarks* estándar (MUSDB18) entre arquitecturas espectrogramáticas (X-UMX, U-Net con atención) y temporales (*Demucs*), motivando la combinación de familias distintas.
   - **Luo, Y., & Yu, J. (2023).** *Music Source Separation with Band-Split RNN.* IEEE/ACM TASLP (arXiv:2209.15174) y **Lu, W.-T., Wang, J.-C., Won, M., Kong, Q., et al. (2023).** *Music Source Separation with Mel-Band RoFormer* (arXiv:2310.01809).
     - *Demostrado en la bibliografía:* Muestran en separación multi-*stem* (MUSDB18 / SDX'23) que descomponer el espectro en subbandas musicales/perceptuales (escala Mel o bandas diseñadas por instrumento) mejora los resultados de modelos individuales frente a tratar el espectrograma de manera uniforme.
     - *Hipótesis para SDV-SDI:* Si arquitecturas distintas rinden distinto según rango espectral, resulta razonable estudiar ponderación y enrutamiento por subbandas en consenso; esto es una hipótesis de diseño, no un resultado demostrado por dichos artículos en fusión dual por resta.
   - **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).** *Benchmarks and Leaderboards for Sound Demixing Tasks* (arXiv:2305.07489).
     - *Demostrado en la bibliografía:* Evalúa *benchmarks* de MDX23/MVSEP comparando familias como **HT Demucs** (superior en sus tablas para *drums*, *bass* y *other*), modelos espectrales tipo **MDX-Net / TFC-TDF / UNet** (superiores en sus tablas para *vocals*) y ensamblados híbridos por *stem*, mostrando que ninguna única arquitectura evaluada domina todos los *stems*. *(Nota: modelos posteriores como Mel-Band RoFormer o SCNet pertenecen a literatura posterior y no fueron objeto de ese informe).*

3. **Mezcla de expertos y Selección Dinámica de Conjuntos (DES):**
   - **Jacobs, R. A., Jordan, M. I., Nowlan, S. J., & Hinton, G. E. (1991).** *Adaptive Mixtures of Local Experts.* Neural Computation, 3(1), 79–87.
     - *Demostrado en la bibliografía:* Formaliza el paradigma *Mixture of Experts* (MoE), donde una función compuerta (*gating network*) entrenada conjuntamente particiona el espacio de entrada asignando peso local a expertos especializados.
   - **Ko, A. H.-R., Sabourin, R., & Britto Jr., A. S. (2008).** *From dynamic classifier selection to dynamic ensemble selection.* Pattern Recognition, 41(5), 1718–1731; y **Britto Jr., A. S., Sabourin, R., & Oliveira, L. E. S. (2014).** *Dynamic selection of classifiers — A comprehensive review.* Pattern Recognition, 47(11), 3665–3680.
     - *Demostrado en la bibliografía:* En **clasificación supervisada de patrones**, seleccionar dinámicamente un subconjunto competente (*Dynamic Ensemble Selection*, DES) usando una región local de competencia **etiquetada** en un conjunto de validación ($k$-NN) suele superar la selección de un único clasificador.
     - *Limitación crítica para SDV-SDI:* En separación ciega de audio **no existen etiquetas locales de validación ni vecindarios de verdad conocida**, y además en audio cambiar el subconjunto activo introduce restricciones de continuidad de fase y consistencia STFT inexistentes en clasificación tabular. Por tanto, su traslado aquí constituye una adaptación heurística no demostrada experimentalmente.

4. **Rasgos acústicos del Mix para enrutamiento por régimen (*Mix-Driven Cues*):**
   - **FitzGerald, D. (2010).** *Harmonic/Percussive Separation Using Median Filtering.* DAFx 2010; y **Driedger, J., Müller, M., & Disch, S. (2014).** *Extending Harmonic-Percussive Separation of Audio Signals.* ISMIR 2014.
     - *Demostrado en la bibliografía:* La descomposición armónico-percusiva (HPSS) basada en filtros de mediana ortogonales (y factores de margen) separa de forma no supervisada estructuras armónicas continuas en el tiempo de eventos percusivos/transitorios verticales en frecuencia.
     - *Aplicación hipotética a SDV-SDI:* Utilizar los índices de armonicidad/percusividad de HPSS **únicamente como mapa de análisis de solo lectura sobre $X_c(t,f)$** (nunca para alterar el audio) como pista de régimen para ponderar modelos afines a transitorios frente a modelos armónicos.
   - **Bello, J. P., Daudet, L., Abdallah, S., Duxbury, C., Davies, M., & Sandler, M. B. (2005).** *A Tutorial on Onset Detection in Music Signals.* IEEE TSAP, 13(5), 1035–1047.
     - *Demostrado en la bibliografía:* Sistematiza detectores de *onset*/transitorios mediante flujo espectral rectificado, dispersión de fase y envolventes de energía de alta frecuencia.
   - **Schlüter, J., & Grill, T. (2015).** *Exploring Data Augmentation for Improved Singing Voice Detection with Neural Networks.* ISMIR 2015.
     - *Demostrado en la bibliografía:* La detección supervisada de voz cantada (SVD) permite estimar intervalos de actividad vocal, pero sigue sujeta a errores frente a instrumentos solistas expresivos (saxofón, violín, guitarra), respiraciones suaves y colas largas de reverberación.

5. **Evaluación perceptual, ruido musical y consistencia STFT:**
   - **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM TASLP, 29, 1530–1541.
     - *Demostrado en la bibliografía:* Demuestra que las métricas objetivas dependen del dominio de aplicación (codificación vs. separación de fuentes) y que métricas clásicas como SDR muestran correlación limitada con juicios perceptuales humanos frente al *2f-model*. *(Nota metodológica: el 2f-model evaluado en ese trabajo es una métrica **intrusiva** que requiere señal de referencia limpia, no aplicable directamente en inferencia ciega).*
   - **Mittag, G., Naderi, B., Chehadi, A., & Möller, S. (2021).** *NISQA: A Deep CNN-Self-Attention Model for Multidimensional Speech Quality Prediction with Crowdsourced Datasets.* Interspeech 2021; y **Falk, T. H., Zheng, C., & Chan, W.-Y. (2010).** *A Non-Intrusive Quality and Intelligibility Measure of Reverberant and Dereverberated Speech.* IEEE TASLP, 18(7), 1766–1774 (SRMR).
     - *Limitación crítica para SDV-SDI:* Aunque NISQA y SRMR son métricas **no intrusivas**, están diseñadas y calibradas para habla (VoIP/telecomunicaciones o habla reverberante/dereverberada), **no** para voz cantada musical con reverberación artística ni acompañamiento instrumental. Usadas como selectores en SDV podrían penalizar la reverberación vocal legítima.
   - **Ephraim, Y., & Malah, D. (1984).** *Speech enhancement using a minimum mean-square error short-time spectral amplitude estimator.* IEEE TASSP, 32(6), 1109–1121; y **Cappé, O. (1994).** *Elimination of the musical noise phenomenon with the Ephraim and Malah noise suppressor.* IEEE TSAP, 2(2), 345–349.
     - *Demostrado en la bibliografía:* Fluctuaciones rápidas bin-a-bin de la ganancia espectral generan tonos espurios aislados (*musical noise*); el suavizado temporal tipo *decision-directed* reduce esa varianza en reducción de ruido de habla a costa de equilibrar suavidad y seguimiento de transitorios.
   - **Wisdom, S., Hershey, J. R., Wilson, K., Thorpe, J., Chinen, M., Patton, B., & Saurous, R. A. (2019).** *Differentiable Consistency Constraints for Improved Deep Speech Enhancement.* IEEE ICASSP 2019.
     - *Demostrado en la bibliografía (alcance estricto, H3-12 / H3-19):* En mejora de habla con redes neuronales profundas, muestran que un espectrograma modificado por máscara puede quedar fuera del subespacio válido de la STFT de cualquier señal real (*inconsistencia STFT*), e introducen **capas de proyección diferenciables** para imponer **consistencia STFT** y **consistencia de mezcla** durante entrenamiento/inferencia, logrando una mejora de **0.7 dB en SI-SDR** con máscaras complejas al combinar ambas restricciones sobre habla ruidosa.
     - *Límite de traslación a SDV-SDI:* Este artículo **no estudia** conmutación ni consenso adaptativo entre múltiples modelos de separación musical ni suavizado temporal de pesos $\lambda_t$, y su restricción de consistencia de mezcla es incompatible con la independencia entre $SDV$ y $SDI$. En esta investigación se retoma únicamente la noción matemática básica de que alterar arbitrariamente un espectrograma STFT puede violar su consistencia de reconstrucción al aplicar iSTFT.

### 1.3 Clasificación de indicadores de confianza sin referencia limpia (H3-01)

Para diseñar un consenso adaptativo en **SDV-SDI_SGM**, es indispensable distinguir primero la **trampa de circularidad** y después clasificar con rigor los **tres tipos** de señales utilizables sin stems limpios en inferencia:

1. **Trampa de la "confianza por acuerdo" (recaída en Investigación 2):**
   Si se define la confianza local de un modelo $k$ como su cercanía al promedio o mediana de los $K$ modelos (p. ej. $C_k(t,f) = \exp(-\|y_k - \bar{y}\|^2 / \sigma^2)$), cualquier modelo minoritario que recupere una consonante, respiración o cola de reverberación recibirá confianza mínima. Ese criterio **no resuelve la paradoja del detalle minoritario**: simplemente reproduce la estadística de consenso de Investigación 2.
2. **Clasificación de enfoques de confianza y selección sin referencia limpia en inferencia:**
   Lejos de existir solo un tipo de señal, la bibliografía y el análisis DSP distinguen **tres categorías metodológicas claramente diferenciadas** (distinguiendo predictores entrenados de heurísticas sin entrenamiento):
   - **Categoría I — Predictores entrenados / supervisados sin referencia en inferencia:** Modelos paramétricos previamente entrenados sobre bases de datos con *ground truth* o etiquetas MOS para estimar calidad o eficacia a partir de $(X, \widehat{S}_k)$ o $\widehat{S}_k$ (p. ej. redes predictoras de SDR como Manilow et al., 2017; redes de pesos dinámicos como Jaureguiberry et al., 2016; o estimadores MOS de habla como NISQA). *Limitación estructural:* requieren entrenamiento supervisado previo, sufren desplazamiento de dominio ante arquitecturas o géneros musicales no vistos y optimizan métricas (SDR o MOS de habla) que no equivalen a calidad perceptual musical en SDV-SDI.
   - **Categoría II — Descriptores acústicos del Mix Original sin entrenamiento (*Mix-Driven DSP Cues*):** Rasgos calculados directamente sobre $X_c(t,f)$ sin redes entrenadas ni dependencia de los modelos (partición perceptual en subbandas, índice HPSS + flujo espectral, estimadores heurísticos de actividad vocal con histéresis). Permiten activar afinidades declaradas de los modelos según el régimen local (p. ej. priorizar un modelo temporal durante un ataque aunque $K-1$ modelos espectrales discrepen), aunque dependen de la precisión de dichos detectores y de que existan perfiles de modelo coherentes.
   - **Categoría III — Heurísticas intrínsecas de consistencia/riesgo respecto al Mix sin entrenamiento (*Zero-Training Mix-Consistency Heuristics*):** Indicadores físicos o energéticos locales, **normalizados y acotados en $[0,1]$ con protección explícita de baja energía**, que comparan cada estimación individual $\widehat{S}_{k,c}$ contra $X_c(t,f)$ sin entrenamiento previo y sin votar por mayoría:
     - *Desviación de proyección colineal ($e^{\text{proj}}$) y fracción en cuadratura ($e^{\text{quad}}$) (H3-03 / H3-13):* $e^{\text{proj}}$ cuantifica exclusivamente excursiones colineales de $M^{\text{raw}}$ fuera de $[0,1]$ ($M^{\text{raw}}<0$ o $M^{\text{raw}}>1$), normalizadas en $[0,1]$ y atenuadas en bandas de baja energía; **no** mide componente ortogonal ni detecta errores de fase en $(0,\pi/2)$ que mantengan $M^{\text{raw}}\in[0,1]$. Por su parte, $e^{\text{quad}}$ mide exclusivamente la fracción relativa de energía en cuadratura ($\pm 90^\circ$, proporcional a $|\sin\Delta\phi|$), también protegida frente a baja energía; **no** distingue signo del desfase ni detecta inversión pura de $180^\circ$. Ambos son **indicadores heurísticos de riesgo**, nunca pruebas definitivas de error (una fuente real puede exhibir $M^{\text{raw}}>1$ o cuadratura no nula cuando existe cancelación parcial entre fuentes en la mezcla).
     - *Indicador heurístico de riesgo de fuga en baja probabilidad vocal ($e^{\text{sil}}$, para `branch_sdi`):* Cuantifica energía relativa normalizada y acotada en $[0,1]$ de $\widehat{S}_{voc,k,c}$ cuando $a_{\text{voc},c}(t)$ asigna probabilidad baja de voz y la banda del Mix supera el piso de energía. Es un **indicador de riesgo de fuga**, **no** confirmación de silencio vocal ni prueba segura de bleed.
     - *Indicador acotado de caída abrupta de envolvente ($e^{\text{decay}}$, para `branch_sdv`):* Comparación normalizada en $[0,1]$ de la pendiente log-energética de $\widehat{SDV}_{k,c}$ frente a la del Mix durante decaimientos vocales (con piso energético explícito) para señalar posible truncamiento de reverberación.

### 1.4 Taxonomía de familias adaptativas y de selección estudiadas

| Familia / Variante | Naturaleza de la decisión | Categoría de adaptación (Sec. 1.3) | Riesgo principal en audio | Viabilidad conceptual en SDV-SDI |
| :--- | :--- | :--- | :--- | :--- |
| **1. Enrutamiento adaptativo por subbandas y régimen (*Mix-Driven Soft Gating*)** | Pesos suaves $w_{k,c}(t,b)$ continuos | Categoría II (Mix-Driven) + perfil opcional + Cat. III | Errores de clasificación del régimen (p. ej. confundir violín/synth con voz) | **Alta** (no depende de votación mayoritaria y no requiere entrenamiento) |
| **2. Selección dinámica de subconjunto competente (*DES / Top-$M$*)** | Subconjunto activo $\mathcal{C}_c(t,b) \subseteq \{1..K\}$ | Categoría II + Cat. III (adaptación heurística de DES clásico) | Cambio brusco al entrar/salir modelos de $\mathcal{C}$; ausencia de etiquetas locales reales | **Media-Alta** (con suavizado temporal y margen de competencia estable) |
| **3. Selección discreta regularizada (*Viterbi / Histéresis por segmentos*)** | Ganador único $\hat{k}_c(m)$ por segmento temporal $m$ (y banda) | Categoría II + Cat. III agregadas por bloque con $\lambda_{\text{switch}}$ | Cortes audibles o saltos de timbre/fase en fronteras de segmento | **Media** (requiere *crossfade* y alineación temporal verificada) |
| **4. Compuerta asimétrica por actividad vocal + heurísticas de riesgo** | Pesos continuos + factor suave $\kappa_c(t)$ (SDI) / protección de cola (SDV) | Categoría II ($a_{\text{voc}}$ heurístico) + Cat. III ($e^{\text{sil}}, e^{\text{proj}}, e^{\text{quad}}$) | Falsos negativos de voz (corte de respiraciones/colas) o falsos positivos | **Media** (exige pisos $\kappa_{\min}$ conservadores y auditoría auditiva estricta) |
| **5. Predictores entrenados / `argmax` bin-a-bin sin regularizar** | Predictor externo (Cat. I) o ganador instantáneo por bin | Categoría I (entrenada) o `argmax` local | Cambio de dominio / castigo a reverb (NISQA/SRMR) o *musical noise* severo | **Baja / Desaconsejada** en SDV-SDI sin reentrenamiento musical ni regularización |

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Compatibilidad por cardinalidad ($K_{inst}, K_{voc}$) y perfiles de modelos

A diferencia de la Investigación 2 (que exigía $K \ge 3$ o $K \ge 4$ para estadística robusta), los consensos adaptativos **sí pueden operar desde $K \ge 2$**:

- **Con $K = 2$ (mínimo viable hipotético si existe complementariedad real):** Si se dispone de 2 modelos claramente complementarios (p. ej., un modelo espectral y un modelo temporal o de bajo bleed), el enrutamiento por régimen del Mix o por banda plantea la hipótesis de aprovechar fortalezas distintas sin requerir un tercer voto mayoritario. *(Limitación teórica: si los perfiles o detectores de régimen yerran o si ambos modelos fallan en el mismo pasaje, la selección puede elegir el modelo menos favorable sin margen de respaldo).*
- **Con $K \ge 3$:** Permite combinar enrutamiento por régimen del Mix con **Selección Dinámica de Subconjunto (DES)**: seleccionar los $M < K$ modelos candidatos más afines al régimen local (p. ej. 2 de 4) y promediarlos suavemente, con la intención teórica de filtrar un modelo débil sin perder reducción de varianza cuando varios coinciden (sujeto a prueba experimental, pues un error de puntaje puede excluir un modelo válido).
- **Perfiles declarados vs. perfiles ciegos:** El enrutamiento por régimen (*Mix-Driven*) requiere metadatos descriptivos mínimos por modelo (p. ej., dominio de operación `waveform` / `stft`, alcance `full_vocal_with_reverb` vs. `instrumental_full`, o especialidad documentada en subbandas/transitorios). No requiere entrenar redes nuevas ni tener *ground truth*, pero tampoco infiere especialidades de banda si todas las entradas se declaran como cajas negras idénticas.

### 2.2 Compatibilidad entre dominios (Vía A vs. Vía B) y acreditación previa de alineación temporal (H3-07 / H3-16)

La adaptación temporal/frecuencial exige **acreditar previamente la alineación temporal y polaridad respecto al Mix Original** mediante trazabilidad de procedencia y metadatos de generación antes de admitir cada entrada (Sección 6.1), quedando prohibido aplicar desplazamientos temporales o invertir polaridad automáticamente (Sección 10):

1. **Vía B — Consenso adaptativo sobre máscaras proyectadas / de razón ($M_{k,c} \in [0,1]$ en STFT común):**
   - **Precondición temporal:** Un desfase de pocas muestras entre $\widehat{S}_{k,c}$ y el Mix Original rota la fase relativa $e^{j\omega\Delta n}$ y degrada $M_{k,c}^{(proj)}$, invalidando la comparación entre modelos y los indicadores $e^{\text{proj}}$ y $e^{\text{quad}}$. Por ello toda entrada debe superar el protocolo de acreditación por procedencia, offset y longitud (Sección 6.1).
   - **Propiedad teórica (sujeta a validación auditiva):** Con entradas acreditadas y alineadas, todas las máscaras modulan la **misma fase del Mix Original** $X_c(t,f)$, evitando teóricamente la cancelación de fase inter-modelo propia de promediar señales complejas desfasadas. Sin embargo, esto **no** garantiza ausencia de coloración ni invariancia perceptual, y conserva las limitaciones intrínsecas de $M^{(proj)}/M^{(mag)}$ documentadas en Investigación 1.
   - **Límite físico:** Modificar bruscamente $M_c(t,f)$ entre bins o tramas adyacentes puede generar espectrogramas STFT inconsistentes en reconstrucción iSTFT (Wisdom et al., 2019) y fluctuaciones rápidas de ganancia espectral asociadas a *musical noise* (Ephraim & Malah, 1984; Cappé, 1994).
2. **Vía A — Dominio temporal (`waveform`):**
   - **Precondición temporal y advertencia crítica:** Requiere acreditación estricta de alineación muestral y polaridad coherente por procedencia y offset nulo respecto al Mix (Sección 6.1); cualquier latencia relativa o selección dura muestra-a-muestra produce clics audibles e interferencia inmediata.
   - Incluso con alineación global acreditada, un *crossfade* lineal suave $w(t)\hat{s}_1(t) + (1-w(t))\hat{s}_2(t)$ sufre cancelación parcial si $\hat{s}_1$ y $\hat{s}_2$ presentan desfase local cercano a $180^\circ$. Por ello, en dominio temporal solo se considera conceptualmente prudente evaluar la **conmutación por segmentos macro** con ventana de cruce amplia y verificación de correlación local de fase (y operando únicamente en banda completa $B=1$).
3. **Vía A — STFT complejo (`complex_stft`):**
   - Permite estudiar pesos suaves por tiempo y subbanda $w_{k,c}(t,b) \in [0,1]$ sobre coeficientes complejos $Z_{k,c}(t,f)$, conservando la componente en cuadratura que descarta $M^{(proj)}$, **siempre que** las entradas hayan superado la acreditación por procedencia y offset de la Sección 6.1 y sujeto al riesgo teórico de cancelación parcial si persisten desfases locales entre modelos.

### 2.3 Compatibilidad asimétrica de stems especiales (*Karaoke*, *De-Reverb*) bajo selección adaptativa

Mientras en Investigación 2 mezclar stems de *Karaoke* o *De-Reverb* con stems completos en una votación robusta era inválido de raíz, en **Investigación 3** surge una hipótesis específica que debe acotarse con rigor:

- **En SDV:** *Prohibido* usar modelos *De-Reverb* o *Karaoke Lead-only* para recortar colas o coros donde exista reverberación vocal artística o armonías que deban preservarse, salvo que el usuario haya definido explícitamente un objetivo distinto al del proyecto SDV-SDI. En SDV-SDI_SGM, el principio invariable exige conservar reverberación y espacialidad vocal; por tanto, los modelos instrumentales de la rama `branch_sdv` deben excluir explícitamente la reverberación vocal del stem instrumental para que no sea restada del Mix Original.
- **En SDI:** Si un modelo vocal con tendencia *dry* deja intacta la cola de reverberación vocal en el Mix, esa reverberación permanecería dentro de **SDI** (*bleed* de cola vocal). Aquí la selección adaptativa entre modelos vocales que incluyen reverberación vs. modelos más conservadores durante música instrumental pura ofrece una vía conceptualmente coherente para limpiar SDI sin tocar SDV, **siempre manteniendo ambas ramas independientes** (Regla 2).

---

## 3. Etapa 3 — Diseño conceptual

### 3.1 Arquitectura dual independiente desde el Mix Original

Para cada canal $c \in \{L, R\}$ de forma independiente:
- **Rama instrumental (`branch_sdv`):** Recibe $K_{inst}$ estimaciones instrumentales y el Mix Original $X_c(t,f)$ (como fuente de rasgos de solo lectura y señal base de resta). Produce el consenso adaptativo $\widehat{S}_{inst,c}$ o $M_{inst,c}$ y deriva:
  $$SDV_c(n) = x_c(n) - \widehat{S}_{inst,c}(n) \qquad \text{(o } \operatorname{iSTFT}\big((1 - M_{inst,c}(t,f)) \cdot X_c(t,f)\big)\text{)}$$
- **Rama vocal (`branch_sdi`):** Recibe $K_{voc}$ estimaciones vocales y el Mix Original $X_c(t,f)$. Produce el consenso adaptativo $\widehat{S}_{voc,c}$ o $M_{voc,c}$ y deriva:
  $$SDI_c(n) = x_c(n) - \widehat{S}_{voc,c}(n) \qquad \text{(o } \operatorname{iSTFT}\big((1 - M_{voc,c}(t,f)) \cdot X_c(t,f)\big)\text{)}$$

### 3.2 Extracción de rasgos de contexto (solo lectura, sin modificar audio)

Sobre el espectrograma de análisis del Mix Original $X_c(t,f)$ (y métricas auxiliares de las entradas individuales, sin mezclar audio L y R), todos los descriptores se definen explícitamente **acotados en $[0,1]$** y provistos de **protección frente a baja energía** mediante la energía de subbanda $E_{X,c}(t,b) = \sum_{f \in b} |X_c(t,f)|^2$ y el factor de puerta energética $g_{\text{low},c}(t,b)$:

$$g_{\text{low},c}(t,b) = \frac{E_{X,c}(t,b)}{E_{X,c}(t,b) + E_{\text{floor}}} \in [0, 1)$$

donde $E_{\text{floor}} > 0$ (`mix_energy_floor`) es un piso de energía del Mix **pendiente de calibración experimental en laboratorio** (distinto del piso puramente numérico $\varepsilon = \text{den\_eps}$). Cuando la subbanda del Mix tiende a silencio ($E_{X,c}(t,b) \ll E_{\text{floor}}$), $g_{\text{low},c}(t,b) \to 0$, evitando amplificación de ruido numérico en los indicadores relativos al Mix.

1. **Partición perceptual en subbandas $b \in \{1, \dots, B\}$:**
   Agrupación de los bins de frecuencia $f$ en bandas con significado acústico-musical (p. ej. Mel o bandas críticas: sub-graves, graves/cuerpo, zona fundamental/formantes vocales, presencia, sibilancias/aire, agudos extremos), evitando decisiones bin-a-bin aisladas.
2. **Índice combinado de transitoriedad / percusividad $p_{\text{perc}, c}(t,b) \in [0,1]$ (HPSS + flujo espectral, H3-04):**
   Se combinan explícitamente la descomposición armónico-percusiva por filtros de mediana ortogonales sobre $|X_c(t,f)|$ ($H_c, P_c$; FitzGerald, 2010; Driedger et al., 2014) y el flujo espectral rectificado normalizado por subbanda ($\text{SF}_c$; Bello et al., 2005):
   $$p_{\text{hpss}, c}(t,b) = \frac{\sum_{f \in b} P_c(t,f)^\gamma}{\sum_{f \in b} \big(H_c(t,f)^\gamma + P_c(t,f)^\gamma\big) + \varepsilon} \in [0,1]$$
   $$\text{SF}_c(t,b) = \frac{\sum_{f \in b} \max\big(0,\ |X_c(t,f)| - |X_c(t-1,f)|\big)}{\sum_{f \in b} |X_c(t,f)| + E_{\text{amp\_floor}}}, \qquad p_{\text{flux}, c}(t,b) = \frac{\text{SF}_c(t,b)}{\text{SF}_c(t,b) + \tau_{\text{flux}}} \in [0,1)$$
   $$p_{\text{perc}, c}(t,b) = g_{\text{low},c}(t,b) \cdot \Big((1 - \eta_{\text{flux}}) \, p_{\text{hpss}, c}(t,b) + \eta_{\text{flux}} \, p_{\text{flux}, c}(t,b)\Big) \in [0,1)$$
   con $\text{SF}_c(0,b) = 0$, piso de amplitud $E_{\text{amp\_floor}} = \sqrt{E_{\text{floor}}}$, exponente $\gamma > 0$, escala de flujo $\tau_{\text{flux}} > 0$ y peso de mezcla $\eta_{\text{flux}} \in [0,1]$ (parámetros sujetos a calibración en laboratorio). Valores próximos a $1$ sugieren ataques percusivos o transitorios sobre energía real del Mix; valores próximos a $0$ reflejan contenido sostenido o baja energía.
3. **Estimador heurístico/probabilístico de actividad vocal $a_{\text{voc}, c}(t) \in [0,1]$ (sin garantías absolutas, H3-05):**
   Señal estimada de actividad vocal obtenida ya sea de una razón espectral heurística en banda vocal con envolvente asimétrica o de un detector SVD externo opcional. Se establece explícitamente que $a_{\text{voc}, c}(t)$ es un **indicador incierto sujeto a falsos negativos** (susurros, respiraciones suaves, consonantes no sonoras o colas largas de reverberación vocal) **y falsos positivos** (instrumentos melódicos en rango vocal); por ello, ninguna regla basada en $a_{\text{voc},c}(t)$ garantiza por sí sola preservación absoluta y debe operar únicamente con compuertas suaves y piso mínimo $\kappa_{\min} > 0$.
4. **Indicadores intrínsecos de riesgo por modelo respecto al Mix (Cat. III, sin entrenamiento, acotados en $[0,1)$, H3-03 / H3-05 / H3-13):**
   - *Riesgo normalizado de contrafase o exceso en proyección colineal ($e^{\text{proj}} \in [0,1)$):*
     Sea $M_{k,c}^{\text{raw}}(t,f) = \frac{\operatorname{Re}(\widehat{S}_{k,c}(t,f) X_c^*(t,f))}{\max(|X_c(t,f)|^2,\ E_{\text{bin\_floor}})}$, donde $E_{\text{bin\_floor}} = E_{\text{floor}} / |b|$ protege los bins de energía casi nula, y sea la excursión promedio ponderada por energía de subbanda:
     $$\bar{d}_{k,c}^{\text{proj}}(t,b) = \frac{\sum_{f \in b} |X_c(t,f)|^2 \cdot \Big( \max(0, -M_{k,c}^{\text{raw}}(t,f)) + \max(0, M_{k,c}^{\text{raw}}(t,f) - 1) \Big)}{E_{X,c}(t,b) + E_{\text{floor}}}$$
     $$e_{k,c}^{\text{proj}}(t,b) = g_{\text{low},c}(t,b) \cdot \frac{\bar{d}_{k,c}^{\text{proj}}(t,b)}{\bar{d}_{k,c}^{\text{proj}}(t,b) + \tau_{\text{proj}}} \in [0, 1)$$
     con escala positiva $\tau_{\text{proj}} > 0$ (**pendiente de calibración en laboratorio**). *Alcance estricto:* mide únicamente excursiones colineales fuera de $[0,1]$ cuando el Mix tiene energía activa; **no** mide componente en cuadratura ni errores de fase con $M^{\text{raw}} \in [0,1]$, y queda garantizado $\in [0,1)$.
   - *Fracción normalizada de energía en cuadratura ($e^{\text{quad}} \in [0,1)$):*
     $$e_{k,c}^{\text{quad}}(t,b) = g_{\text{low},c}(t,b) \cdot \frac{\sum_{f \in b} \big|\operatorname{Im}\big(\widehat{S}_{k,c}(t,f) X_c^*(t,f)\big)\big|}{\sum_{f \in b} \big|\widehat{S}_{k,c}(t,f)\big|\,\big|X_c(t,f)\big| + E_{\text{floor}}} \in [0, 1)$$
     *Alcance estricto:* cuantifica únicamente la fracción energética ortogonal ($\pm 90^\circ$, proporcional a $|\sin\Delta\phi|$) respecto a $X_c$ bajo protección de baja energía $g_{\text{low},c}(t,b)$ y piso $E_{\text{floor}}$; **no** detecta inversiones puras de $180^\circ$ ($\sin\pi=0$) ni distingue signo del desfase. Tanto $e^{\text{proj}}$ como $e^{\text{quad}}$ son **señales heurísticas de riesgo**, nunca pruebas definitivas de error.
   - *Indicador heurístico de riesgo de fuga en baja probabilidad vocal ($e^{\text{sil}} \in [0,1)$, para `branch_sdi`):*
     Sea la razón energética acotada $R_{k,c}^{\text{voc}}(t,b) = \frac{\sum_{f \in b} |\widehat{S}_{voc,k,c}(t,f)|^2}{E_{X,c}(t,b) + E_{\text{floor}}} \ge 0$:
     $$e_{k,c}^{\text{sil}}(t,b) = \big(1 - a_{\text{voc}, c}(t)\big) \cdot g_{\text{low},c}(t,b) \cdot \frac{R_{k,c}^{\text{voc}}(t,b)}{R_{k,c}^{\text{voc}}(t,b) + \tau_{\text{sil\_ratio}}} \in [0, 1)$$
     con escala $\tau_{\text{sil\_ratio}} > 0$ (**pendiente de calibración en laboratorio**). La normalización racional garantiza acotación estricta en $[0,1)$ aun cuando $|\widehat{S}_{voc,k,c}|^2 > |X_c|^2$, y $g_{\text{low},c}$ evita falsas alarmas en silencios reales del Mix. **No** confirma silencio vocal ni prueba bleed.
   - *Indicador acotado de caída abrupta de envolvente en decaimientos ($e^{\text{decay}} \in [0,1)$, para `branch_sdv`):*
     Usando energía protegida por piso $E_{\text{floor}}$ para evitar singularidades $\log(0)$:
     $$\Delta_t \log E_{\cdot,c}(t,b) = \log\!\big(E_{\cdot,c}(t,b) + E_{\text{floor}}\big) - \log\!\big(E_{\cdot,c}(t-1,b) + E_{\text{floor}}\big), \qquad \Delta_t \log E_{\cdot,c}(0,b) = 0$$
     $$\delta_{k,c}^{\text{decay}}(t,b) = \max\!\Big(0,\ \Delta_t \log E_{\text{Mix},c}(t,b) - \Delta_t \log E_{\text{SDV},k,c}(t,b)\Big) \ge 0$$
     $$e_{k,c}^{\text{decay}}(t,b) = \big(1 - a_{\text{voc},c}(t)\big)\cdot a_{\text{voc\_rel},c}(t) \cdot g_{\text{low},c}(t,b) \cdot \frac{\delta_{k,c}^{\text{decay}}(t,b)}{\delta_{k,c}^{\text{decay}}(t,b) + \tau_{\text{decay}}} \in [0, 1)$$
     donde $\tau_{\text{decay}} > 0$ está **pendiente de calibración en laboratorio**, y $a_{\text{voc\_rel},c}(t) = \operatorname{clip}\!\big(\frac{a_{\text{voc},c}^{\text{env}}(t) - a_{\text{voc},c}(t)}{\tau_{\text{rel\_span}}},\ 0,\ 1\big) \in [0,1]$ (con escala $\tau_{\text{rel\_span}} \in (0,1]$, pendiente de calibración) indica ventanas activas de cola/relajación posterior a voz (cuando la envolvente lenta supera aún a la actividad instantánea descendente). Heurística sujeta a contraste auditivo.

### 3.3 Formulación matemática de las variantes adaptativas y de selección

Sea $\pi_k(b) > 0$ ($\sum_{k=1}^K \pi_k(b) = 1$) el peso base por subbanda del modelo $k$ (heredado de Investigación 1 o uniforme $1/K$), y sea $\tilde{S}_{k,c}(t,b) \in \mathbb{R}$ el **puntaje adaptativo neto** (término dependiente de contexto y heurísticas de riesgo):

$$\tilde{S}_{k,c}(t,b) = \alpha_{\text{reg}} \, \Phi_k\big(\mathbf{r}_c(t,b)\big) - \alpha_{\text{pen}} \, \Psi_{k,c}(t,b) \in \big(-\alpha_{\text{pen}},\ \alpha_{\text{reg}}\big]$$

donde ambos términos poseen **definición matemática explícita y acotación garantizada (H3-13)**:
- **Afinidad de régimen $\Phi_k(\mathbf{r}_c(t,b)) \in [0, 1]$:** Sea $\mathbf{u}_c(t,b) = \big(u_{1,c}(t,b), \dots, u_{D,c}(t,b)\big) \in [0,1]^D$ el vector de descriptores de régimen del Mix previamente acotados en $[0,1]$ (p. ej. transitoriedad $p_{\text{perc},c}(t,b)$, armonicidad complementaria $1 - p_{\text{perc},c}(t,b)$, actividad vocal $a_{\text{voc},c}(t)$, baja actividad sostenida $d_{\text{low},c}(t)$). Si el modelo $k$ dispone de perfil declarado en la subbanda $b$, representado mediante pesos convexos no negativos $\theta_{k,d}(b) \ge 0$ con $\sum_{d=1}^D \theta_{k,d}(b) = 1$, la afinidad se define como:
  $$\Phi_k\big(\mathbf{r}_c(t,b)\big) = \sum_{d=1}^D \theta_{k,d}(b) \, u_{d,c}(t,b) \in [0, 1]$$
  Si no existen perfiles declarados para $k$, se fija $\Phi_k(\mathbf{r}_c(t,b)) = 0 \in [0,1]$.
- **Penalización agregada acotada $\Psi_{k,c}(t,b) \in [0, 1)$:** Sea $\mathcal{M}_{\text{pen}}$ el subconjunto de indicadores intrínsecos de riesgo habilitados para la rama correspondiente ($\{e^{\text{proj}}, e^{\text{quad}}, e^{\text{decay}}\}$ en `branch_sdv`; $\{e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}\}$ en `branch_sdi`), donde cada indicador satisface $e_{k,c}^{(m)}(t,b) \in [0,1)$. Se define $\Psi_{k,c}(t,b)$ como **combinación convexa** con pesos no negativos normalizados $\omega_m \ge 0$, $\sum_{m \in \mathcal{M}_{\text{pen}}} \omega_m = 1$:
  $$\Psi_{k,c}(t,b) = \sum_{m \in \mathcal{M}_{\text{pen}}} \omega_m \, e_{k,c}^{(m)}(t,b) \in [0, 1) \qquad (\text{o } \Psi_{k,c}(t,b) = 0 \text{ si } \mathcal{M}_{\text{pen}} = \varnothing)$$
  *(Nota: cuando `reverb_decay_weight` $\alpha_{\text{rev}} \ge 0$ regula la relevancia relativa de $e^{\text{decay}}$ en `branch_sdv`, el vector de pesos de riesgo $(\omega_{\text{proj}}, \omega_{\text{quad}}, \omega_{\text{decay}})$ se normaliza previamente para sumar $1$ manteniendo $\Psi_{k,c} \in [0,1)$ sin exceder la cota unitaria. Todos los pesos $\theta_{k,d}(b), \omega_m$ y escalares $\alpha_{\text{reg}} \ge 0, \alpha_{\text{pen}} \ge 0$ permanecen pendientes de calibración experimental en laboratorio).*

Para garantizar **consistencia matemática exacta** con $\pi_k(b)$ (H3-02), el puntaje logarítmico total con temperatura $\beta \ge 0$ se define como $L_{k,c}(t,b) = \log \pi_k(b) + \beta \, \tilde{S}_{k,c}(t,b)$, equivalente al *softmax* con *prior* multiplicativo. A partir de esta formulación se definen cuatro variantes comparables:

#### Variante 1 — Ponderación adaptativa suave (*Prior-Consistent Softmax Gating* + Suavizado 2D)
1. **Pesos instantáneos con temperatura $\beta \ge 0$ y recuperación exacta de $\pi_k(b)$:**
   $$\tilde{w}_{k,c}(t,b) = \frac{\pi_k(b) \cdot \exp\big(\beta \, \tilde{S}_{k,c}(t,b)\big)}{\sum_{j=1}^K \pi_j(b) \cdot \exp\big(\beta \, \tilde{S}_{j,c}(t,b)\big)}$$
   - Cuando $\beta \to 0$ (o cuando $\tilde{S}_{k,c}(t,b)$ es igual para todo $k$), $\tilde{w}_{k,c}(t,b) \to \pi_k(b)$ **exactamente** (recuperando la media ponderada base de Investigación 1, y la media aritmética $1/K$ únicamente cuando $\pi_k(b) = 1/K$).
   - Cuando $\beta$ es moderado, realiza mezcla adaptativa modulando los pesos base; cuando $\beta \to \infty$, tiende a selección dura hacia $\arg\max_{k:\pi_k>0} \tilde{S}_{k,c}(t,b)$.
2. **Suavizado espacio-temporal sobre pesos, inicialización y condiciones de borde (H3-15):**
   Sea primero el suavizado frecuencial por subbanda (truncando $\mathcal{N}(b)$ en los extremos $b=1$ y $b=B$ y renormalizando $h_f(b,b')$ para mantener $\sum_{b'\in\mathcal{N}(b)} h_f(b,b') = 1$):
   $$\hat{w}_{k,c}^{(f)}(t,b) = \sum_{b' \in \mathcal{N}(b)} h_f(b, b') \, \tilde{w}_{k,c}(t, b') \in [0,1], \qquad \sum_{k=1}^K \hat{w}_{k,c}^{(f)}(t,b) = 1$$
   - **Modo causal por defecto (`"causal_ema"`):** Se inicializa en el borde izquierdo $t = 0$ directamente con $\hat{w}_{k,c}^{(f)}(0,b)$ y se aplica la recursión causal para $t = 1, \dots, T-1$ con $\lambda_t \in [0,1)$:
     $$w_{k,c}(0,b) = \frac{\hat{w}_{k,c}^{(f)}(0,b)}{\sum_{j=1}^K \hat{w}_{j,c}^{(f)}(0,b)}, \qquad \hat{w}_{k,c}(t,b) = \lambda_t \, w_{k,c}(t-1, b) + (1 - \lambda_t) \, \hat{w}_{k,c}^{(f)}(t,b)$$
     seguida de renormalización convexa $w_{k,c}(t,b) = \hat{w}_{k,c}(t,b) / \sum_j \hat{w}_{j,c}(t,b)$. Este modo es **estrictamente causal** (introduce retardo de grupo dependiente de $\lambda_t$).
   - **Suavizado *offline* bidireccional (`"offline_bidirectional_ema"`):** Dado que SDV-SDI procesa archivos completos fuera de línea, se define explícitamente una cascada de dos pasadas sin inventar muestras fuera de $[0, T-1]$:
     1. *Pasada hacia adelante ($t = 0 \to T-1$):* Inicialización en el borde izquierdo $u_{k,c}^{\rightarrow}(0,b) = \hat{w}_{k,c}^{(f)}(0,b)$ y recurrencia:
        $$u_{k,c}^{\rightarrow}(t,b) = \lambda_t \, u_{k,c}^{\rightarrow}(t-1,b) + (1 - \lambda_t) \, \hat{w}_{k,c}^{(f)}(t,b) \qquad (t = 1, \dots, T-1)$$
     2. *Pasada inversa ($t = T-1 \to 0$):* Condición de borde derecho fijada al estado final de la pasada directa $u_{k,c}^{\leftarrow}(T-1,b) = u_{k,c}^{\rightarrow}(T-1,b)$ y recurrencia regresiva:
        $$u_{k,c}^{\leftarrow}(t,b) = \lambda_t \, u_{k,c}^{\leftarrow}(t+1,b) + (1 - \lambda_t) \, u_{k,c}^{\rightarrow}(t,b) \qquad (t = T-2, \dots, 0)$$
     3. *Normalización final de seguridad numérica:* $w_{k,c}(t,b) = \frac{u_{k,c}^{\leftarrow}(t,b)}{\sum_{j=1}^K u_{j,c}^{\leftarrow}(t,b)}$ en todo $(t,b)$.
     - *Limitación matemática explícita:* Aunque la cascada directa-inversa intenta compensar en el interior del tema el desplazamiento temporal unilateral del EMA causal, en los **bordes finitos** ($t \approx 0$ y $t \approx T-1$) las condiciones iniciales introducen asimetría residual, y si tras el suavizado intervienen operaciones no lineales (interpolación, *clipping* o compuerta $\kappa_c$), **no se afirma respuesta de fase cero exacta ni eliminación garantizada del retardo**. Su comportamiento práctico frente a `"causal_ema"` se evalúa en el Experimento C2.
3. **Proyección a bins:** Se proyecta $w_{k,c}(t,b)$ a los bins $f$ mediante interpolación lineal suave entre centros de subbanda (manteniendo $\sum_k w_{k,c}(t,f) = 1$ por linealidad de la interpolación convexa) para obtener $w_{k,c}(t,f)$, y se combina en `mask_stft` ($M_c = \sum_k w_{k,c} M_{k,c}$) o `complex_stft` ($Z_c = \sum_k w_{k,c} Z_{k,c}$).

#### Variante 2 — Selección Dinámica de Subconjunto Competente (*DES / Top-$M$* adaptada heurísticamente)
Inspirada por analogía en Ko et al. (2008) y Britto et al. (2014) y formulada como hipótesis para intentar reducir la contribución de modelos desfavorables sin depender de un único modelo (advirtiendo que en audio ciego no existen vecindarios etiquetados de validación):
1. Usando el puntaje unificado $S_{k,c}^{\text{tot}}(t,b) = \log \pi_k(b) + \beta_{\text{des}} \tilde{S}_{k,c}(t,b)$ (donde $\beta_{\text{des}} > 0$ escala la fuerza adaptativa), se define el margen de competencia $\Delta_{\text{comp}} \ge 0$ respecto a $S_{\max,c}(t,b) = \max_j S_{j,c}^{\text{tot}}(t,b)$ (o restricción a los $M_{\text{top}}$ mejores):
   $$\mathcal{C}_c(t,b) = \Big\{ k \in \{1..K\} : S_{k,c}^{\text{tot}}(t,b) \ge S_{\max,c}(t,b) - \Delta_{\text{comp}} \Big\}$$
2. Se evalúa el *softmax* únicamente sobre $k \in \mathcal{C}_c(t,b)$ (asignando $\tilde{w}_{k,c}=0$ fuera de $\mathcal{C}_c$), aplicando después el mismo suavizado espacio-temporal $\lambda_t$ (con igual inicialización en $t=0$) y renormalización para suavizar transiciones de entrada y salida de modelos.

#### Variante 3 — Selección discreta regularizada por segmentos (*Viterbi / Histéresis*)
Orientada teóricamente a reducir la conmutación errática cuando se desea elegir un único modelo ganador por macro-segmento $m \in \{1, \dots, M\}$ (de duración $T_{\text{seg}}$):
1. **Programación dinámica (Viterbi) fuera de línea por subbanda (H3-14):**
   En `mask_stft` y `complex_stft`, la optimización se resuelve **de forma independiente para cada subbanda $b \in \{1, \dots, B\}$** (y en dominio `"waveform"` sobre banda completa **$B = 1$**, al no poder conmutarse por bandas directamente en forma de onda). Con $\bar{S}_{k,c}^{\text{tot}}(m,b) = \frac{1}{|m|}\sum_{t \in m} \big(\log\pi_k(b) + \beta_{\text{seg}} \tilde{S}_{k,c}(t,b)\big)$, se busca la trayectoria óptima $\mathbf{k}_{c,b}^* = (\hat{k}_{1,c,b}, \dots, \hat{k}_{M,c,b})$ minimizando el costo acumulado desde el **estado inicial $m = 1$ sin transición previa ficticia**:
   $$\mathbf{k}_{c,b}^* = \arg\min_{\{k_m \in \{1..K\}\}_{m=1}^M} \left[ -\bar{S}_{k_1, c}^{\text{tot}}(1,b) + \sum_{m=2}^M \Big( -\bar{S}_{k_m, c}^{\text{tot}}(m,b) + \lambda_{\text{switch}} \cdot \mathbb{1}[k_m \neq k_{m-1}] \Big) \right]$$
   mediante la recurrencia de Bellman $V_{c,b}(1, k) = -\bar{S}_{k,c}^{\text{tot}}(1, b)$ y, para $m = 2, \dots, M$:
   $$V_{c,b}(m, k) = -\bar{S}_{k,c}^{\text{tot}}(m, b) + \min_{j \in \{1..K\}} \Big( V_{c,b}(m-1, j) + \lambda_{\text{switch}} \cdot \mathbb{1}[k \neq j] \Big)$$
   con desempate determinista por mayor $\pi_k(b)$ y menor índice $k$. Esta formulación Viterbi requiere conocer todos los bloques $m=1\dots M$, por lo que es **fuera de línea (*offline*)**.
2. **Variante causal con histéresis:** Inicializada en $m=1$ con $\hat{k}_{1,c,b} = \arg\max_k \bar{S}_{k,c}^{\text{tot}}(1,b)$, solo cambia del modelo activo $k_{\text{curr}}$ a un candidato $k_{\text{cand}}$ si $\bar{S}_{k_{\text{cand}},c}^{\text{tot}} > \bar{S}_{k_{\text{curr}},c}^{\text{tot}} + \Delta_{\text{hyst}}$ durante al menos $N_{\text{hold}}$ bloques consecutivos.
3. **Transición sin cortes:** En todo cambio $\hat{k}_{m-1,c,b} \neq \hat{k}_{m,c,b}$, se aplica un *crossfade* coseno alzado sobre los pesos binarios (en `mask_stft` o `complex_stft`) o sobre las señales de onda alineadas en una ventana $T_{\text{xfade}}$ (en `waveform`, sujeto a verificación de correlación de fase local).

#### Variante 4 — Compuerta asimétrica guiada por actividad vocal (*Vocal-Presence Adaptive Gate*, H3-10 / H3-11)
Formulación específica independiente para `branch_sdi` y `branch_sdv` (usable de forma autónoma sobre pesos base o combinada con Variantes 1–2):
- **Envolvente causal asimétrica y cálculo operativo de `min_silence_hold_sec` y $d_{\text{low},c}(t)$:**
  Sea $\Delta t = H / f_s$ el paso temporal entre tramas STFT, $\alpha_{\text{att}} = \exp(-\Delta t / \tau_{\text{att\_voc}})$ y $\alpha_{\text{rel}} = \exp(-\Delta t / \tau_{\text{rel\_voc}})$ (con $\tau_{\text{rel\_voc}} \ge \tau_{\text{att\_voc}} > 0$). Partiendo de $a_{\text{voc},c}^{\text{env}}(0) = a_{\text{voc},c}(0)$, la envolvente asimétrica para $t \ge 1$ se define como:
  $$a_{\text{voc},c}^{\text{env}}(t) = \begin{cases} \alpha_{\text{att}} \, a_{\text{voc},c}^{\text{env}}(t-1) + (1 - \alpha_{\text{att}}) \, a_{\text{voc},c}(t), & \text{si } a_{\text{voc},c}(t) \ge a_{\text{voc},c}^{\text{env}}(t-1) \\ \alpha_{\text{rel}} \, a_{\text{voc},c}^{\text{env}}(t-1) + (1 - \alpha_{\text{rel}}) \, a_{\text{voc},c}(t), & \text{si } a_{\text{voc},c}(t) < a_{\text{voc},c}^{\text{env}}(t-1) \end{cases}$$
  A partir de esta envolvente se mantiene el contador causal de duración continua bajo el umbral $\tau_{\text{sil\_voc}} \in (0,1)$:
  $$n_{\text{low},c}(t) = \begin{cases} n_{\text{low},c}(t-1) + 1, & \text{si } a_{\text{voc},c}^{\text{env}}(t) < \tau_{\text{sil\_voc}} \\ 0, & \text{en otro caso} \end{cases}, \qquad n_{\text{low},c}(-1) = 0$$
  Sea $T_{\text{hold},c}(t) = n_{\text{low},c}(t) \cdot \Delta t$. Para impedir que pausas breves entre sílabas o respiraciones disparen la compuerta antes de `min_silence_hold_sec` ($T_{\text{min\_sil}} \ge 0$), la activación tras el tiempo de espera entra progresivamente con rampa `gate_ramp_ms` ($\tau_{\text{ramp}} > 0$) definiendo el **indicador suave de baja actividad vocal sostenida** $d_{\text{low},c}(t) \in [0,1]$:
  $$r_{\text{hold},c}(t) = \operatorname{clip}\!\left(\frac{T_{\text{hold},c}(t) - T_{\text{min\_sil}}}{\tau_{\text{ramp}}},\ 0,\ 1\right), \qquad d_{\text{low},c}(t) = r_{\text{hold},c}(t) \cdot \Big(1 - \sigma\!\big(\nu (a_{\text{voc},c}^{\text{env}}(t) - \tau_{\text{sil\_voc}})\big)\Big) \in [0,1]$$
  *(Nota causal vs. offline:* esta envolvente causal con $\tau_{\text{rel\_voc}}$ cubre colas sin mirar al futuro; si en el Experimento C2 se evalúa detección bidireccional offline, deberá declararse explícitamente).*
- **Acción operativa en `branch_sdi` (usando $d_{\text{low},c}(t)$ y riesgo $e_{k,c}^{\text{sil}}$):**
  1. Se incorpora el riesgo $e_{k,c}^{\text{sil}}(t,b)$ en $\Psi_{k,c}$ (opcionalmente modulado por $d_{\text{low},c}(t)$ cuando se desea restringir la penalización de bleed únicamente tras superar `min_silence_hold_sec`) para desplazar suavemente el peso hacia modelos vocales con menor energía residual en pasajes de baja presencia vocal.
  2. Si se habilita atenuación suave de resta vocal ($\kappa_{\min} < 1$), se calcula primero el factor objetivo $\kappa_c^{\text{raw}}(t) = 1 - (1 - \kappa_{\min}) \, d_{\text{low},c}(t) \in [\kappa_{\min}, 1]$ gobernado directamente por $d_{\text{low},c}(t)$, y se aplica recuperación anti-clic con $\alpha_{\text{att}}$ al reaparecer voz ($\kappa_c(0)=1$):
     $$\kappa_c(t) = \begin{cases} \alpha_{\text{att}}\,\kappa_c(t-1) + (1-\alpha_{\text{att}})\,\kappa_c^{\text{raw}}(t), & \text{si } \kappa_c^{\text{raw}}(t) > \kappa_c(t-1) \\ \kappa_c^{\text{raw}}(t), & \text{si } \kappa_c^{\text{raw}}(t) \le \kappa_c(t-1) \end{cases}, \qquad \widehat{S}_{voc,c}^{\text{gated}} = \kappa_c(t) \cdot \widehat{S}_{voc,c}$$
     *(Advertencia explícita: cuando $\kappa_c(t) < 1$, se atenúa intencionadamente la ganancia de $\widehat{S}_{voc,c}$ antes de restarla del Mix; este parámetro debe permanecer $\kappa_{\min} = 1$ en comparaciones estrictas de consenso puro y auditarse por separado para verificar que no deje escapar bleed vocal en SDI).*
- **Acción en `branch_sdv` (protección heurística de reverberación vocal en colas):**
  Durante ventanas de decaimiento posterior a voz ($a_{\text{voc\_rel},c}(t) > 0$), se activa el término de penalización ponderado por `reverb_decay_weight` ($\alpha_{\text{rev}} \ge 0$) sobre $e_{k,c}^{\text{decay}}(t,b)$ dentro de $\Psi_{k,c}$, desplazando peso hacia modelos instrumentales que no recorten bruscamente la envolvente respecto al Mix (hipótesis sujeta a verificación auditiva, pues un instrumento apagándose rápido también puede exhibir caída abrupta).

### 3.4 Tratamiento estéreo L/R y delimitación de modos (H3-06)

Para respetar la Regla Invariable 6 (independencia estéreo L/R) evitando ocultar acoplamientos tras una falsa neutralidad:
- **Nunca** se promedian ni mezclan las señales de audio $X_L(t,f)$ y $X_R(t,f)$ ni sus salidas iSTFT.
- Se distinguen explícitamente **dos modos con distinto estatus normativo**:
  1. **`"independent_lr_gating"` (modo estrictamente conforme con la independencia L/R):** Cada canal $c \in \{L, R\}$ calcula sus propios descriptores $\mathbf{r}_c$, puntajes $\tilde{S}_{k,c}$ y pesos $w_{k,c}$ de forma completamente autónoma sin consultar al canal opuesto. Es la referencia base fiel a la Regla Invariable 6.
  2. **`"shared_read_only_regime"` (variante experimental de decisión estéreo acoplada):** Para explorar la reducción de *stereo jitter*, los descriptores de régimen de ambos canales activos se combinan en solo lectura (p. ej. agregando puntajes con compuerta $\gamma_c$ controlada por `silent_channel_ratio` $\tau_{\text{sil}}$ sin mezclar audio L/R) **para producir un único vector de pesos acoplado $w_k(t,f)$**, que luego se aplica por separado a $M_{k,L}/\widehat{S}_{k,L}$ y $M_{k,R}/\widehat{S}_{k,R}$ con iSTFT independientes. *Delimitación obligatoria:* aunque no hace downmix mono de audio, **sí acopla la decisión de selección entre L y R**, por lo que se clasifica como variante experimental acoplada cuya conveniencia frente a `"independent_lr_gating"` solo puede decidirse mediante evaluación auditiva sobre imágenes estéreo asimétricas y centradas.

---

## 4. Etapa 4 — Análisis de riesgos

1. **Riesgo de artefactos por conmutación (*Musical Noise*, *Zipper Noise* y discontinuidad de fase):**
   - *Mecanismo:* Cambios rápidos de peso o selección discreta entre modelos con distinta respuesta espectral generan modulación artificial de amplitud (*zipper noise*), islas espectrales en STFT (*musical noise*, Cappé 1994) y saltos de fase o cancelación durante *crossfades* en `waveform`.
   - *Mitigación conceptual propuesta (pendiente de prueba auditiva):* Prohibición de `argmax` bin-a-bin sin suavizado; interpolación suave entre subbandas; suavizado temporal causal o *offline* bidireccional $\lambda_t$ o penalización Viterbi $\lambda_{\text{switch}}$; preferencia por Vía B (`mask_stft`) o `complex_stft` acreditado para adaptación fina en $(t,b)$, restringiendo `waveform` a conmutación macro de segmentos con verificación de correlación de fase local.

2. **Riesgo de error de clasificación de régimen (Falsos negativos y falsos positivos):**
   - *Falso negativo de actividad vocal en SDI:* Si $a_{\text{voc},c}(t)$ clasifica erróneamente un susurro, respiración o cola suave de reverberación como "silencio vocal", dejaría pasar *bleed* vocal hacia **SDI** o impediría limpiar los últimos ecos de la voz.
   - *Falso positivo percusivo/armónico en HPSS:* Un vibrato rápido o sibilancia intensa ("s", "t") puede elevar $p_{\text{perc}}$, desviando peso hacia un modelo diseñado para batería en lugar de voz.
   - *Mitigación conceptual propuesta (sujeta a calibración empírica):* Utilizar compuertas **suaves** (no cortes binarios a cero), histéresis asimétrica con `min_silence_hold_sec` y relajación lenta en decaimientos, y pruebas de ablación específicas sobre sibilancias y colas.

3. **Riesgo de desestabilización estéreo L/R (*Stereo Jitter* / desplazamiento de panorama, H3-06):**
   - *Mecanismo:* Si en `"independent_lr_gating"` (modo estrictamente independiente) el canal $L$ selecciona al Modelo A y el canal $R$ al Modelo B, una fuente centrada puede oscilar lateralmente (*stereo jitter*). Por el contrario, si `"shared_read_only_regime"` (variante de decisión acoplada) fuerza pesos idénticos entre L y R cuando hay instrumentos fuertemente panoramizados o reverberación asimétrica, podría suboptimizar uno de los canales.
   - *Mitigación:* Mantener `"independent_lr_gating"` como referencia conforme a la independencia L/R y evaluar experimentalmente `"shared_read_only_regime"` como variante acoplada midiendo $\Delta \text{ILD}(t,f)$ y escuchando pasajes con fuentes centradas y asimétricas.

4. **Riesgo de sobreajuste heurístico y dependencia de metadatos de modelo:**
   - *Mecanismo:* Si el selector asigna afinidades $\Phi_k(\mathbf{r})$ mediante reglas rígidas diseñadas para una lista fija de modelos, puede degradarse al sustituir modelos o cambiar de género musical (rock denso vs. balada acústica vs. ópera/coros).
   - *Mitigación:* Separar la arquitectura general del selector (parámetros explícitos y trazables) de perfiles declarados opcionales; si no existen perfiles declarados, degradar de forma determinista a pesos base $\pi_k$ o únicamente a las heurísticas intrínsecas respecto al Mix debidamente acotadas.

5. **Riesgo de confundir consenso estadístico o métricas predictivas con calidad perceptual (Torcoli et al., 2021):**
   - *Mecanismo:* Utilizar predictores entrenados en habla (p. ej. NISQA/SRMR) o penalizar cualquier desviación respecto al promedio puede castigar reverberación musical natural o detalles minoritarios legítimos.
   - *Mitigación:* No emplear métricas de calidad telefónica sin validación musical; validar toda regla adaptativa en escucha ciega comparada contra Inv. 1 e Inv. 2.

6. **Complejidad computacional asintótica (sin estimaciones empíricas no medidas, H3-09):**
   - El análisis espectral de entrada y reconstrucción requiere $O(T \cdot F \log F)$ por señal mediante FFT/STFT; el filtrado mediano de HPSS escala como $O(T \cdot F \cdot (L_t + L_f))$ (o $O(T \cdot F \cdot (L_t \log L_t + L_f \log L_f))$ según implementación de ventana deslizante, dependiente de las longitudes de filtro $(L_t, L_f)$); el cálculo de flujo, *gating* y suavizado 2D sobre subbandas es $O(K \cdot T \cdot B)$ (con $B \ll F$); y Viterbi sobre $B$ bandas, $M$ bloques y $K$ entradas es $O(B \cdot M \cdot K^2)$. El coste real en tiempo de ejecución dependerá de la implementación concreta y no debe anticiparse mediante multiplicadores numéricos sin mediciones reales.

---

## 5. Etapa 5 — Criterios de evaluación

Las evaluaciones objetivas y auditivas se documentan por separado, tomando como **líneas base obligatorias de comparación** las arquitecturas ya cerradas de **Investigación 1** (Media aritmética Vía B/Vía A) e **Investigación 2** (Mediana y Huber IRLS).

### 5.1 Métricas objetivas específicas de Investigación 3

*(Ninguna de estas métricas demuestra por sí sola mejora perceptual; sirven para diagnosticar comportamiento dinámico y detectar riesgos de artefacto).*

- **Tasa de conmutación y entropía de selección:**
  - *Switch rate* (en selección discreta/DES): porcentaje de transiciones de ganador o de subconjunto por segundo y por banda.
  - Entropía normalizada de pesos $H_w(t,b) = -\frac{1}{\log K} \sum_k w_{k,c}(t,b) \log(w_{k,c}(t,b) + \varepsilon)$: distingue cuándo el sistema actúa como promedio ($H_w \approx 1$) vs. selector estricto ($H_w \approx 0$).
- **Continuidad y rugosidad temporal:**
  - Variación total temporal de pesos $\text{TV}_t(w) = \frac{1}{TB}\sum_{t,b}\sum_k |w_{k,c}(t,b) - w_{k,c}(t-1,b)|$ y **Flujo espectral diferencial** frente a la media aritmética de Investigación 1 para cuantificar aparición de *musical noise* o *zipper noise*.
- **Atribución y divergencia minoritaria compatible con Mediana y Huber IRLS respecto a Investigación 2 (H3-09 / H3-17):**
  Dado que estimadores robustos de Investigación 2 tienen naturaleza distinta frente a la ponderación lineal adaptativa, se separa estrictamente cómo se realiza la atribución según la línea base de Investigación 2 evaluada en regiones activas ($g_{\text{low},c}(t,b) \ge \tau_{\text{act}}$, umbral pendiente de calibración):
  1. *Divergencia directa entre salidas:* Sea $\Delta_{\text{Inv3},\text{Inv2},c}(t,b) = |M_c^{\text{Inv3}}(t,b) - M_c^{\text{Inv2}}(t,b)|$ en `mask_stft` (o distancia energética normalizada $\frac{\|\widehat{S}_c^{\text{Inv3}}(t,b) - \widehat{S}_c^{\text{Inv2}}(t,b)\|_2}{\sqrt{E_{X,c}(t,b) + E_{\text{floor}}}}$ en Vía A).
  2. *Reglas de atribución para la **Mediana** ($K$ impar y $K$ par) sin asumir pesos continuos:* Para valores ordenados $y_{(1)} \le \dots \le y_{(K)}$, la mediana devuelve $y_{((K+1)/2)}$ si $K$ es impar y el **promedio de los dos valores centrales** $\frac{1}{2}(y_{(K/2)} + y_{(K/2+1)})$ si $K$ es par (de modo que con $K$ par puede no coincidir con ninguna entrada). Por ello se define la distancia de cada modelo al resultado mediano ($d_k^{\text{med}}(t,b) = |M_{k,c}(t,b) - M_c^{\text{med}}(t,b)|$ en `mask_stft`, o norma L2 equivalente en Vía A), la distancia mínima $d_{\min}^{\text{med}}(t,b) = \min_k d_k^{\text{med}}(t,b)$ y el **conjunto completo de modelos más próximos al valor mediano**:
     $$\mathcal{K}_{\text{prox}}^{\text{med}}(t,b) = \Big\{ k \in \{1..K\} : \big|d_k^{\text{med}}(t,b) - d_{\min}^{\text{med}}(t,b)\big| \le \varepsilon_{\text{tie}} \Big\}$$
     *(Con $K$ par y dos valores centrales distintos, ambos modelos centrales equidistan exactamente del promedio mediano y pertenecen simultáneamente a $\mathcal{K}_{\text{prox}}^{\text{med}}$)*. Se registra el conjunto completo $\mathcal{K}_{\text{prox}}^{\text{med}}(t,b)$ y, si se requiere un representante escalar único `median_nearest_rep`, el empate se resuelve determinísticamente eligiendo el **menor índice $k \in \mathcal{K}_{\text{prox}}^{\text{med}}(t,b)$**. **Prohibición explícita:** esta proximidad ordinal **no** se transforma en peso lineal de combinación ni representa un vector de pesos de la mediana.
  3. *Distinción frente a los pesos efectivos de **Huber IRLS**:* A diferencia de la mediana, cuando Huber IRLS de Investigación 2 converge (sin disparar el *fallback* de `irls_non_converged`), sí produce un vector explícito de **pesos efectivos normalizados** en su iteración final ($\tilde{\alpha}_{k,c}^{\text{Huber}}(t,b) \in [0,1]$, $\sum_k \tilde{\alpha}_{k,c}^{\text{Huber}} = 1$). Por tanto, en `report.json` la atribución de proximidad $\mathcal{K}_{\text{prox}}^{\text{med}}$ de la mediana y los pesos efectivos $\tilde{\alpha}_{k,c}^{\text{Huber}}$ de Huber se reportan en campos separados sin mezclar sus definiciones (y ante `irls_non_converged`, se registra el criterio de respaldo elegido en Inv. 2 sin fabricar pesos IRLS falsos).
  4. *Detección de divergencia hacia estimación minoritaria:* En toda celda $(t,b)$ donde un modelo $k^*$ discrepa de la salida de Inv. 2 ($d_{k^*,\text{Inv2},c}(t,b) > \delta_{\text{out}}$), se registra divergencia minoritaria cuando la salida de Inv. 3 se aparta de Inv. 2 ($\Delta_{\text{Inv3},\text{Inv2},c}(t,b) > \delta_{\text{div}}$) **y** reduce la distancia hacia $k^*$ ($d_{k^*,\text{Inv3},c}(t,b) < d_{k^*,\text{Inv2},c}(t,b) - \delta_{\text{prox}}$), adjuntando el peso adaptativo asignado por Inv. 3 ($w_{k^*,c}^{\text{Inv3}}$ o $\hat{k}_c = k^*$).
  - **Advertencia metodológica:** Ninguna de estas atribuciones ($\mathcal{K}_{\text{prox}}^{\text{med}}$, $\tilde{\alpha}_{k,c}^{\text{Huber}}$, $w_{k,c}^{\text{Inv3}}$ ni la tasa de divergencia minoritaria) constituye evidencia de calidad perceptual ni demuestra preservación de detalle musical legítimo; sirven exclusivamente para localizar pasajes candidatos a inspección auditiva obligatoria.
- **Coherencia intercanal estéreo ($\Delta \text{ILD}$ y correlación L/R):** Comparación de la variación de diferencia de nivel interaural respecto al Mix Original y a las líneas base Inv. 1/Inv. 2.
- **Comparación con cota oráculo (únicamente en datasets sintéticos con referencia conocida):** Medición de qué fracción de la brecha entre la mejor línea base estática/robusta (Inv. 1/2) y el selector *Oráculo* ideal logra recuperar el selector ciego adaptativo.

### 5.2 Criterios de evaluación auditiva (prioritarios y eliminatorios)

1. **Ausencia de artefactos de transición (criterio eliminatorio):** En pasajes con entradas/salidas rápidas de voz y cambios de densidad instrumental, comprobar que no hay clics, bombeo (*pumping*), saltos bruscos de timbre ni burbujeo metálico (*musical/zipper noise*).
2. **Evaluación de detalles minoritarios frente a Inv. 1 e Inv. 2:** Comprobar en escucha A/B contra Inv. 1 e Inv. 2 en pasajes de ataque transitorio y colas vocales (donde los estimadores robustos de Inv. 2 presentan riesgo teórico de atenuar detalles minoritarios) si el sistema adaptativo los conserva mejor, igual o peor sin introducir artefactos.
3. **Evaluación de pasajes instrumentales en SDI:** Verificar en escucha A/B si la compuerta adaptativa por actividad vocal reduce *bleed* sin introducir *hollowing*, cortes de inicios de frases ni mutilación de respiraciones o colas al reaparecer la voz.
4. **Estabilidad de imagen estéreo L/R:** Comprobar con auriculares que no aparece desplazamiento ni temblor espacial en voces centradas, coros panorámicos ni colas de reverberación estéreo.

### 5.3 Diseño de experimentos controlados futuros (Sección 5 del Plan)

1. **Experimento C1 (Aislamiento del efecto adaptativo frente a Inv. 1 e Inv. 2):** Manteniendo fijo el mismo conjunto de $K \ge 3$ modelos complementarios (p. ej. espectral + waveform + especialista vocal), comparar en Vía B ($M^{(proj)}$):
   - Media aritmética (Inv. 1)
   - Mediana / Huber IRLS (Inv. 2)
   - *Soft Gating* adaptativo por subbandas y régimen HPSS/actividad (Inv. 3, Var. 1)
   - *DES* dinámico (Inv. 3, Var. 2)
   - Viterbi / Histéresis por bloques (Inv. 3, Var. 3)
2. **Experimento C2 (Ablación de suavizado y régimen L/R):** Evaluar el efecto de $\lambda_t$, $\lambda_{\text{switch}}$ y comparar `"independent_lr_gating"` vs. `"shared_read_only_regime"` sobre estabilidad espacial y *musical noise*.
3. **Experimento C3 (Vía A `complex_stft` / `waveform` vs. Vía B `mask_stft` en modo adaptativo):** Evaluar el coste perceptual de variar pesos en dominio complejo frente a máscaras proyectadas sobre fase del Mix.

---

## 6. Etapa 6 — Especificación técnica (Conceptual, sin implementación)

### 6.1 Contrato de entradas y acreditación de alineación temporal y polaridad (H3-07 / H3-16)

Hereda las 5 validaciones previas sin alterar audio definidas en Investigación 1 (`sample_rate` idéntico al Mix, estéreo 2 canales L/R exactos, longitud exacta $N$ muestras, finitud sin `NaN`/`Inf`, hashes SHA-256) más las etiquetas de alcance `target_scope` definidas en Investigación 2. Admite $K \ge 2$ entradas acreditadas por rama (`branch_sdv`, `branch_sdi`).

Para acreditar la alineación temporal y polaridad respecto al Mix Original **sin modificar audio** se separan estrictamente dos niveles de verificación:

1. **Acreditación primaria obligatoria por procedencia, trazabilidad y metadatos de generación:**
   - **Trazabilidad al Mix de origen:** Cada estimación $\widehat{S}_{k,c}$ debe acreditar vinculación trazable al mismo archivo Mix Original (`source_mix_sha256` o identificador común de sesión de origen), idéntico `sample_rate` y exacta correspondencia de longitud en $N$ muestras (sin recortes, truncamientos ni concatenaciones posteriores).
   - **Trazabilidad de recortes, *offsets* y latencia conocida:** El contrato de entrada debe acreditar ausencia de desplazamiento o recorte residual (`declared_offset_samples == 0`, `declared_trim_samples == 0`, `known_residual_lag_samples == 0` tras compensación propia de latencia del modelo separador) y polaridad nominal no invertida (`declared_polarity_inverted == false`).
   - **Acción determinista ante incumplimiento:** Toda entrada que carezca de trazabilidad al Mix de origen, no iguale $N$ muestras o declare recorte, *offset*, latencia residual no nula o polaridad invertida se **rechaza** antes del consenso (`rejected_unaligned_inputs` en `report.json`). Queda **estrictamente prohibido** aplicar desplazamientos temporales o inversiones de polaridad automáticos (Sección 10). Si tras los rechazos restan $< 2$ entradas acreditadas en la rama, se **suspende el consenso adaptativo** en esa rama registrando el motivo en `report.json`.
2. **Correlación cruzada normalizada (NCC) exclusivamente como herramienta diagnóstica auxiliar:**
   - En ventanas activas con energía por encima de `align_energy_floor` por canal $c \in \{L, R\}$, puede calcularse la NCC sobre retardos $\Delta n \in [-L_{\text{lag}}, +L_{\text{lag}}]$:
     $$\rho_{k,c}^{(w)}(\Delta n) = \frac{\sum_{n \in w} x_c(n)\,\hat{s}_{k,c}(n + \Delta n)}{\sqrt{\sum_{n \in w} x_c(n)^2 \cdot \sum_{n \in w} \hat{s}_{k,c}(n + \Delta n)^2} + \varepsilon}$$
   - **Regla de no automatización diagnóstica:** La NCC se registra únicamente como **indicador diagnóstico auxiliar** (`alignment_ncc_diagnostic` en `report.json`), **no** como prueba universal de alineación ni de polaridad. En separación musical real, un *stem* limpio (p. ej. voz esporádica o instrumento en contrafase parcial respecto a otro instrumento de la mezcla) puede presentar correlación baja o localmente negativa frente al Mix Original sin estar desalineado ni invertido. Por tanto, **una correlación baja o negativa respecto al Mix nunca debe interpretarse automáticamente como desalineación ni inversión de polaridad**, ni disparar rechazo automático por sí sola ni ajustes sobre la señal.

### 6.2 Parámetros específicos configurables (independientes por rama)

*(Nota de fase documental: todos los umbrales numéricos y escalas de calibración física/perceptual marcados como "pendiente de calibración" no deben fijarse con constantes arbitrarias definitivas hasta ejecutar el laboratorio de pruebas C1–C3).*

- `fusion_domain`: `"mask_stft"` (Vía B) | `"complex_stft"` (Vía A espectral complejo) | `"waveform"` (Vía A temporal, restringida a Variante 3 en banda completa $B=1$ con *crossfade* y verificación de correlación de fase).
- `mask_extraction_mode` (si `"mask_stft"`): `"projected_real"` ($M^{(proj)} \in [0,1]$) | `"magnitude_ratio"` ($M^{(mag)} \in [0,1]$).
- `adaptive_mode`: `"subband_soft_gating"` | `"dynamic_ensemble_selection"` | `"viterbi_segment_selection"` | `"hysteresis_segment_selection"` | `"vocal_presence_adaptive_gate"` (y flag opcional `enable_vocal_gate: bool` para componer Variante 4 con Variantes 1–2).
- `band_scheme`: `"mel_bands"` | `"critical_bark"` | `"custom_hz_edges"` (número de subbandas $B$, o $B=1$ en `"waveform"`), con `band_interp`: `"linear_center"` para transición suave entre bandas.
- `regime_cues`: lista opcional habilitada de `["hpss_percussiveness", "spectral_flux_onset", "vocal_activity_heuristic", "projection_excess_risk", "quadrature_fraction_risk", "silent_vocal_bleed_risk", "reverb_decay_risk"]`.
- `alignment_verification` (H3-07 / H3-16): `require_mix_provenance_sha256: bool`, `require_zero_declared_offset_and_trim: bool`, `require_compensated_latency_metadata: bool`; diagnóstico auxiliar opcional `enable_ncc_diagnostic: bool` con `align_max_lag_samples` ($L_{\text{lag}}$) y `align_energy_floor` *(parámetros diagnósticos sujetos a calibración en laboratorio, sin rechazo automático por NCC baja/negativa)*.
- `energy_floors_and_scales` (H3-03 / H3-13): `mix_energy_floor` ($E_{\text{floor}} > 0$), `proj_excess_scale` ($\tau_{\text{proj}} > 0$), `sil_ratio_scale` ($\tau_{\text{sil\_ratio}} > 0$), `decay_slope_scale` ($\tau_{\text{decay}} > 0$), `rel_span_scale` ($\tau_{\text{rel\_span}} \in (0,1]$) *(todos pendientes de calibración experimental en laboratorio)*.
- `transient_params` (si HPSS/flujo habilitados): `hpss_time_kernel` ($L_t$), `hpss_freq_kernel` ($L_f$), `hpss_gamma` ($\gamma > 0$), `flux_scale` ($\tau_{\text{flux}} > 0$), `flux_mix_weight` ($\eta_{\text{flux}} \in [0,1]$).
- `model_profiles` (opcional): diccionario de pesos convexos de afinidad declarada por entrada $\theta_{k,d}(b) \ge 0$ con $\sum_d \theta_{k,d}(b) = 1$ (si se omite, $\Phi_k = 0$); `penalty_convex_weights` $\omega_m \ge 0$ con $\sum_{m \in \mathcal{M}_{\text{pen}}} \omega_m = 1$ *(pendientes de calibración)*; `prior_weights` $\pi_k(b) > 0$ con $\sum_{k=1}^K \pi_k(b) = 1$ (uniforme $1/K$ por defecto).
- `gating_params`:
  - `softmax_temperature` ($\beta \ge 0$); `alpha_reg` ($\alpha_{\text{reg}} \ge 0$), `alpha_pen` ($\alpha_{\text{pen}} \ge 0$);
  - `des_margin` ($\Delta_{\text{comp}} \ge 0$) o `des_top_m` ($1 \le M_{\text{top}} \le K$), `des_scale` ($\beta_{\text{des}} > 0$);
  - `temporal_ema` ($\lambda_t \in [0,1)$), `smoothing_causality` (`"causal_ema"` | `"offline_bidirectional_ema"`), `band_smooth_radius` (entero $\ge 0$);
  - `viterbi_switch_penalty` ($\lambda_{\text{switch}} > 0$), `segment_duration_sec` ($T_{\text{seg}} > 0$), `xfade_duration_sec` ($T_{\text{xfade}} \ge 0$);
  - `hysteresis_margin` ($\Delta_{\text{hyst}} \ge 0$), `hysteresis_hold_blocks` ($N_{\text{hold}} \ge 1$).
- `vocal_gate_params` (Variante 4, H3-10 / H3-11):
  - `kappa_min` ($\kappa_{\min} \in (0, 1]$, por defecto `1.0` cuando se evalúa consenso puro sin atenuación de resta);
  - `tau_sil_voc` ($\tau_{\text{sil\_voc}} \in (0,1)$), `gate_slope` ($\nu > 0$);
  - `vad_attack_ms` ($\tau_{\text{att\_voc}} > 0$), `vad_release_ms` ($\tau_{\text{rel\_voc}} \ge \tau_{\text{att\_voc}}$), `min_silence_hold_sec` ($T_{\text{min\_sil}} \ge 0$), `gate_ramp_ms` ($\tau_{\text{ramp}} > 0$);
  - `reverb_decay_weight` ($\alpha_{\text{rev}} \ge 0$, aplicable en `branch_sdv` dentro de la normalización convexa de $\Psi_{k,c}$).
- `stereo_gating_mode`: `"independent_lr_gating"` *(modo conforme a independencia L/R)* | `"shared_read_only_regime"` *(variante experimental de decisión estéreo acoplada con `silent_channel_ratio` $\tau_{\text{sil}} \in (0,1)$)*.
- `safety_fallback`: piso numérico `den_eps` (p. ej. `1e-12`), tolerancia de suma `sum_tol` (p. ej. `1e-6`) y tolerancia de empate `tie_eps` ($\varepsilon_{\text{tie}}$ para $\mathcal{K}_{\text{prox}}^{\text{med}}$).

### 6.3 Secuencia operativa y reglas deterministas de seguridad

1. **Acreditación previa de entradas y análisis de solo lectura del Mix Original:** Ejecutar las validaciones de contrato y la acreditación de alineación por procedencia, longitud exacta $N$, recortes, *offsets* y latencia (Sección 6.1), rechazando sin modificar audio las entradas no acreditadas y suspendiendo el consenso si restan $< 2$ entradas; opcionalmente registrar el diagnóstico auxiliar NCC; calcular $X_c(t,f)$ (STFT bajo condiciones COLA/NOLA de Inv. 1) y extraer los descriptores $\mathbf{r}_c(t,b) \in [0,1]$ habilitados (con protección de baja energía $g_{\text{low},c}$) sin modificar $X_c(t,f)$ ni mezclar audio L y R.
2. **Cálculo de puntajes $\tilde{S}_{k,c}(t,b)$ y sanitización numérica:** Evaluar $\Phi_k \in [0,1]$ y $\Psi_{k,c} \in [0,1)$ garantizando $\tilde{S}_{k,c} \in (-\alpha_{\text{pen}}, \alpha_{\text{reg}}]$. Si cualquier rasgo, puntaje o exponencial produce `NaN`/`Inf` o el denominador del *softmax* o normalización es inválido ($\le \text{den\_eps}$), aplicar **fallback determinista inmediato** a los pesos base $\pi_k(b)$ (equivalente a promedio ponderado estático de Investigación 1) incrementando el contador `adaptive_fallback_to_prior`.
3. **Suavizado, inicialización, normalización convexa y alcance real de la validación de pesos (H3-08 / H3-14 / H3-15):** Ejecutar *DES*, *softmax* con prior $\pi_k(b)$, Viterbi por subbanda (con $m=1$ sin transición previa) o histéresis; inicializar el suavizado temporal en $t=0$ con $\hat{w}_{k,c}^{(f)}(0,b)$ según `"causal_ema"` o `"offline_bidirectional_ema"` (pasada directa $0 \to T-1$ seguida de pasada inversa $T-1 \to 0$ con condición de borde $u^{\leftarrow}(T-1,b) = u^{\rightarrow}(T-1,b)$); interpolar a bins, renormalizar y verificar $w_{k,c}(t,f) \in [0,1]$ y $|\sum_{k=1}^K w_{k,c}(t,f) - 1| \le \text{sum\_tol}$ en todo $(t,f)$. *Alcance estricto:* esta propiedad garantiza únicamente que la estimación combinada permanezca dentro de la **envolvente convexa** de las $K$ entradas (evitando extrapolaciones fuera de $[0,1]$ en `mask_stft`), **sin garantizar por sí sola invariancia de nivel ni ausencia de coloración espectral** (en `complex_stft` o `waveform` puede existir atenuación por diferencias de fase entre modelos, y en Variante 4 con $\kappa_{\min} < 1$ el factor $\kappa_c(t)$ atenúa deliberadamente la resta vocal).
4. **Cierre de segmento en `waveform` (si aplica):** Si `fusion_domain == "waveform"` con Variante 3 ($B=1$) y $\hat{k}_m \neq \hat{k}_{m-1}$, calcular la correlación de fase local en la ventana de cruce $T_{\text{xfade}}$; si la correlación cruzada normalizada cae por debajo de un umbral de seguridad (riesgo de cancelación en contrafase), registrar `xfade_phase_warning` y evitar la conmutación o degradar a peso base en esa frontera según configuración.
5. **Derivación final desde el Mix Original:** Calcular $\widehat{S}_{inst,c}$ / $M_{inst,c}$ y $\widehat{S}_{voc,c}$ / $M_{voc,c}$ de forma independiente y obtener $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ manteniendo L y R separados en iSTFT y exportación PCM sin postprocesado prohibido.

### 6.4 Salidas y trazabilidad adicional (`report.json`)

Además de `SDV.wav`, `SDI.wav` y los campos estándar:
- Registrar métricas resumidas de comportamiento adaptativo y validación por rama (`branch_sdv`, `branch_sdi`): estado de acreditación y suspensiones (`rejected_unaligned_inputs`, `consensus_suspended_reason`, diagnóstico auxiliar `alignment_ncc_diagnostic`), entropía promedio de pesos $H_w$, tasa de conmutación (*switch rate*), variación temporal media $\text{TV}_t(w)$, métricas de divergencia y atribución diferenciadas respecto a Inv. 2 (conjunto $\mathcal{K}_{\text{prox}}^{\text{med}}$ con desempate determinista para Mediana en $K$ par o impar vs. pesos efectivos normalizados $\tilde{\alpha}_{k,c}^{\text{Huber}}$ para Huber IRLS, aclarando que ninguna implica preservación perceptual), uso relativo promedio $\bar{w}_k$ por modelo y banda, porcentaje de frames con `d_low` $> 0$ y valor promedio de $\kappa_c(t)$, contadores `adaptive_fallback_to_prior` y `xfade_phase_warning`, y distribución diagnóstica del residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Demostrado en la bibliografía vs. Hipótesis para SDV-SDI_SGM

| Aspecto técnico | Demostrado en la bibliografía externa | Hipótesis propuesta para SDV-SDI_SGM (no probada aún) |
| :--- | :--- | :--- |
| **Fusión dinámica vs. selección de 1 modelo** | Pesos dinámicos (DNN supervisada) superaron a selección única en SDR en mejora de habla y extracción vocal en sus condiciones experimentales (Jaureguiberry et al., 2016). | El enrutamiento suave por subbandas y régimen del Mix puede aproximar parte de esa ganancia **sin requerir entrenamiento supervisado ni referencia limpia**. |
| **Especialización por stem y por bandas** | En MDX23/MVSEP, HT Demucs y MDX-Net destacan en stems distintos (Solovyev et al., 2023), y arquitecturas por subbandas mejoran separación multi-*stem* (Luo & Yu, 2023; Lu et al., 2023). | Enrutar por subbandas + índice combinado HPSS/flujo **podría** proteger ataques instrumentales y sibilancias minoritarias mejor que Inv. 1 e Inv. 2 *(hipótesis; limitación teórica: errores en detección de régimen pueden desviar peso al modelo incorrecto)*. |
| **DES (subconjunto competente)** | Seleccionar un subconjunto local competente mejora frente a un clasificador único en clasificación supervisada con validación etiquetada (Ko et al., 2008; Britto et al., 2014). | Adaptar DES suavizado en $(t,b)$ sin etiquetas locales **podría** filtrar modelos desfavorables manteniendo cierta reducción de varianza *(hipótesis; limitación teórica: sin validación etiquetada puede excluir un modelo minoritario válido)*. |
| **Consistencia STFT y *musical noise* (H3-12 / H3-19)** | En reducción de ruido de habla, las variaciones rápidas de ganancia generan *musical noise* y el suavizado *decision-directed* atenúa esa varianza (Ephraim & Malah, 1984; Cappé, 1994). Por separado, en mejora de habla profunda, las proyecciones diferenciables de consistencia STFT y mezcla mejoraron SI-SDR en +0.7 dB sobre máscaras complejas al evitar espectrogramas fuera de la imagen STFT válida (Wisdom et al., 2019). | El suavizado $\lambda_t$ + interpolación de subbandas **se propone** para atenuar fluctuaciones rápidas de máscara en `mask_stft`, enfrentando el compromiso teórico opuesto de emborronar transitorios rápidos si $\lambda_t$ es alto *(sin proyecciones de mezcla ni garantía experimental previa)*. |
| **Predictores entrenados vs. heurísticas sin entrenamiento** | 2f-model (intrusivo) correlaciona mejor que SDR con juicios perceptuales (Torcoli et al., 2021); Manilow et al. (2017) y NISQA/SRMR operan en sus dominios entrenados de habla/pistas clásicas. | Las heurísticas sin entrenamiento basadas en el Mix ($e^{\text{sil}}, e^{\text{proj}}, e^{\text{quad}}, e^{\text{decay}}$) **se proponen** para evitar el sesgo específico de métricas de habla, asumiendo sus limitaciones teóricas en polifonía y baja energía *(pendientes de contraste experimental)*. |

### 7.2 Verificación de conformidad con el Plan Maestro

| Regla / Control del Plan Maestro | Cumplimiento documental en Investigación 3 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados del Mix Original (Regla 1) | Cumplido: $SDV = Mix - \widehat{S}_{inst}$ y $SDI = Mix - \widehat{S}_{voc}$ | Conforme |
| Consenso vocal e instrumental independientes (Regla 2) | Cumplido: ramas, rasgos, pesos y modos configurables por separado | Conforme |
| Sin complementariedad ni suma exacta forzada (Reglas 4–5) | Cumplido: sin acoplamiento $M_{inst}+M_{voc}=1$ ni $SDV+SDI=Mix$ | Conforme |
| Procesamiento estéreo independiente L/R (Regla 6) | Cumplido en `"independent_lr_gating"`; `"shared_read_only_regime"` delimitado explícitamente como variante experimental de decisión acoplada | Conforme |
| Protección de detalles minoritarios legítimos | Diseño documental conforme (se evita "confianza por acuerdo" y garantías absolutas; protección real sujeta a calibración y validación auditiva) | Conforme (conceptual) |
| Límites de Sección 10 (sin código, audio, ni ganador) | Cumplido: investigación estrictamente documental sin declarar ganador | Conforme |

---

## 8. Etapa 8 — Cierre documental, limitaciones y cuestiones abiertas

### 8.1 Estado administrativo y técnico actual

- **Estado documental:** **`aprobado documentalmente`** *(dictamen favorable de auditoría técnica independiente final: `READY_FOR_DOCUMENTARY_APPROVAL`; hallazgos **H3-07, H3-13, H3-15, H3-16 y H3-17** resueltos y verificados sobre el conjunto H3-01 a H3-19)*.
- **Alcance de la aprobación:** Este cierre documental **no implica validación auditiva ni experimental**, **no declara ningún método ganador** y **no autoriza la implementación ni modificación de motores**. Las limitaciones, incertidumbres y parámetros pendientes de calibración en laboratorio se conservan expresamente.
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

### 8.2 Dudas, limitaciones y aspectos no verificables en fase documental

1. **Ausencia de verificación auditiva real:** No es posible saber de antemano si el suavizado temporal $\lambda_t$ (causal o *offline* bidireccional) necesario para atenuar *musical/zipper noise* en Vía B introduce borrosidad perceptible en consonantes rápidas o ataques de percusión en SDV-SDI.
2. **Incertidumbre inherente de $a_{\text{voc}}$ y HPSS/flujo:** En mezclas densas con instrumentos solistas en rango vocal o reverberaciones largas, ni el detector vocal ni HPSS+flujo están libres de falsos positivos/negativos; tanto $e^{\text{sil}}$ como `min_silence_hold_sec`, $d_{\text{low},c}(t)$, $\kappa_c(t)$ y $e^{\text{decay}}$ requieren calibración empírica y evaluación auditiva para no mutilar respiraciones o colas vocales.
3. **Dependencia de perfiles declarados ($\Phi_k$):** Si las entradas carecen de metadatos de especialidad, $\Phi_k = 0$ y la adaptación queda gobernada únicamente por las heurísticas sin entrenamiento respecto al Mix ($e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}, e^{\text{decay}}$), cuya eficacia perceptual frente a Inv. 1 e Inv. 2 no está demostrada.
4. **Ambigüedad física de $e^{\text{proj}}$ y $e^{\text{quad}}$ en polifonía:** En bins donde voz e instrumento se solapan con cancelación parcial en la mezcla, una fuente real puede exhibir $M^{(proj)}>1$ o componente en cuadratura no nula ($e^{\text{quad}}>0$), y la sensibilidad del umbral $E_{\text{floor}}$ sobre pasajes suaves requiere ajuste en laboratorio.
5. **Impacto real de `"independent_lr_gating"` vs. `"shared_read_only_regime"`:** Falta verificar auditivamente si el modo acoplado reduce *stereo jitter* sin degradar asimetrías estéreo legítimas.
6. **Parámetros explícitamente pendientes de calibración experimental en laboratorio (C1–C3):** No deben fijarse valores empíricos definitivos sin pruebas reales para: los pisos y escalas de normalización ($E_{\text{floor}}, \tau_{\text{proj}}, \tau_{\text{sil\_ratio}}, \tau_{\text{decay}}, \tau_{\text{rel\_span}}, \tau_{\text{flux}}$), los pesos de afinidad y penalización ($\theta_{k,d}(b), \omega_m, \alpha_{\text{reg}}, \alpha_{\text{pen}}$), los parámetros del diagnóstico auxiliar NCC ($L_{\text{lag}}, E_{\text{align\_floor}}$), los parámetros de partición y adaptación ($B, \beta, \lambda_t, \gamma, \eta_{\text{flux}}, \Delta_{\text{comp}}, \lambda_{\text{switch}}, T_{\text{seg}}$), los tiempos y pendientes de la compuerta vocal ($\kappa_{\min}, \tau_{\text{sil\_voc}}, \nu, \tau_{\text{att\_voc}}, \tau_{\text{rel\_voc}}, T_{\text{min\_sil}}, \tau_{\text{ramp}}, \alpha_{\text{rev}}$) ni los umbrales de diagnóstico de divergencia respecto a Inv. 2 ($\tau_{\text{act}}, \delta_{\text{out}}, \delta_{\text{div}}, \delta_{\text{prox}}$).

---

## 9. Bibliografía y fuentes consultadas

1. **Bello, J. P., Daudet, L., Abdallah, S., Duxbury, C., Davies, M., & Sandler, M. B. (2005).** *A Tutorial on Onset Detection in Music Signals.* IEEE Transactions on Speech and Audio Processing, 13(5), 1035–1047.
2. **Britto Jr., A. S., Sabourin, R., & Oliveira, L. E. S. (2014).** *Dynamic selection of classifiers — A comprehensive review.* Pattern Recognition, 47(11), 3665–3680.
3. **Cappé, O. (1994).** *Elimination of the musical noise phenomenon with the Ephraim and Malah noise suppressor.* IEEE Transactions on Speech and Audio Processing, 2(2), 345–349.
4. **Driedger, J., Müller, M., & Disch, S. (2014).** *Extending Harmonic-Percussive Separation of Audio Signals.* Proceedings of the 15th International Society for Music Information Retrieval Conference (ISMIR), pp. 611–616.
5. **Ephraim, Y., & Malah, D. (1984).** *Speech enhancement using a minimum mean-square error short-time spectral amplitude estimator.* IEEE Transactions on Acoustics, Speech, and Signal Processing, 32(6), 1109–1121.
6. **Falk, T. H., Zheng, C., & Chan, W.-Y. (2010).** *A Non-Intrusive Quality and Intelligibility Measure of Reverberant and Dereverberated Speech.* IEEE Transactions on Audio, Speech, and Language Processing, 18(7), 1766–1774.
7. **FitzGerald, D. (2010).** *Harmonic/Percussive Separation using Median Filtering.* Proceedings of the 13th International Conference on Digital Audio Effects (DAFx-10).
8. **Grais, E. M., Roma, G., Simpson, A. J. R., & Plumbley, M. D. (2016).** *Combining Mask Estimates for Single Channel Audio Source Separation Using Deep Neural Networks.* Interspeech 2016 (https://doi.org/10.21437/Interspeech.2016-216).
9. **Jacobs, R. A., Jordan, M. I., Nowlan, S. J., & Hinton, G. E. (1991).** *Adaptive Mixtures of Local Experts.* Neural Computation, 3(1), 79–87.
10. **Jaureguiberry, X., Vincent, E., & Richard, G. (2016).** *Fusion Methods for Speech Enhancement and Audio Source Separation.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(7), 1266–1279 (https://doi.org/10.1109/TASLP.2016.2553441).
11. **Ko, A. H.-R., Sabourin, R., & Britto Jr., A. S. (2008).** *From dynamic classifier selection to dynamic ensemble selection.* Pattern Recognition, 41(5), 1718–1731.
12. **Lu, W.-T., Wang, J.-C., Won, M., Kong, Q., et al. (2023).** *Music Source Separation with Mel-Band RoFormer.* arXiv:2310.01809.
13. **Luo, Y., & Yu, J. (2023).** *Music Source Separation with Band-Split RNN.* IEEE/ACM Transactions on Audio, Speech, and Language Processing (arXiv:2209.15174).
14. **Manilow, E., Seetharaman, P., Pishdadian, F., & Pardo, B. (2017).** *Predicting Algorithm Efficacy for Adaptive Multi-Cue Source Separation.* IEEE Workshop on Applications of Signal Processing to Audio and Acoustics (WASPAA 2017).
15. **Mittag, G., Naderi, B., Chehadi, A., & Möller, S. (2021).** *NISQA: A Deep CNN-Self-Attention Model for Multidimensional Speech Quality Prediction with Crowdsourced Datasets.* Interspeech 2021.
16. **Schlüter, J., & Grill, T. (2015).** *Exploring Data Augmentation for Improved Singing Voice Detection with Neural Networks.* Proceedings of the 16th ISMIR Conference.
17. **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).** *Benchmarks and Leaderboards for Sound Demixing Tasks.* arXiv:2305.07489.
18. **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 29, 1530–1541.
19. **Wisdom, S., Hershey, J. R., Wilson, K., Thorpe, J., Chinen, M., Patton, B., & Saurous, R. A. (2019).** *Differentiable Consistency Constraints for Improved Deep Speech Enhancement.* IEEE ICASSP 2019.
20. **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR Workshop on Music Source Separation (arXiv:2112.03752).

---
*Cierre documental aprobado de Investigación 3 (`aprobado documentalmente`, dictamen `READY_FOR_DOCUMENTARY_APPROVAL`; no ejecutado, no evaluado auditivamente, no implementado) conforme a la Opción C.*

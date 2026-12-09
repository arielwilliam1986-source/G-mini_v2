# Investigación 3 — Consensos adaptativos y selección de estimaciones

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 3 — Consensos adaptativos y selección  
**Predecesoras cerradas:**  
- Investigación 1 — Promedios y ponderaciones (`aprobado documentalmente`)  
- Investigación 2 — Consensos robustos (`aprobado documentalmente`)  
**Estado:** **`en investigación`** — versión revisada tras primera auditoría técnica (correcciones **H3-01 a H3-12** aplicadas; **no aprobada documentalmente**; pendiente de segunda auditoría técnica independiente y revisión final del usuario; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)  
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
   - Esta investigación se registra explícitamente como **`en investigación`** y **no está aprobada documentalmente**; su validación documental queda sujeta a segunda auditoría técnica independiente y aprobación explícita del usuario.

---

## 1. Etapa 1 — Investigación documental y fundamentos científicos

### 1.1 Motivación estructural desde las Investigaciones 1 y 2

Las dos líneas predecesoras dejaron al descubierto una limitación dual que justifica investigar métodos adaptativos y selectivos:

1. **Rigidez de los pesos estáticos (Investigación 1):** Una media aritmética o ponderada fija por modelo o por banda ($w_k$ o $w_k(f)$) asume que la competencia relativa de cada modelo es estacionaria en el tiempo. Sin embargo, en música real, un modelo espectral puede ser superior en un pasaje vocal sostenido y denso, mientras un modelo en dominio temporal o híbrido preserva mejor un ataque de batería o una consonante oclusiva en el compás siguiente (Yu & Cheuk, 2021; Luo & Yu, 2023).
2. **La paradoja del detalle minoritario en consensos robustos (Investigación 2):** Los estimadores robustos basados en dispersión inter-modelo (mediana, recorte, Huber, Tukey) atenúan o descartan desacuerdos estadísticos. Como se demostró en Investigación 2, cuando **solo 1 de $K$ modelos** conserva una cola de reverberación vocal, un suspiro o una sibilancia delicada mientras $K-1$ modelos la suprimen, la estadística de consenso puro la trata como *outlier* y la destruye.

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
     - *Demostrado en la bibliografía:* En mejora de habla con redes neuronales entrenadas *end-to-end*, imponer proyecciones diferenciables de consistencia STFT (y consistencia de mezcla en su caso) redujo artefactos de conmutación espectral y mejoró SI-SDR frente a máscaras no proyectadas. *(En SDV-SDI **no** se adopta la restricción de suma exacta de fuentes al Mix ni entrenamiento neuronal conjunto; solo se retoma el principio físico de que variar máscaras abruptamente bin-a-bin introduce inconsistencia STFT).*

### 1.3 Clasificación de indicadores de confianza sin referencia limpia (H3-01)

Para diseñar un consenso adaptativo en **SDV-SDI_SGM**, es indispensable distinguir primero la **trampa de circularidad** y después clasificar con rigor los **tres tipos** de señales utilizables sin stems limpios en inferencia:

1. **Trampa de la "confianza por acuerdo" (recaída en Investigación 2):**
   Si se define la confianza local de un modelo $k$ como su cercanía al promedio o mediana de los $K$ modelos (p. ej. $C_k(t,f) = \exp(-\|y_k - \bar{y}\|^2 / \sigma^2)$), cualquier modelo minoritario que recupere una consonante, respiración o cola de reverberación recibirá confianza mínima. Ese criterio **no resuelve la paradoja del detalle minoritario**: simplemente reproduce la estadística de consenso de Investigación 2.
2. **Clasificación de enfoques de confianza y selección sin referencia limpia en inferencia:**
   Lejos de existir solo un tipo de señal, la bibliografía y el análisis DSP distinguen **tres categorías metodológicas claramente diferenciadas** (distinguiendo predictores entrenados de heurísticas sin entrenamiento):
   - **Categoría I — Predictores entrenados / supervisados sin referencia en inferencia:** Modelos paramétricos previamente entrenados sobre bases de datos con *ground truth* o etiquetas MOS para estimar calidad o eficacia a partir de $(X, \widehat{S}_k)$ o $\widehat{S}_k$ (p. ej. redes predictoras de SDR como Manilow et al., 2017; redes de pesos dinámicos como Jaureguiberry et al., 2016; o estimadores MOS de habla como NISQA). *Limitación estructural:* requieren entrenamiento supervisado previo, sufren desplazamiento de dominio ante arquitecturas o géneros musicales no vistos y optimizan métricas (SDR o MOS de habla) que no equivalen a calidad perceptual musical en SDV-SDI.
   - **Categoría II — Descriptores acústicos del Mix Original sin entrenamiento (*Mix-Driven DSP Cues*):** Rasgos calculados directamente sobre $X_c(t,f)$ sin redes entrenadas ni dependencia de los modelos (partición perceptual en subbandas, índice HPSS + flujo espectral, estimadores heurísticos de actividad vocal con histéresis). Permiten activar afinidades declaradas de los modelos según el régimen local (p. ej. priorizar un modelo temporal durante un ataque aunque $K-1$ modelos espectrales discrepen), aunque dependen de la precisión de dichos detectores y de que existan perfiles de modelo coherentes.
   - **Categoría III — Heurísticas intrínsecas de consistencia/riesgo respecto al Mix sin entrenamiento (*Zero-Training Mix-Consistency Heuristics*):** Indicadores físicos o energéticos locales que comparan cada estimación individual $\widehat{S}_{k,c}$ contra $X_c(t,f)$ sin entrenamiento previo y sin votar por mayoría:
     - *Desviación de proyección colineal ($e^{\text{proj}}$) y fracción en cuadratura ($e^{\text{quad}}$):* $e^{\text{proj}}$ cuantifica exclusivamente excursiones de la componente proyectada en fase/contrafase fuera de $[0,1]$ ($M^{\text{raw}}<0$ o $M^{\text{raw}}>1$), mientras que $e^{\text{quad}}$ mide la energía relativa en cuadratura ($\pm 90^\circ$) respecto a $X_c$. Ambos constituyen **indicadores de riesgo de desfase o sobre-estimación**, no pruebas absolutas de error (una fuente real puede tener $M^{\text{raw}}>1$ o cuadratura no nula cuando existe cancelación previa entre fuentes en la mezcla).
     - *Indicador heurístico de riesgo de fuga en baja probabilidad vocal ($e^{\text{sil}}$, para `branch_sdi`):* Cuantifica energía residual de $\widehat{S}_{voc,k,c}$ cuando un estimador de actividad vocal $a_{\text{voc},c}(t)$ asigna probabilidad baja de voz. Se trata explícitamente de un **indicador de riesgo de fuga**, **no** de confirmación de silencio vocal ni de prueba segura de bleed (pues $a_{\text{voc}}$ puede errar ante respiraciones o colas suaves).
     - *Indicador de caída abrupta de envolvente (para `branch_sdv`):* Comparación de pendiente de energía de $\widehat{SDV}_{k,c}$ frente a la envolvente del Mix durante decaimientos vocales para detectar posible truncamiento de reverberación.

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

- **Con $K = 2$ (mínimo viable si existe complementariedad real):** Si se dispone de 2 modelos claramente complementarios (p. ej., un modelo espectral de alta fidelidad vocal/reverb y un modelo temporal o de bajo bleed), el enrutamiento por régimen del Mix o por banda puede aprovechar lo mejor de ambos sin necesidad de un tercer voto mayoritario. *(Si ambos modelos tienen errores idénticos y ninguna complementariedad conocida, ningún selector puede mejorarlos).*
- **Con $K \ge 3$:** Permite combinar enrutamiento por régimen del Mix con **Selección Dinámica de Subconjunto (DES)**: seleccionar los $M < K$ modelos más competentes para el régimen local (p. ej. 2 de 4) y promediarlos suavemente, evitando contaminar la estimación con un modelo débil en esa banda o régimen sin perder la reducción de varianza del promedio.
- **Perfiles declarados vs. perfiles ciegos:** El enrutamiento por régimen (*Mix-Driven*) requiere metadatos descriptivos mínimos por modelo (p. ej., dominio de operación `waveform` / `stft`, alcance `full_vocal_with_reverb` vs. `instrumental_full`, o especialidad documentada en subbandas/transitorios). No requiere entrenar redes nuevas ni tener *ground truth*, pero tampoco adivina por arte de magia qué modelo es mejor en agudos si todas las entradas se etiquetan como "caja negra idéntica".

### 2.2 Compatibilidad entre dominios (Vía A vs. Vía B) y precondición de alineación temporal (H3-07)

La adaptación temporal/frecuencial impone la **alineación temporal y coherencia de polaridad respecto al Mix Original** como precondición explícita previa a cualquier combinación (dado que corregir desplazamientos o invertir polaridad automáticamente durante el procesado está prohibido por Sección 10):

1. **Vía B — Consenso adaptativo sobre máscaras proyectadas / de razón ($M_{k,c} \in [0,1]$ en STFT común):**
   - **Precondición temporal:** Un desfase temporal de pocas muestras entre $\widehat{S}_{k,c}$ y el Mix Original rota la fase relativa $e^{j\omega\Delta n}$ y degrada $M_{k,c}^{(proj)}$, invalidando tanto la comparación entre modelos como la lectura de $e^{\text{proj}}$ y $e^{\text{quad}}$. Por ello todas las entradas deben estar alineadas temporalmente y con polaridad coherente respecto al Mix.
   - **Ventaja operativa:** Estando alineadas las entradas, todas las máscaras modulan la **misma fase del Mix Original** $X_c(t,f)$, de modo que variar pesos $w_{k,c}(t,b)$ suavemente no provoca interferencia destructiva entre modelos.
   - **Límite físico:** Cambios bruscos de $M_c(t,f)$ entre bins o tramas adyacentes violan la consistencia STFT (Wisdom et al., 2019), generando *musical noise* o pre-ecos; además conserva las pérdidas propias de $M^{(proj)}/M^{(mag)}$ documentadas en Investigación 1.
2. **Vía A — Dominio temporal (`waveform`):**
   - **Precondición temporal y advertencia crítica:** Requiere alineación muestral exacta y polaridad coherente entre todas las entradas; cualquier latencia relativa o selección dura muestra-a-muestra produce clics audibles e interferencia inmediata.
   - Incluso con entradas globalmente alineadas, un *crossfade* lineal suave $w(t)\hat{s}_1(t) + (1-w(t))\hat{s}_2(t)$ sufre cancelación parcial si $\hat{s}_1$ y $\hat{s}_2$ presentan desfase local cercano a $180^\circ$. Por ello, en dominio temporal solo resulta viable la **conmutación por segmentos macro** con ventana de cruce amplia y verificación de correlación local de fase.
3. **Vía A — STFT complejo (`complex_stft`):**
   - Permite pesos suaves por tiempo y subbanda $w_{k,c}(t,b) \in [0,1]$ sobre coeficientes complejos $Z_{k,c}(t,f)$, conservando la información en cuadratura que descarta $M^{(proj)}$, **siempre que** las entradas compartan alineación temporal exacta y polaridad coherente respecto al Mix Original y los pesos varíen de forma suave en $(t,f)$ para no agravar desfases locales entre modelos.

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

Sobre el espectrograma de análisis del Mix Original $X_c(t,f)$ (y métricas auxiliares de las entradas individuales, sin mezclar audio L y R), se definen los siguientes descriptores acotados en $[0,1]$:

1. **Partición perceptual en subbandas $b \in \{1, \dots, B\}$:**
   Agrupación de los bins de frecuencia $f$ en bandas con significado acústico-musical (p. ej. Mel o bandas críticas: sub-graves, graves/cuerpo, zona fundamental/formantes vocales, presencia, sibilancias/aire, agudos extremos), evitando decisiones bin-a-bin aisladas.
2. **Índice combinado de transitoriedad / percusividad $p_{\text{perc}, c}(t,b) \in [0,1]$ (HPSS + flujo espectral, H3-04):**
   Se combinan explícitamente la descomposición armónico-percusiva por filtros de mediana ortogonales sobre $|X_c(t,f)|$ ($H_c, P_c$; FitzGerald, 2010; Driedger et al., 2014) y el flujo espectral rectificado normalizado por subbanda ($\text{SF}_c$; Bello et al., 2005):
   $$p_{\text{hpss}, c}(t,b) = \frac{\sum_{f \in b} P_c(t,f)^\gamma}{\sum_{f \in b} \big(H_c(t,f)^\gamma + P_c(t,f)^\gamma\big) + \varepsilon} \in [0,1]$$
   $$\text{SF}_c(t,b) = \frac{\sum_{f \in b} \max\big(0,\ |X_c(t,f)| - |X_c(t-1,f)|\big)}{\sum_{f \in b} |X_c(t,f)| + \varepsilon}, \qquad p_{\text{flux}, c}(t,b) = \frac{\text{SF}_c(t,b)}{\text{SF}_c(t,b) + \tau_{\text{flux}}} \in [0,1)$$
   $$p_{\text{perc}, c}(t,b) = (1 - \eta_{\text{flux}}) \, p_{\text{hpss}, c}(t,b) + \eta_{\text{flux}} \, p_{\text{flux}, c}(t,b) \in [0,1]$$
   con exponente $\gamma > 0$, escala de flujo $\tau_{\text{flux}} > 0$ y peso de mezcla $\eta_{\text{flux}} \in [0,1]$. Valores próximos a $1$ indican ataques percusivos o transitorios; valores próximos a $0$ indican contenido armónico sostenido o colas estacionarias.
3. **Estimador heurístico/probabilístico de actividad vocal $a_{\text{voc}, c}(t) \in [0,1]$ (sin garantías absolutas, H3-05):**
   Señal estimada de actividad vocal obtenida ya sea de una razón espectral heurística en banda vocal con histéresis temporal asimétrica (ataque rápido $\tau_{\text{att\_voc}}$, relajación lenta $\tau_{\text{rel\_voc}}$) o de un detector SVD externo opcional. Se establece explícitamente que $a_{\text{voc}, c}(t)$ es un **indicador incierto sujeto a falsos negativos** (susurros, respiraciones suaves, consonantes no sonoras o colas largas de reverberación vocal) **y falsos positivos** (instrumentos melódicos en rango vocal); por ello, ninguna regla basada en $a_{\text{voc},c}(t)$ garantiza por sí sola preservación absoluta y debe operar únicamente con compuertas suaves y piso mínimo $\kappa_{\min} > 0$.
4. **Indicadores intrínsecos de riesgo por modelo respecto al Mix (Cat. III, sin entrenamiento, H3-03 / H3-05):**
   - *Riesgo de contrafase o exceso en proyección colineal ($e^{\text{proj}}$):*
     $$e_{k,c}^{\text{proj}}(t,b) = \frac{1}{|b|} \sum_{f \in b} \Big( \max(0, -M_{k,c}^{\text{raw}}(t,f)) + \max(0, M_{k,c}^{\text{raw}}(t,f) - 1) \Big), \qquad M_{k,c}^{\text{raw}} = \frac{\operatorname{Re}(\widehat{S}_{k,c} X_c^*)}{|X_c|^2 + \varepsilon}$$
     Mide exclusivamente excursiones de la proyección colineal fuera de $[0,1]$ (componente antiparalela $<0$ o exceso $>1$ respecto a $|X_c|$); **no** mide energía en cuadratura.
   - *Fracción normalizada de energía en cuadratura ($e^{\text{quad}}$):*
     $$e_{k,c}^{\text{quad}}(t,b) = \frac{\sum_{f \in b} \big|\operatorname{Im}\big(\widehat{S}_{k,c}(t,f) X_c^*(t,f)\big)\big|}{\sum_{f \in b} \big|\widehat{S}_{k,c}(t,f)\big|\,\big|X_c(t,f)\big| + \varepsilon} \in [0,1]$$
     Cuantifica explícitamente la componente ortogonal ($\pm 90^\circ$) respecto a $X_c$ (equivale a $|\sin \Delta\phi|$ ponderado por energía; $0$ si está en fase/contrafase y $1$ en cuadratura pura). Tanto $e^{\text{proj}}$ como $e^{\text{quad}}$ son **señales heurísticas de riesgo**, no pruebas definitivas de error.
   - *Indicador heurístico de riesgo de fuga en baja probabilidad vocal ($e^{\text{sil}}$, para `branch_sdi`):*
     $$e_{k,c}^{\text{sil}}(t,b) = \big(1 - a_{\text{voc}, c}(t)\big) \cdot \frac{\sum_{f \in b} |\widehat{S}_{voc,k,c}(t,f)|^2}{\sum_{f \in b} |X_c(t,f)|^2 + \varepsilon}$$
     **No** representa confirmación determinista de silencio vocal ni prueba de bleed; señala únicamente regiones donde un modelo vocal extrae energía relevante pese a que $a_{\text{voc},c}(t)$ sugiere baja presencia vocal, requiriendo evaluación auditiva de posibles respiraciones o colas.
   - *Indicador de caída abrupta de envolvente en decaimientos ($e^{\text{decay}}$, para `branch_sdv`):* Sea $\Delta_t \log E_{\text{SDV},k,c}(t,b)$ la tasa de variación logarítmica de energía de $Mix_c - \widehat{S}_{inst,k,c}$ frente a la del Mix $\Delta_t \log E_{\text{Mix},c}(t,b)$ durante ventanas de relajación vocal:
     $$e_{k,c}^{\text{decay}}(t,b) = \big(1 - a_{\text{voc},c}(t)\big)\cdot a_{\text{voc\_rel},c}(t) \cdot \max\!\Big(0,\ \Delta_t \log E_{\text{Mix},c}(t,b) - \Delta_t \log E_{\text{SDV},k,c}(t,b)\Big)$$
     (donde $a_{\text{voc\_rel},c}(t) \in [0,1]$ señala transición reciente desde actividad vocal; acotado superiormente, heurística sujeta a contraste auditivo).

### 3.3 Formulación matemática de las variantes adaptativas y de selección

Sea $\pi_k(b) > 0$ ($\sum_{k=1}^K \pi_k(b) = 1$) el peso base por subbanda del modelo $k$ (heredado de Investigación 1 o uniforme $1/K$), y sea $\tilde{S}_{k,c}(t,b) \in \mathbb{R}$ el **puntaje adaptativo neto** (término dependiente de contexto y heurísticas de riesgo):

$$\tilde{S}_{k,c}(t,b) = \alpha_{\text{reg}} \, \Phi_k\big(\mathbf{r}_c(t,b)\big) - \alpha_{\text{pen}} \, \Psi_{k,c}(t,b)$$

donde $\Phi_k(\mathbf{r}_c(t,b))$ mide la afinidad declarada del modelo $k$ con el régimen local (p. ej. afinidad transitoria $\times p_{\text{perc},c}$ o afinidad armónica $\times (1 - p_{\text{perc},c})$) y $\Psi_{k,c}(t,b) \ge 0$ agrega de forma acotada las penalizaciones de riesgo aplicables ($e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}, e^{\text{decay}}$).

Para garantizar **consistencia matemática exacta** con $\pi_k(b)$ (H3-02), el puntaje logarítmico total con temperatura $\beta \ge 0$ se define como $L_{k,c}(t,b) = \log \pi_k(b) + \beta \, \tilde{S}_{k,c}(t,b)$, equivalente al *softmax* con *prior* multiplicativo. A partir de esta formulación se definen cuatro variantes comparables:

#### Variante 1 — Ponderación adaptativa suave (*Prior-Consistent Softmax Gating* + Suavizado 2D)
1. **Pesos instantáneos con temperatura $\beta \ge 0$ y recuperación exacta de $\pi_k(b)$:**
   $$\tilde{w}_{k,c}(t,b) = \frac{\pi_k(b) \cdot \exp\big(\beta \, \tilde{S}_{k,c}(t,b)\big)}{\sum_{j=1}^K \pi_j(b) \cdot \exp\big(\beta \, \tilde{S}_{j,c}(t,b)\big)}$$
   - Cuando $\beta \to 0$ (o cuando $\tilde{S}_{k,c}(t,b)$ es igual para todo $k$), $\tilde{w}_{k,c}(t,b) \to \pi_k(b)$ **exactamente** (recuperando la media ponderada base de Investigación 1, y la media aritmética $1/K$ únicamente cuando $\pi_k(b) = 1/K$).
   - Cuando $\beta$ es moderado, realiza mezcla adaptativa modulando los pesos base; cuando $\beta \to \infty$, tiende a selección dura hacia $\arg\max_{k:\pi_k>0} \tilde{S}_{k,c}(t,b)$.
2. **Suavizado espacio-temporal sobre pesos (antes de aplicar a máscaras o espectros):**
   $$\hat{w}_{k,c}(t,b) = \lambda_t \, w_{k,c}(t-1, b) + (1 - \lambda_t) \sum_{b' \in \mathcal{N}(b)} h_f(b, b') \, \tilde{w}_{k,c}(t, b')$$
   con $\lambda_t \in [0,1)$, núcleo normalizado $\sum_{b'} h_f(b,b') = 1$ y renormalización explícita $w_{k,c}(t,b) = \hat{w}_{k,c}(t,b) / \sum_j \hat{w}_{j,c}(t,b)$.
3. **Proyección a bins:** Se proyecta $w_{k,c}(t,b)$ a los bins $f$ mediante interpolación lineal suave entre centros de subbanda (manteniendo $\sum_k w_{k,c}(t,f) = 1$ por linealidad de la interpolación convexa) para obtener $w_{k,c}(t,f)$, y se combina en `mask_stft` ($M_c = \sum_k w_{k,c} M_{k,c}$) o `complex_stft` ($Z_c = \sum_k w_{k,c} Z_{k,c}$).

#### Variante 2 — Selección Dinámica de Subconjunto Competente (*DES / Top-$M$* adaptada heurísticamente)
Inspirada por analogía en Ko et al. (2008) y Britto et al. (2014) para reducir la contribución de modelos desfavorables sin depender de un único modelo (advirtiendo que en audio ciego no hay vecindarios etiquetados de validación):
1. Usando el puntaje unificado $S_{k,c}^{\text{tot}}(t,b) = \log \pi_k(b) + \beta_{\text{des}} \tilde{S}_{k,c}(t,b)$ (donde $\beta_{\text{des}} > 0$ escala la fuerza adaptativa), se define el margen de competencia $\Delta_{\text{comp}} \ge 0$ respecto a $S_{\max,c}(t,b) = \max_j S_{j,c}^{\text{tot}}(t,b)$ (o restricción a los $M_{\text{top}}$ mejores):
   $$\mathcal{C}_c(t,b) = \Big\{ k \in \{1..K\} : S_{k,c}^{\text{tot}}(t,b) \ge S_{\max,c}(t,b) - \Delta_{\text{comp}} \Big\}$$
2. Se evalúa el *softmax* únicamente sobre $k \in \mathcal{C}_c(t,b)$ (asignando $\tilde{w}_{k,c}=0$ fuera de $\mathcal{C}_c$), aplicando después el mismo suavizado espacio-temporal $\lambda_t$ y renormalización para suavizar entradas y salidas de modelos.

#### Variante 3 — Selección discreta regularizada por segmentos (*Viterbi / Histéresis*)
Orientada a evitar conmutación errática cuando se desea elegir un único modelo ganador por macro-segmento $m$ (de duración $T_{\text{seg}}$, p. ej. $0.5\text{–}2.0\text{ s}$):
1. **Programación dinámica (Viterbi) en tiempo:** Con $\bar{S}_{k,c}^{\text{tot}}(m,b) = \frac{1}{|m|}\sum_{t \in m} \big(\log\pi_k(b) + \beta_{\text{seg}} \tilde{S}_{k,c}(t,b)\big)$, se busca la secuencia $\mathbf{k}^* = (\hat{k}_1, \dots, \hat{k}_M)$ que minimiza el costo global con penalización de transición $\lambda_{\text{switch}} > 0$:
   $$\mathbf{k}^* = \arg\min_{\{k_m\}} \sum_{m=1}^M \Big[ -\bar{S}_{k_m, c}^{\text{tot}}(m,b) + \lambda_{\text{switch}} \cdot \mathbb{1}[k_m \neq k_{m-1}] \Big]$$
2. **Variante causal con histéresis:** Solo cambia del modelo activo $k_{\text{curr}}$ a un candidato $k_{\text{cand}}$ si $\bar{S}_{k_{\text{cand}}}^{\text{tot}} > \bar{S}_{k_{\text{curr}}}^{\text{tot}} + \Delta_{\text{hyst}}$ durante al menos $N_{\text{hold}}$ bloques consecutivos.
3. **Transición sin cortes:** En todo cambio $\hat{k}_{m-1} \neq \hat{k}_m$, se aplica un *crossfade* coseno alzado sobre los pesos (en `mask_stft` o `complex_stft`) o sobre las señales de onda alineadas en una ventana $T_{\text{xfade}}$ (en `waveform`, sujeto a verificación de correlación de fase local).

#### Variante 4 — Compuerta asimétrica guiada por actividad vocal (*Vocal-Presence Adaptive Gate*, H3-10)
Formulación específica independiente para `branch_sdi` y `branch_sdv` (usable de forma autónoma sobre pesos base o combinada con Variantes 1–2):
- **Envolvente suavizada de actividad vocal:** A partir de $a_{\text{voc},c}(t) \in [0,1]$, se calcula una envolvente asimétrica $a_{\text{voc},c}^{\text{env}}(t)$ con ataque rápido ($\tau_{\text{att\_voc}}$, p. ej. ms) y relajación lenta ($\tau_{\text{rel\_voc}}$) para cubrir colas vocales sin asegurar infalibilidad, y se registra si $a_{\text{voc},c}^{\text{env}}(t) < \tau_{\text{sil\_voc}}$ durante al menos $T_{\text{min\_sil}}$ segundos (indicador suave de baja actividad vocal sostenida $d_{\text{low},c}(t) \in [0,1]$).
- **Acción en `branch_sdi` (atenuación de riesgo de fuga vocal en baja probabilidad vocal):**
  1. Se incorpora el riesgo $e_{k,c}^{\text{sil}}(t,b)$ en $\Psi_{k,c}$ para desplazar suavemente el peso de consenso hacia modelos vocales con menor energía espuria en segmentos de baja probabilidad vocal.
  2. Opcionalmente (si se habilita atenuación suave de resta vocal), se aplica un factor escalar suave $\kappa_c(t) \in [\kappa_{\min}, 1]$ con piso estricto $\kappa_{\min} \in (0, 1]$ y pendiente `gate_slope` $\nu > 0$:
     $$\kappa_c(t) = \kappa_{\min} + (1 - \kappa_{\min}) \cdot \sigma\!\Big(\nu \big(a_{\text{voc},c}^{\text{env}}(t) - \tau_{\text{sil\_voc}}\big)\Big), \qquad \widehat{S}_{voc,c}^{\text{gated}} = \kappa_c(t) \cdot \widehat{S}_{voc,c}$$
     *(Advertencia explícita: cuando $\kappa_c(t) < 1$, se altera intencionadamente la ganancia de la estimación vocal antes de restarla del Mix; este parámetro debe permanecer $\kappa_{\min} = 1$ en comparaciones estrictas de consenso puro y auditarse por separado para verificar que no deje escapar bleed vocal en SDI).*
- **Acción en `branch_sdv` (protección heurística de reverberación vocal en colas):**
  Durante ventanas de decaimiento posterior a voz ($a_{\text{voc\_rel},c}(t) > 0$), se activa el término de penalización ponderado por `reverb_decay_weight` ($\alpha_{\text{rev}} \ge 0$) sobre $e_{k,c}^{\text{decay}}(t,b)$ dentro de $\Psi_{k,c}$, desplazando peso hacia modelos instrumentales que no recorten bruscamente la envolvente respecto al Mix (sujeto a verificación auditiva, pues un instrumento apagándose rápido también puede exhibir caída abrupta).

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
   - *Mitigación documental:* Prohibición de `argmax` bin-a-bin sin suavizado; interpolación suave entre subbandas; suavizado temporal causal/simétrico $\lambda_t$ o penalización Viterbi $\lambda_{\text{switch}}$; preferencia por Vía B (`mask_stft`) o `complex_stft` alineado para adaptación fina en $(t,b)$, restringiendo `waveform` a conmutación macro de segmentos con verificación de correlación de fase local.

2. **Riesgo de error de clasificación de régimen (Falsos negativos y falsos positivos):**
   - *Falso negativo de actividad vocal en SDI:* Si $a_{\text{voc},c}(t)$ clasifica erróneamente un susurro, respiración o cola suave de reverberación como "silencio vocal", dejaría pasar *bleed* vocal hacia **SDI** o impediría limpiar los últimos ecos de la voz.
   - *Falso positivo percusivo/armónico en HPSS:* Un vibrato rápido o sibilancia intensa ("s", "t") puede elevar $p_{\text{perc}}$, desviando peso hacia un modelo diseñado para batería en lugar de voz.
   - *Mitigación:* Utilizar compuertas **suaves** (no cortes binarios a cero), histéresis asimétrica (ataque instantáneo ante entrada de voz, relajación lenta en decaimientos para cubrir reverberación) y pruebas de ablación específicas sobre sibilancias y colas.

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
- **Tasa de divergencia minoritaria respecto a Investigación 2 (diagnóstico de localización auditiva, H3-09):**
  - Porcentaje de regiones de ataque transitorio y colas de reverberación donde un modelo que recibió atenuación o descarte en Investigación 2 (mediana/Huber) recibe peso significativo en Investigación 3 (p. ej., $w_{k,c}^{\text{Inv3}} > \max(1/K,\ w_{k,c}^{\text{Inv2}} + \Delta_w)$). **Advertencia metodológica:** esta métrica mide exclusivamente *divergencia estadística respecto a Inv. 2*; **no demuestra por sí sola preservación de detalle musical legítimo** (también podría reflejar rescate de un artefacto o fuga) y sirve únicamente para señalar los pasajes que requieren inspección auditiva obligatoria.
- **Coherencia intercanal estéreo ($\Delta \text{ILD}$ y correlación L/R):** Comparación de la variación de diferencia de nivel interaural respecto al Mix Original y a las líneas base Inv. 1/Inv. 2.
- **Comparación con cota oráculo (únicamente en datasets sintéticos con referencia conocida):** Medición de qué fracción de la brecha entre la mejor línea base estática/robusta (Inv. 1/2) y el selector *Oráculo* ideal logra recuperar el selector ciego adaptativo.

### 5.2 Criterios de evaluación auditiva (prioritarios y eliminatorios)

1. **Ausencia de artefactos de transición (criterio eliminatorio):** En pasajes con entradas/salidas rápidas de voz y cambios de densidad instrumental, comprobar que no hay clics, bombeo (*pumping*), saltos bruscos de timbre ni burbujeo metálico (*musical/zipper noise*).
2. **Preservación de detalles minoritarios donde Inv. 2 fallaba:** Comprobar en escucha A/B contra Inv. 1 e Inv. 2 que el sistema adaptativo conserva mejor colas de reverberación vocal en **SDV**, consonantes/sibilancias finas y transitorios de batería/cuerda en **SDI**.
3. **Limpieza vocal en pasajes instrumentales de SDI:** Verificar que la compuerta adaptativa por actividad vocal reduce el *hollowing* / perforación de instrumentos en pasajes sin voz sin recortar inicios de frases ni respiraciones cuando entra la voz.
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

### 6.1 Contrato de entradas y precondición explícita de alineación temporal (H3-07)

Hereda las 5 validaciones previas sin alterar audio definidas en Investigación 1 (`sample_rate` idéntico al Mix, estéreo 2 canales L/R exactos, longitud exacta $N$ muestras, finitud sin `NaN`/`Inf`, hashes SHA-256) más las etiquetas de alcance `target_scope` definidas en Investigación 2. Admite $K \ge 2$ entradas por rama (`branch_sdv`, `branch_sdi`).
- **Precondición explícita de alineación temporal y polaridad:** Todas las estimaciones de entrada $\widehat{S}_{k,c}$ deben compartir exactamente el mismo origen temporal y polaridad coherente respecto al Mix Original (sin retardos ni desfases de latencia entre modelos). Si se detecta desfase temporal sistemático respecto al Mix, la entrada debe rechazarse o marcarse como incompatible antes de calcular $M_{k,c}^{(proj)}$, `complex_stft` o conmutaciones en `waveform` (quedando prohibido aplicar desplazamientos temporales automáticos o inversiones de polaridad, Sección 10).

### 6.2 Parámetros específicos configurables (independientes por rama)

- `fusion_domain`: `"mask_stft"` (Vía B) | `"complex_stft"` (Vía A espectral complejo) | `"waveform"` (Vía A temporal, restringida a Variante 3 por bloques con *crossfade* y verificación de correlación de fase).
- `mask_extraction_mode` (si `"mask_stft"`): `"projected_real"` ($M^{(proj)} \in [0,1]$) | `"magnitude_ratio"` ($M^{(mag)} \in [0,1]$).
- `adaptive_mode`: `"subband_soft_gating"` | `"dynamic_ensemble_selection"` | `"viterbi_segment_selection"` | `"hysteresis_segment_selection"` | `"vocal_presence_adaptive_gate"` (y flag opcional `enable_vocal_gate: bool` para componer Variante 4 con Variantes 1–2).
- `band_scheme`: `"mel_bands"` | `"critical_bark"` | `"custom_hz_edges"` (número de subbandas $B$, p. ej. `8`–`24`), con `band_interp`: `"linear_center"` para transición suave entre bandas.
- `regime_cues`: lista opcional habilitada de `["hpss_percussiveness", "spectral_flux_onset", "vocal_activity_heuristic", "projection_excess_risk", "quadrature_fraction_risk", "silent_vocal_bleed_risk", "reverb_decay_risk"]`.
- `transient_params` (si HPSS/flujo habilitados): `hpss_time_kernel` ($L_t$), `hpss_freq_kernel` ($L_f$), `hpss_gamma` ($\gamma > 0$), `flux_scale` ($\tau_{\text{flux}} > 0$), `flux_mix_weight` ($\eta_{\text{flux}} \in [0,1]$).
- `model_profiles` (opcional): diccionario de afinidades declaradas por entrada $\Phi_k$ (si se omite, $\Phi_k = 0$); `prior_weights` $\pi_k(b) > 0$ con $\sum_{k=1}^K \pi_k(b) = 1$ (uniforme $1/K$ por defecto).
- `gating_params`:
  - `softmax_temperature` ($\beta \ge 0$); `alpha_reg` ($\alpha_{\text{reg}} \ge 0$), `alpha_pen` ($\alpha_{\text{pen}} \ge 0$);
  - `des_margin` ($\Delta_{\text{comp}} \ge 0$) o `des_top_m` ($1 \le M_{\text{top}} \le K$), `des_scale` ($\beta_{\text{des}} > 0$);
  - `temporal_ema` ($\lambda_t \in [0,1)$), `band_smooth_radius` (entero $\ge 0$);
  - `viterbi_switch_penalty` ($\lambda_{\text{switch}} > 0$), `segment_duration_sec` ($T_{\text{seg}} > 0$), `xfade_duration_sec` ($T_{\text{xfade}} \ge 0$);
  - `hysteresis_margin` ($\Delta_{\text{hyst}} \ge 0$), `hysteresis_hold_blocks` ($N_{\text{hold}} \ge 1$).
- `vocal_gate_params` (Variante 4, H3-10):
  - `kappa_min` ($\kappa_{\min} \in (0, 1]$, por defecto `1.0` cuando se evalúa consenso puro sin atenuación de resta);
  - `tau_sil_voc` ($\tau_{\text{sil\_voc}} \in (0,1)$), `gate_slope` ($\nu > 0$);
  - `vad_attack_ms` ($\tau_{\text{att\_voc}} > 0$), `vad_release_ms` ($\tau_{\text{rel\_voc}} \ge \tau_{\text{att\_voc}}$), `min_silence_hold_sec` ($T_{\text{min\_sil}} \ge 0$);
  - `reverb_decay_weight` ($\alpha_{\text{rev}} \ge 0$, aplicable en `branch_sdv`).
- `stereo_gating_mode`: `"independent_lr_gating"` *(modo conforme a independencia L/R)* | `"shared_read_only_regime"` *(variante experimental de decisión estéreo acoplada con `silent_channel_ratio` $\tau_{\text{sil}} \in (0,1)$)*.
- `safety_fallback`: piso `den_eps` (p. ej. `1e-12`) y tolerancia numérica `sum_tol` (p. ej. `1e-6`).

### 6.3 Secuencia operativa y reglas deterministas de seguridad

1. **Verificación de alineación y análisis de solo lectura del Mix Original:** Confirmar precondiciones de entrada incluida alineación temporal coherente respecto al Mix; calcular $X_c(t,f)$ (STFT bajo condiciones COLA/NOLA de Inv. 1) y extraer los descriptores $\mathbf{r}_c(t,b)$ habilitados sin modificar $X_c(t,f)$ ni mezclar audio L y R.
2. **Cálculo de puntajes $\tilde{S}_{k,c}(t,b)$ y sanitización numérica:** Si cualquier rasgo, puntaje o exponencial produce `NaN`/`Inf` o el denominador del *softmax* o normalización es inválido ($\le \text{den\_eps}$), aplicar **fallback determinista inmediato** a los pesos base $\pi_k(b)$ (equivalente a promedio ponderado estático de Investigación 1) incrementando el contador `adaptive_fallback_to_prior`.
3. **Normalización convexa y alcance real de la validación de pesos (H3-08):** Tras aplicar *DES*, *softmax* con prior $\pi_k(b)$, Viterbi o histéresis, el suavizado espacio-temporal y la interpolación a bins, renormalizar y verificar $w_{k,c}(t,f) \in [0,1]$ y $|\sum_{k=1}^K w_{k,c}(t,f) - 1| \le \text{sum\_tol}$ en todo $(t,f)$. *Alcance estricto:* esta propiedad garantiza únicamente que la estimación combinada permanezca dentro de la **envolvente convexa** de las $K$ entradas (evitando extrapolaciones fuera de $[0,1]$ en `mask_stft`), **sin garantizar por sí sola invariancia de nivel ni ausencia de coloración espectral** (en `complex_stft` o `waveform` puede existir atenuación por diferencias de fase entre modelos, y en Variante 4 con $\kappa_{\min} < 1$ el factor $\kappa_c(t)$ atenúa deliberadamente la resta vocal).
4. **Cierre de segmento en `waveform` (si aplica):** Si `fusion_domain == "waveform"` con Variante 3 y $\hat{k}_m \neq \hat{k}_{m-1}$, calcular la correlación de fase local en la ventana de cruce $T_{\text{xfade}}$; si la correlación cruzada normalizada cae por debajo de un umbral de seguridad (riesgo de cancelación en contrafase), registrar `xfade_phase_warning` y evitar la conmutación o degradar a peso base en esa frontera según configuración.
5. **Derivación final desde el Mix Original:** Calcular $\widehat{S}_{inst,c}$ / $M_{inst,c}$ y $\widehat{S}_{voc,c}$ / $M_{voc,c}$ de forma independiente y obtener $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ manteniendo L y R separados en iSTFT y exportación PCM sin postprocesado prohibido.

### 6.4 Salidas y trazabilidad adicional (`report.json`)

Además de `SDV.wav`, `SDI.wav` y los campos estándar:
- Registrar métricas resumidas de comportamiento adaptativo por rama (`branch_sdv`, `branch_sdi`): entropía promedio de pesos $H_w$, tasa de conmutación (*switch rate*), variación temporal media $\text{TV}_t(w)$, tasa de divergencia minoritaria respecto a Inv. 2 (para localizar pasajes de inspección auditiva), uso relativo promedio $\bar{w}_k$ por modelo y banda, porcentaje de frames con compuerta vocal activa y valor promedio de $\kappa_c(t)$, contadores `adaptive_fallback_to_prior` y `xfade_phase_warning`, y distribución diagnóstica del residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Demostrado en la bibliografía vs. Hipótesis para SDV-SDI_SGM

| Aspecto técnico | Demostrado en la bibliografía externa | Hipótesis propuesta para SDV-SDI_SGM (no probada aún) |
| :--- | :--- | :--- |
| **Fusión dinámica vs. selección de 1 modelo** | Pesos dinámicos (DNN supervisada) superaron a selección única en SDR en mejora de habla y extracción vocal en sus condiciones experimentales (Jaureguiberry et al., 2016). | El enrutamiento suave por subbandas y régimen del Mix puede aproximar parte de esa ganancia **sin requerir entrenamiento supervisado ni referencia limpia**. |
| **Especialización por stem y por bandas** | En MDX23/MVSEP, HT Demucs y MDX-Net destacan en stems distintos (Solovyev et al., 2023), y arquitecturas por subbandas mejoran separación multi-*stem* (Luo & Yu, 2023; Lu et al., 2023). | Enrutar por subbandas + índice combinado HPSS/flujo protegerá ataques instrumentales y sibilancias minoritarias mejor que Inv. 1 e Inv. 2. |
| **DES (subconjunto competente)** | Seleccionar un subconjunto local competente mejora frente a un clasificador único en clasificación supervisada con validación etiquetada (Ko et al., 2008; Britto et al., 2014). | Adaptar DES suavizado en $(t,b)$ sin etiquetas locales ayudará a filtrar modelos desfavorables sin perder reducción de varianza cuando varios son competentes. |
| **Suavizado anti-*musical noise*** | Las variaciones rápidas de ganancia en STFT generan *musical noise* en reducción de ruido; suavizar ganancia o proyectar consistencia STFT atenúa artefactos (Ephraim & Malah, 1984; Cappé, 1994; Wisdom et al., 2019). | El suavizado $\lambda_t$ + interpolación de subbandas evitará burbujeo y saltos de fase en `mask_stft` sin borrar transitorios rápidos. |
| **Predictores entrenados vs. heurísticas sin entrenamiento** | 2f-model (intrusivo) correlaciona mejor que SDR con juicios perceptuales (Torcoli et al., 2021); Manilow et al. (2017) y NISQA/SRMR operan en sus dominios entrenados de habla/pistas clásicas. | Las heurísticas sin entrenamiento basadas en el Mix ($e^{\text{sil}}, e^{\text{proj}}, e^{\text{quad}}, e^{\text{decay}}$) evitan desajuste de dominio frente a métricas de habla (NISQA/SRMR) que penalizarían reverberación musical. |

### 7.2 Verificación de conformidad con el Plan Maestro

| Regla / Control del Plan Maestro | Cumplimiento en Investigación 3 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados del Mix Original (Regla 1) | Cumplido: $SDV = Mix - \widehat{S}_{inst}$ y $SDI = Mix - \widehat{S}_{voc}$ | Conforme |
| Consenso vocal e instrumental independientes (Regla 2) | Cumplido: ramas, rasgos, pesos y modos configurables por separado | Conforme |
| Sin complementariedad ni suma exacta forzada (Reglas 4–5) | Cumplido: sin acoplamiento $M_{inst}+M_{voc}=1$ ni $SDV+SDI=Mix$ | Conforme |
| Procesamiento estéreo independiente L/R (Regla 6) | Cumplido en `"independent_lr_gating"`; `"shared_read_only_regime"` delimitado explícitamente como variante experimental de decisión acoplada | Conforme |
| Protección de detalles minoritarios legítimos | Cumplido: se evita "confianza por acuerdo", sin garantías absolutas de VAD ni confundir divergencia con preservación comprobada | Conforme |
| Límites de Sección 10 (sin código, audio, ni ganador) | Cumplido: investigación estrictamente documental sin declarar ganador | Conforme |

---

## 8. Etapa 8 — Estado preliminar, limitaciones y cuestiones abiertas (No aprobada)

### 8.1 Estado administrativo y técnico actual

- **Estado documental:** **`en investigación`** (**NO aprobada documentalmente**; versión revisada tras hallazgos H3-01 a H3-12, pendiente de segunda auditoría técnica independiente de ChatGPT y revisión final del usuario).
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

### 8.2 Dudas, limitaciones y aspectos no verificables en fase documental

1. **Ausencia de verificación auditiva real:** No es posible saber de antemano si el suavizado temporal $\lambda_t$ necesario para suprimir *musical/zipper noise* en Vía B introduce borrosidad perceptible en consonantes rápidas o ataques de percusión en SDV-SDI.
2. **Incertidumbre inherente de $a_{\text{voc}}$ y HPSS/flujo:** En mezclas densas con instrumentos solistas en rango vocal o reverberaciones largas, ni el detector vocal ni HPSS+flujo están libres de falsos positivos/negativos; tanto $e^{\text{sil}}$ como $\kappa_c(t)$ y $e^{\text{decay}}$ requieren calibración empírica y evaluación auditiva para no mutilar respiraciones o colas vocales.
3. **Dependencia de perfiles declarados ($\Phi_k$):** Si las entradas carecen de metadatos de especialidad, $\Phi_k = 0$ y la adaptación queda gobernada únicamente por las heurísticas sin entrenamiento respecto al Mix ($e^{\text{proj}}, e^{\text{quad}}, e^{\text{sil}}, e^{\text{decay}}$), cuya eficacia perceptual frente a Inv. 1 e Inv. 2 no está demostrada.
4. **Ambigüedad física de $e^{\text{proj}}$ y $e^{\text{quad}}$ en polifonía:** En bins donde voz e instrumento se solapan con cancelación parcial en la mezcla, una fuente real puede exhibir $M^{(proj)}>1$ o componente en cuadratura no nula ($e^{\text{quad}}>0$); penalizarlos en exceso podría castigar estimaciones válidas.
5. **Impacto real de `"independent_lr_gating"` vs. `"shared_read_only_regime"`:** Falta verificar auditivamente si el modo acoplado reduce *stereo jitter* sin degradar asimetrías estéreo legítimas.
6. **Brecha frente al selector oráculo y calibración empírica pendiente:** Los valores óptimos de $B, \beta, \lambda_t, \gamma, \tau_{\text{flux}}, \eta_{\text{flux}}, \kappa_{\min}, \tau_{\text{sil\_voc}}, \Delta_{\text{comp}}, \lambda_{\text{switch}}$ y el comportamiento real en audio requieren experimentos controlados futuros (C1–C3).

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
*Versión revisada de Investigación 3 (hallazgos H3-01 a H3-12 resueltos a nivel documental). No aprobada documentalmente; pendiente de segunda auditoría técnica independiente y revisión final del usuario conforme a la Opción C.*

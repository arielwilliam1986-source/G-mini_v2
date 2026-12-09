# Investigación 3 — Consensos adaptativos y selección de estimaciones

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 3 — Consensos adaptativos y selección  
**Predecesoras cerradas:**  
- Investigación 1 — Promedios y ponderaciones (`aprobado documentalmente`)  
- Investigación 2 — Consensos robustos (`aprobado documentalmente`)  
**Estado:** **`en investigación`** — documento técnico inicial (**no aprobada documentalmente**; pendiente de auditoría técnica independiente y revisión final del usuario; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, principios invariables y límites de esta etapa

De acuerdo con la **Estrategia Opción C** (Sección 3), las **Reglas invariables** (Sección 2) y los **Límites y controles** (Sección 10) del Plan maestro:

1. **Principios acústicos invariables del proyecto:**
   - **SDV** y **SDI** se derivan siempre de forma independiente desde el **Mix Original**:
     $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
   - **No** se impone complementariedad perfecta ($M_{inst} + M_{voc} = 1$) ni reconstrucción exacta ($SDV + SDI = Mix$).
   - Se preserva el **tratamiento estéreo independiente L/R**; cualquier extracción de rasgos sobre L y R como selector es estrictamente de *solo lectura* y nunca mezcla ni promedia audio entre canales.
   - Se priorizan la **naturalidad**, la **espacialidad**, la **reverberación** y la **preservación de detalles musicales legítimos** por encima de métricas estadísticas agregadas.
   - **Una estimación minoritaria puede contener detalles musicales válidos** (consonantes, respiraciones, transitorios, colas de reverberación o detalles instrumentales finos) que las demás estimaciones perdieron.
2. **Límites estrictos respetados:**
   - Esta entrega corresponde **exclusivamente a investigación documental**.
   - **No** se implementan motores, **no** se modifican motores existentes o archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2), **no** se ejecutan separaciones ni pruebas sobre audio real, **no** se alteran archivos de audio y **no** se declara ningún método ganador ni se recomienda su adopción definitiva sin evidencia experimental.
3. **Estatus administrativo:**
   - Esta investigación se registra explícitamente como **`en investigación`** y **no está aprobada documentalmente**; su validación documental queda sujeta a auditoría técnica independiente y aprobación explícita del usuario.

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
     - *Demostrado en la bibliografía:* Demuestra que es posible predecir sin referencia limpia (*blind/non-intrusive*) el SDR esperado de algoritmos basados en distintas pistas acústicas (repetición, espacialización, armonicidad) usando únicamente el Mix y la salida separada, para conmutar dinámicamente entre algoritmos cuando la pista dominante de la mezcla cambia.
     - *Limitaciones para SDV-SDI:* El selector aprendió a predecir SDR sobre un conjunto cerrado de algoritmos clásicos de pistas únicas y mezclas específicas; el SDR predicho no mide naturalidad perceptual de colas de reverberación ni garantiza generalización ante arquitecturas modernas no vistas (*RoFormer*, *SCNet*, *HTDemucs*).

2. **Especialización por dominio y por subbanda espectral:**
   - **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR Workshop on Music Source Separation (arXiv:2112.03752).
     - *Demostrado en la bibliografía:* Documenta complementariedad estructural entre arquitecturas espectrogramáticas (X-UMX, U-Net con atención) y temporales (*Demucs*), destacando fortalezas distintas entre componentes armónicos y transitorios.
   - **Luo, Y., & Yu, J. (2023).** *Music Source Separation with Band-Split RNN.* IEEE/ACM TASLP (arXiv:2209.15174) y **Lu, W.-T., Wang, J.-C., Won, M., Kong, Q., et al. (2023).** *Music Source Separation with Mel-Band RoFormer* (arXiv:2310.01809).
     - *Demostrado en la bibliografía:* Descomponer el espectro en subbandas musicales/perceptuales (escala Mel o bandas diseñadas por instrumento) mejora sustancialmente el modelado específico por rango de frecuencias frente a tratar el espectrograma completo de manera uniforme.
     - *Relevancia para SDV-SDI:* Fundamenta el enrutamiento y ponderación diferenciada por subbandas (p. ej. graves instrumentales, formantes vocales medios, zona de sibilancias/aire y platillos agudos), permitiendo incluso que la ponderación por banda se adapte al régimen local del Mix.
   - **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).** *Benchmarks and Leaderboards for Sound Demixing Tasks* (arXiv:2305.07489).
     - *Demostrado en la bibliografía:* Muestra que distintos modelos líderes (BS-RoFormer, Mel-Band RoFormer, SCNet, HTDemucs) alcanzan su mejor desempeño en subconjuntos y rangos espectrales distintos según el tipo de mezcla.

3. **Mezcla de expertos y Selección Dinámica de Conjuntos (DES):**
   - **Jacobs, R. A., Jordan, M. I., Nowlan, S. J., & Hinton, G. E. (1991).** *Adaptive Mixtures of Local Experts.* Neural Computation, 3(1), 79–87.
     - *Demostrado en la bibliografía:* Formaliza el paradigma *Mixture of Experts* (MoE), donde una función compuerta (*gating network*) particiona el espacio de entrada asignando peso local a expertos especializados según la región del problema.
   - **Ko, A. H.-R., Sabourin, R., & Britto Jr., A. S. (2008).** *From dynamic classifier selection to dynamic ensemble selection.* Pattern Recognition, 41(5), 1718–1731; y **Britto Jr., A. S., Sabourin, R., & Oliveira, L. E. S. (2014).** *Dynamic selection of classifiers — A comprehensive review.* Pattern Recognition, 47(11), 3665–3680.
     - *Demostrado en la bibliografía:* Muestra que seleccionar dinámicamente un **subconjunto competente** (*Dynamic Ensemble Selection*, DES) para cada región local suele ofrecer mejor equilibrio entre precisión y estabilidad que elegir un único ganador (*Winner-Take-All*) o combinar ciegamente todos los modelos incluso donde varios fallan.
     - *Limitación crítica para audio:* En clasificación discreta no existen restricciones de continuidad de fase ni consistencia STFT entre muestras vecinas; en audio musical, cambiar el subconjunto activo de forma brusca introduce discontinuidades audibles si no se regulariza en tiempo y frecuencia.

4. **Rasgos acústicos del Mix para enrutamiento por régimen (*Mix-Driven Cues*):**
   - **FitzGerald, D. (2010).** *Harmonic/Percussive Separation Using Median Filtering.* DAFx 2010; y **Driedger, J., Müller, M., & Disch, S. (2014).** *Extending Harmonic-Percussive Separation of Audio Signals.* ISMIR 2014.
     - *Demostrado en la bibliografía:* La descomposición armónico-percusiva (HPSS) basada en filtros de mediana ortogonales (y factores de margen) separa de forma rápida y no supervisada estructuras armónicas continuas en el tiempo de eventos percusivos/transitorios verticales en frecuencia.
     - *Aplicación hipotética a SDV-SDI:* Utilizar los índices de armonicidad/percusividad de HPSS **únicamente como mapa de análisis de solo lectura sobre $X_c(t,f)$** (nunca para alterar el audio) para dirigir el peso hacia modelos fieles a transitorios durante ataques percusivos o hacia modelos armónicos durante notas sostenidas.
   - **Bello, J. P., Daudet, L., Abdallah, S., Duxbury, C., Davies, M., & Sandler, M. B. (2005).** *A Tutorial on Onset Detection in Music Signals.* IEEE TSAP, 13(5), 1035–1047.
     - *Demostrado en la bibliografía:* Sistematiza detectores de *onset*/transitorios mediante flujo espectral rectificado, dispersión de fase y envolventes de energía de alta frecuencia.
   - **Schlüter, J., & Grill, T. (2015).** *Exploring Data Augmentation for Improved Singing Voice Detection with Neural Networks.* ISMIR 2015.
     - *Demostrado en la bibliografía:* La detección de actividad vocal cantada (SVD/VAD musical) permite localizar segmentos con voz activa frente a pasajes puramente instrumentales, aunque depende de la calibración frente a instrumentos solistas similares a la voz (saxofón, violín, guitarra con *wah*), respiraciones suaves y colas largas de reverberación.

5. **Evaluación perceptual no intrusiva, ruido musical y consistencia STFT:**
   - **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM TASLP, 29, 1530–1541.
     - *Demostrado en la bibliografía:* Demuestra que las métricas objetivas dependen fuertemente del dominio (codificación vs. separación de fuentes) y que métricas como SDR tienen correlación limitada con la evaluación perceptual humana frente a modelos auditivos como el *2f-model*.
   - **Mittag, G., Naderi, B., Chehadi, A., & Möller, S. (2021).** *NISQA: A Deep CNN-Self-Attention Model for Multidimensional Speech Quality Prediction with Crowdsourced Datasets.* Interspeech 2021; y **Falk, T. H., Zheng, C., & Chan, W.-Y. (2010).** *A Non-Intrusive Quality and Intelligibility Measure of Reverberant and Dereverberated Speech.* IEEE TASLP, 18(7), 1766–1774 (SRMR).
     - *Limitación crítica para SDV-SDI:* Tanto NISQA (entrenado en habla telefónica/VoIP) como SRMR (ratio de modulación voz-reverberación para habla) **no están calibrados para voz cantada musical con reverberación artística ni para mezclas instrumentales complejas**. Si se usaran ingenuamente como selectores en SDV, podrían penalizar la reverberación vocal legítima calificándola como degradación!
   - **Ephraim, Y., & Malah, D. (1984).** *Speech enhancement using a minimum mean-square error short-time spectral amplitude estimator.* IEEE TASSP, 32(6), 1109–1121; y **Cappé, O. (1994).** *Elimination of the musical noise phenomenon with the Ephraim and Malah noise suppressor.* IEEE TSAP, 2(2), 345–349.
     - *Demostrado en la bibliografía:* Fluctuaciones aleatorias rápidas de la ganancia bin-a-bin producen tonos espurios aislados (*musical noise*); la suavización temporal tipo *decision-directed* amortigua esa varianza al coste de controlar cuidadosamente el compromiso entre suavidad y borrosidad de transitorios.
   - **Wisdom, S., Hershey, J. R., Wilson, K., Thorpe, J., Chinen, M., Patton, B., & Saurous, R. A. (2019).** *Differentiable Consistency Constraints for Improved Deep Speech Enhancement.* IEEE ICASSP 2019.
     - *Demostrado en la bibliografía:* Modificar independientemente bins STFT rompe la consistencia de fase/magnitud de una STFT realizable; proyectar o suavizar máscaras reduce inconsistencias al reconstruir en el tiempo. *(Nota: en SDV-SDI **no** se aplica su restricción de suma exacta de fuentes al Mix, pero su análisis de inconsistencia STFT sí aplica directamente al variar máscaras adaptativas por bin).*

### 1.3 El problema fundamental de la confianza ciega sin referencia limpia

Para diseñar un consenso adaptativo honesto en **SDV-SDI_SGM**, es necesario distinguir con precisión matemática qué puede estimarse sin referencia (*blind*) y qué **no** puede inferirse sin caer en circularidad:

1. **Trampa de la "confianza por acuerdo" (recaída en Investigación 2):**
   Si se define la confianza local de un modelo $k$ como su cercanía al promedio o mediana de los $K$ modelos (p. ej. $C_k(t,f) = \exp(-\|y_k - \bar{y}\|^2 / \sigma^2)$), cualquier modelo minoritario que recupere una consonante, respiración o cola de reverberación recibirá confianza mínima. Ese criterio **no aporta capacidad adaptativa real frente al detalle minoritario**: simplemente reproduce la lógica estadística de Investigación 2 con otro nombre.
2. **Señales de selección independientes del acuerdo entre modelos:**
   Para superar esa trampa existen únicamente dos familias de indicadores no circulares:
   - **Pistas condicionadas al Mix Original (*Mix-Driven Cues*):** Características acústicas locales extraídas de $X_c(t,f)$ (banda de frecuencia, densidad armónica vs. percusiva, presencia de *onset*/transitorio, actividad vocal estimada con margen de seguridad, energía local y relación espectral). Permiten aplicar reglas de especialización conocidas *a priori* por familia o perfil de modelo (p. ej., dar prioridad en transitorios al modelo $k$ cuya arquitectura temporal preserva mejor los ataques, aunque los otros $K-1$ modelos espectrales discrepen).
   - **Pistas intrínsecas de anomalía o fuga respecto al Mix (*Reference-Free Consistency & Bleed Cues*):** Indicadores locales por modelo que detectan patologías físicas directas respecto a $X_c(t,f)$ sin depender de la mayoría:
     - *Exceso fuera de $[0,1]$ o desfase severo en proyección:* Valores de $M_{k,c}^{(proj)}(t,f) < 0$ o $M_{k,c}^{(proj)}(t,f) > 1$, o componente en cuadratura muy grande $|\operatorname{Im}(\widehat{S}_{k,c} X_c^*)| \gg |\operatorname{Re}(\widehat{S}_{k,c} X_c^*)|$ *(aunque, como se advierte en 1.2 y Etapa 4, una fuente real puede superar $|X_c|$ cuando hubo cancelación en la mezcla; por ello es una señal de riesgo de artefacto, no prueba absoluta)*.
     - *Fuga en ausencia de fuente (exclusiva o asimétrica por rama):* En **SDI**, si el Mix presenta un pasaje estrictamente instrumental confirmado con margen conservador y un modelo vocal $\widehat{S}_{voc,k,c}$ aún extrae energía sustancial, dicha energía corresponde con alta probabilidad a *bleed* instrumental erróneamente clasificado como voz; atenuar ese modelo en ese pasaje evita perforar el SDI.
     - *Pérdida extrema de envolvente / colapso de energía:* Si en un pasaje de decaimiento o reverberación un modelo cae bruscamente a cero antes que la envolvente del Mix en bandas vocales mientras otro mantiene una caída exponencial coherente con el Mix, existe riesgo de truncamiento artificial (*gating* excesivo de reverb).

### 1.4 Taxonomía de familias adaptativas y de selección estudiadas

| Familia / Variante | Naturaleza de la decisión | Fuente de adaptación | Riesgo principal en audio | Viabilidad conceptual en SDV-SDI |
| :--- | :--- | :--- | :--- | :--- |
| **1. Enrutamiento adaptativo por subbandas y régimen (*Mix-Driven Soft Gating*)** | Pesos suaves $w_{k,c}(t,b)$ continuos | Rasgos del Mix Original (banda, HPSS, *onset*, actividad) + perfil declarado del modelo | Errores de clasificación del régimen (p. ej. confundir violín/synth con voz) | **Alta** (no depende de votación mayoritaria y protege detalles minoritarios si el perfil está bien calibrado) |
| **2. Selección dinámica de subconjunto competente (*DES / Top-$M$ / Sparsemax*)** | Subconjunto activo $\mathcal{C}_c(t,b) \subseteq \{1..K\}$ | Puntuación combinada (régimen + señales sin referencia) | Cambio brusco al entrar/salir modelos de $\mathcal{C}$ | **Media-Alta** (con suavizado temporal y umbral mínimo de permanencia) |
| **3. Selección discreta regularizada (*Viterbi / Histéresis por segmentos*)** | Ganador único $\hat{k}_c(m)$ por segmento temporal $m$ (y banda) | Puntaje de bloque $m$ con penalización por cambio $\lambda_{\text{switch}}$ | Cortes audibles o saltos de timbre/fase en fronteras de segmento | **Media** (requiere *crossfade* de transición y no es recomendable bin-a-bin) |
| **4. Ponderación por confianza ciega no circular (*Reference-Free Confidence*)** | Pesos continuos $w_{k,c}(t,f)$ | Indicadores intrínsecos vs. Mix (energía en silencio vocal, exceso de proyección, estabilidad temporal) | Confianza heurística mal calibrada que penalice señal legítima | **Media** (útil como factor atenuador asimétrico para bleed claro, riesgoso como criterio único) |
| **5. Selección dura bin-a-bin o trama-a-trama (`argmax` sin regularizar)** | Ganador único $\hat{k}_c(t,f)$ por bin | Puntaje instantáneo local | *Musical noise* severo, *zipper noise*, discontinuidad de fase | **Baja / Desaconsejada** sin regularización espacio-temporal |

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Compatibilidad por cardinalidad ($K_{inst}, K_{voc}$) y perfiles de modelos

A diferencia de la Investigación 2 (que exigía $K \ge 3$ o $K \ge 4$ para estadística robusta), los consensos adaptativos **sí pueden operar desde $K \ge 2$**:

- **Con $K = 2$ (mínimo viable si existe complementariedad real):** Si se dispone de 2 modelos claramente complementarios (p. ej., un modelo espectral de alta fidelidad vocal/reverb y un modelo temporal o de bajo bleed), el enrutamiento por régimen del Mix o por banda puede aprovechar lo mejor de ambos sin necesidad de un tercer voto mayoritario. *(Si ambos modelos tienen errores idénticos y ninguna complementariedad conocida, ningún selector puede mejorarlos).*
- **Con $K \ge 3$:** Permite combinar enrutamiento por régimen del Mix con **Selección Dinámica de Subconjunto (DES)**: seleccionar los $M < K$ modelos más competentes para el régimen local (p. ej. 2 de 4) y promediarlos suavemente, evitando contaminar la estimación con un modelo débil en esa banda o régimen sin perder la reducción de varianza del promedio.
- **Perfiles declarados vs. perfiles ciegos:** El enrutamiento por régimen (*Mix-Driven*) requiere metadatos descriptivos mínimos por modelo (p. ej., dominio de operación `waveform` / `stft`, alcance `full_vocal_with_reverb` vs. `instrumental_full`, o especialidad documentada en subbandas/transitorios). No requiere entrenar redes nuevas ni tener *ground truth*, pero tampoco adivina por arte de magia qué modelo es mejor en agudos si todas las entradas se etiquetan como "caja negra idéntica".

### 2.2 Compatibilidad entre dominios (Vía A vs. Vía B) en presencia de pesos variantes

La adaptación temporal/frecuencial introduce exigencias estrictas según el dominio de fusión:

1. **Vía B — Consenso adaptativo sobre máscaras proyectadas / de razón ($M_{k,c} \in [0,1]$ en STFT común):**
   - **Ventaja operativa:** Como todas las máscaras modulan la **misma fase del Mix Original** $X_c(t,f)$, variar pesos $w_{k,c}(t,b)$ suavemente entre modelos en el tiempo o entre subbandas **no provoca interferencia destructiva de fase entre modelos**.
   - **Límite físico:** Cambios bruscos de $M_c(t,f)$ entre bins o tramas adyacentes violan la consistencia STFT (Wisdom et al., 2019), generando *musical noise* o pre-ecos; además conserva las pérdidas propias de $M^{(proj)}/M^{(mag)}$ documentadas en Investigación 1.
2. **Vía A — Dominio temporal (`waveform`):**
   - **Advertencia crítica:** La selección dura muestra-a-muestra o por tramas sin *crossfade* ni alineamiento de fase entre dos señales de onda produce clics audibles y distorsión armónica inmediata.
   - Incluso un *crossfade* lineal suave $w(t)\hat{s}_1(t) + (1-w(t))\hat{s}_2(t)$ durante una transición sufre cancelación parcial si $\hat{s}_1$ y $\hat{s}_2$ presentan desfase cercano a $180^\circ$ en alguna banda de frecuencia. Por ello, en dominio temporal solo resulta viable la **conmutación por segmentos macro** (p. ej. secciones con/sin voz o cambios de pasaje en ventanas con cruce suave amplio y verificación de correlación local de fase).
3. **Vía A — STFT complejo (`complex_stft`):**
   - Permite pesos suaves por tiempo y subbanda $w_{k,c}(t,b) \in [0,1]$ sobre coeficientes complejos $Z_{k,c}(t,f)$, conservando la información en cuadratura que descarta $M^{(proj)}$, **siempre que** las entradas estén alineadas temporalmente y los pesos varíen de forma suave en $(t,f)$ para no agravar desfases locales entre modelos.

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

Sobre el espectrograma de análisis del Mix Original $X_c(t,f)$ (y opcionalmente métricas de las entradas individuales, sin mezclar canales $L$ y $R$ en el audio de salida), se definen cuatro descriptores acotados en $[0,1]$:

1. **Partición perceptual en subbandas $b \in \{1, \dots, B\}$:**
   Agrupación de los bins de frecuencia $f$ en bandas con significado acústico-musical (p. ej. Mel o bandas críticas: sub-graves, graves/cuerpo, zona fundamental/formantes vocales, presencia, sibilancias/aire, agudos extremos), evitando decisiones bin-a-bin aisladas.
2. **Índice local de transitoriedad / percusividad $p_{\text{perc}, c}(t,b) \in [0,1]$ (basado en HPSS + flujo espectral):**
   Mediante descomposición armónico-percusiva por filtros de mediana sobre $|X_c(t,f)|$ (FitzGerald, 2010; Driedger et al., 2014) combinada con flujo espectral rectificado (Bello et al., 2005):
   $$p_{\text{perc}, c}(t,b) = \frac{\sum_{f \in b} P_c(t,f)^\gamma}{\sum_{f \in b} \big(H_c(t,f)^\gamma + P_c(t,f)^\gamma\big) + \varepsilon}$$
   Valores cercanos a $1$ indican ataques percusivos o consonantes explosivas; valores cercanos a $0$ indican contenido armónico sostenido o colas de reverberación.
3. **Indicador de actividad vocal conservador $a_{\text{voc}, c}(t) \in [0,1]$:**
   Estimador suave de presencia vocal en la mezcla (combinando actividad en banda vocal frente a energía de contexto y consistencia entre las entradas vocales cuando el usuario configura un detector externo o heurístico), **protegido con margen de histéresis y piso mínimo**: un valor bajo de $a_{\text{voc}, c}(t)$ solo debe interpretarse como pasaje no vocal cuando la probabilidad cae por debajo de un umbral estricto durante un intervalo mínimo sostenido $T_{\text{min\_sil}}$, para **nunca** cortar respiraciones, inicios de sílaba o colas de reverberación vocal.
4. **Indicadores intrínsecos por modelo respecto al Mix (no dependientes de la mayoría):**
   - *Riesgo de exceso/desfase de proyección:*
     $$e_{k,c}^{\text{proj}}(t,b) = \frac{1}{|b|} \sum_{f \in b} \Big( \max(0, -M_{k,c}^{\text{raw}}(t,f)) + \max(0, M_{k,c}^{\text{raw}}(t,f) - 1) \Big)$$
     donde $M_{k,c}^{\text{raw}} = \frac{\operatorname{Re}(\widehat{S}_{k,c} X_c^*)}{|X_c|^2 + \varepsilon}$.
   - *Energía espuria en silencio vocal confirmado (para `branch_sdi`):*
     $$e_{k,c}^{\text{sil}}(t,b) = (1 - a_{\text{voc}, c}(t)) \cdot \frac{\sum_{f \in b} |\widehat{S}_{voc,k,c}(t,f)|^2}{\sum_{f \in b} |X_c(t,f)|^2 + \varepsilon}$$
   - *Tasa de decaimiento abrupto respecto al Mix (riesgo de mutilación de reverberación en `branch_sdv`):* Si $\partial_t \log E_{SDV,k,c}(t,b)$ cae mucho más rápido que $\partial_t \log E_{\text{Mix},c}(t,b)$ durante colas vocales con $a_{\text{voc}}$ decreciente, señala posible recorte de reverb en ese modelo.

### 3.3 Formulación matemática de las variantes adaptativas y de selección

Sea $\mathbf{r}_c(t,b)$ el vector de rasgos de régimen en la trama $t$ y subbanda $b$, y sea $S_{k,c}(t,b) \in \mathbb{R}$ la puntuación local de idoneidad asignada al modelo $k \in \{1, \dots, K\}$:

$$S_{k,c}(t,b) = \alpha_0 \, \pi_k(b) + \alpha_{\text{reg}} \, \Phi_k\big(\mathbf{r}_c(t,b)\big) - \alpha_{\text{pen}} \, \Psi_{k,c}(t,b)$$

donde:
- $\pi_k(b)$ es el perfil base por banda del modelo $k$ (heredado de Investigación 1 o uniforme $1/K$ si no se especifica);
- $\Phi_k(\mathbf{r}_c(t,b))$ mide la afinidad del modelo $k$ con el régimen local (p. ej. afinidad declarada por transitorios $\times p_{\text{perc},c}(t,b)$, o afinidad armónica $\times (1 - p_{\text{perc},c}(t,b))$);
- $\Psi_{k,c}(t,b) \ge 0$ agrupa penalizaciones por anomalías intrínsecas respecto al Mix ($e^{\text{proj}}$, $e^{\text{sil}}$ en SDI, etc.), acotada superiormente para evitar colapsos numéricos.

A partir de $\{S_{k,c}(t,b)\}_{k=1}^K$ se definen cuatro variantes principales comparables:

#### Variante 1 — Ponderación adaptativa suave (*Temperature-Scaled Softmax Gating* + Suavizado 2D)
1. **Pesos instantáneos por temperatura $\beta > 0$:**
   $$\tilde{w}_{k,c}(t,b) = \frac{\exp\big(\beta \, S_{k,c}(t,b)\big)}{\sum_{j=1}^K \exp\big(\beta \, S_{j,c}(t,b)\big)}$$
   *(Con $\beta \to 0$ converge a pesos base uniformes; con $\beta$ moderado realiza mezcla adaptativa; con $\beta \to \infty$ tiende a selección dura).*
2. **Suavizado espacio-temporal obligatorio sobre pesos (antes de aplicar a máscaras o espectros):**
   $$w_{k,c}(t,b) = \lambda_t \, w_{k,c}(t-1, b) + (1 - \lambda_t) \sum_{b' \in \mathcal{N}(b)} h_f(b, b') \, \tilde{w}_{k,c}(t, b')$$
   con $\lambda_t \in [0,1)$ y núcleo de banda normalizado $\sum_{b'} h_f(b,b') = 1$ (renormalizando $\sum_k w_{k,c}(t,b) = 1$).
3. **Aplicación:** Se proyecta $w_{k,c}(t,b)$ a todos los bins $f \in b$ mediante interpolación lineal suave entre centros de subbanda (evitando escalones en fronteras de banda) para obtener $w_{k,c}(t,f)$, y se combina en `mask_stft` ($M_c = \sum_k w_{k,c} M_{k,c}$) o `complex_stft` ($Z_c = \sum_k w_{k,c} Z_{k,c}$).

#### Variante 2 — Selección Dinámica de Subconjunto Competente (*DES / Top-$M$ o Umbral de Competencia*)
Inspirada en Ko et al. (2008) y Britto et al. (2014) para evitar promediar modelos inadecuados sin depender de un solo modelo:
1. Se define un margen de competencia $\Delta_{\text{comp}} \ge 0$ respecto al mejor puntaje local $S_{\max,c}(t,b) = \max_j S_{j,c}(t,b)$, o un cardinal máximo $M_{\text{top}} \in \{1, \dots, K\}$:
   $$\mathcal{C}_c(t,b) = \Big\{ k \in \{1..K\} : S_{k,c}(t,b) \ge S_{\max,c}(t,b) - \Delta_{\text{comp}} \Big\}$$
2. Se restringe la normalización *softmax* únicamente a $k \in \mathcal{C}_c(t,b)$ (asignando $\tilde{w}_{k,c}=0$ fuera de $\mathcal{C}_c$), aplicando después el mismo suavizado temporal/espectral $\lambda_t$ para que la entrada y salida de un modelo del subconjunto competente ocurra de forma gradual (*soft entry/exit*).

#### Variante 3 — Selección discreta regularizada por segmentos (*Viterbi / Histéresis*)
Orientada a evitar conmutación errática cuando se desea elegir un único modelo ganador por pasaje musical o macro-segmento $m$ (de duración $T_{\text{seg}}$, p. ej. $0.5\text{–}2.0\text{ s}$):
1. **Formulación por programación dinámica (Viterbi) en tiempo:** Dado el puntaje agregado de bloque $\bar{S}_{k,c}(m,b) = \frac{1}{|m|}\sum_{t \in m} S_{k,c}(t,b)$, se busca la secuencia de índices $\mathbf{k}^* = (\hat{k}_1, \dots, \hat{k}_M)$ que minimiza el costo global con penalización de transición $\lambda_{\text{switch}} > 0$:
   $$\mathbf{k}^* = \arg\min_{\{k_m\}} \sum_{m=1}^M \Big[ -\bar{S}_{k_m, c}(m,b) + \lambda_{\text{switch}} \cdot \mathbb{1}[k_m \neq k_{m-1}] \Big]$$
2. **Variante causal con histéresis:** Solo cambia del modelo activo $k_{\text{curr}}$ a un candidato $k_{\text{cand}}$ si $\bar{S}_{k_{\text{cand}}} > \bar{S}_{k_{\text{curr}}} + \Delta_{\text{hyst}}$ durante al menos $N_{\text{hold}}$ bloques consecutivos.
3. **Transición obligatoria sin cortes:** En todo cambio $\hat{k}_{m-1} \neq \hat{k}_m$, se aplica un *crossfade* coseno alzado sobre los pesos (en Vía B o `complex_stft`) o sobre las señales de onda alineadas en una ventana de transición $T_{\text{xfade}}$ (en `waveform`).

#### Variante 4 — Compuerta asimétrica guiada por actividad vocal (*Vocal-Presence Adaptive Gate* para SDI/SDV)
Formulación específica para resolver el compromiso *bleed vocal en SDI vs. pérdida instrumental* sin acoplar SDV y SDI:
- **En `branch_sdi`:** Cuando $a_{\text{voc},c}(t)$ indica ausencia vocal sostenida con alta certeza ($a_{\text{voc},c}(t) < \tau_{\text{sil\_voc}}$), el peso se desplaza suavemente hacia los modelos vocales con menor fuga en silencio ($e^{\text{sil}}$ mínimo) o atenúa el factor de resta vocal $\kappa_c(t) \in [\kappa_{\min}, 1]$ para impedir que residuos instrumentales falsamente detectados como voz sean restados del Mix Original.
- **En `branch_sdv`:** Cuando la envolvente vocal decae ($a_{\text{voc},c}(t)$ pasa de activo a transición de cola), se restringe o suaviza la asignación de peso a modelos instrumentales agresivos que absorben reverberación, priorizando aquellos que mantienen continuidad de decaimiento sin amputar el aire vocal.

### 3.4 Tratamiento estéreo L/R en la adaptación

Para respetar la Regla Invariable 6 (independencia estéreo L/R) evitando *stereo jitter*:
- **Nunca** se promedian ni mezclan $X_L(t,f)$ y $X_R(t,f)$ para producir audio ni máscaras comunes.
- Se contemplan dos modos experimentales comparables (análogos a Inv. 2):
  1. `"independent_lr_gating"`: Cada canal calcula sus rasgos $\mathbf{r}_c$, puntajes $S_{k,c}$ y pesos $w_{k,c}$ por separado.
  2. `"shared_read_only_regime"`: Para evitar que $L$ y $R$ seleccionen modelos con distinto timbre en una misma nota centrada o reverberación estéreo, los rasgos de régimen se evalúan con coherencia bilateral (tomando $\max(p_{\text{perc},L}, p_{\text{perc},R})$ o agregando puntajes normalizados de ambos canales activos con compuerta de canal silencioso $\gamma_c$ idéntica a Inv. 2) **exclusivamente para determinar un vector de pesos común $w_k(t,f)$**, aplicándolo después de manera independiente a $M_{k,L} / \widehat{S}_{k,L}$ y $M_{k,R} / \widehat{S}_{k,R}$ y realizando iSTFT independientes por canal.

---

## 4. Etapa 4 — Análisis de riesgos

1. **Riesgo de artefactos por conmutación (*Musical Noise*, *Zipper Noise* y discontinuidad de fase):**
   - *Mecanismo:* Cambios rápidos de peso o selección discreta entre modelos con distinta respuesta espectral generan modulación artificial de amplitud (*zipper noise*), islas espectrales en STFT (*musical noise*, Cappé 1994) y saltos de fase o cancelación durante *crossfades* en `waveform`.
   - *Mitigación documental:* Prohibición de `argmax` bin-a-bin sin suavizado; interpolación suave entre subbandas; suavizado temporal causal/simétrico $\lambda_t$ o penalización Viterbi $\lambda_{\text{switch}}$; preferencia por Vía B (`mask_stft`) o `complex_stft` alineado para adaptación fina en $(t,b)$, restringiendo `waveform` a conmutación macro de segmentos con verificación de correlación de fase local.

2. **Riesgo de error de clasificación de régimen (Falsos negativos y falsos positivos):**
   - *Falso negativo de actividad vocal en SDI:* Si $a_{\text{voc},c}(t)$ clasifica erróneamente un susurro, respiración o cola suave de reverberación como "silencio vocal", dejaría pasar *bleed* vocal hacia **SDI** o impediría limpiar los últimos ecos de la voz.
   - *Falso positivo percusivo/armónico en HPSS:* Un vibrato rápido o sibilancia intensa ("s", "t") puede elevar $p_{\text{perc}}$, desviando peso hacia un modelo diseñado para batería en lugar de voz.
   - *Mitigación:* Utilizar compuertas **suaves** (no cortes binarios a cero), histéresis asimétrica (ataque instantáneo ante entrada de voz, relajación lenta en decaimientos para cubrir reverberación) y pruebas de ablación específicas sobre sibilancias y colas.

3. **Riesgo de desestabilización estéreo L/R (*Stereo Jitter* / desplazamiento de panorama):**
   - *Mecanismo:* Si en `"independent_lr_gating"` el canal $L$ selecciona al Modelo A (más brillante en 8 kHz) y el canal $R$ al Modelo B (más oscuro en 8 kHz), una voz centrada o un plato panorámico cambia de anchura estéreo y oscila lateralmente.
   - *Mitigación:* Evaluar comparativamente `"independent_lr_gating"` frente a `"shared_read_only_regime"`, midiendo $\Delta \text{ILD}(t,f)$ y realizando escucha crítica con auriculares.

4. **Riesgo de sobreajuste heurístico y dependencia de metadatos de modelo:**
   - *Mecanismo:* Si el selector asigna afinidades $\Phi_k(\mathbf{r})$ mediante reglas rígidas diseñadas para una lista fija de modelos, puede degradarse al sustituir modelos o cambiar de género musical (rock denso vs. balada acústica vs. ópera/coros).
   - *Mitigación:* Separar la arquitectura general del selector (parámetros explícitos y trazables) de perfiles declarados opcionales; si no existen perfiles declarados, degradar de forma determinista a pesos uniformes o únicamente a las penalizaciones físicas no circulares verificables ($e^{\text{sil}}$, estabilidad).

5. **Riesgo de confundir consenso estadístico o métricas predictivas con calidad perceptual (Torcoli et al., 2021):**
   - *Mecanismo:* Utilizar predictores entrenados en habla (p. ej. NISQA/SRMR) o penalizar cualquier desviación respecto al promedio puede castigar reverberación musical natural o detalles minoritarios legítimos.
   - *Mitigación:* No emplear métricas de calidad telefónica sin validación musical; validar toda regla adaptativa en escucha ciega comparada contra Inv. 1 e Inv. 2.

6. **Complejidad computacional:**
   - Calcular HPSS + flujo espectral + suavizado 2D añade un coste lineal moderado en STFT (factor $\sim 1.5\text{–}2.5\times$ respecto a Inv. 1, muy inferior a ejecutar redes neuronales de separación), mientras Viterbi sobre $B$ subbandas y $M$ bloques es de orden $O(B \cdot M \cdot K^2)$ prácticamente despreciable para $K \le 10$.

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
- **Tasa de preservación de estimaciones minoritarias (diagnóstico H14):**
  - Porcentaje de regiones de ataque transitorio y colas de reverberación donde un modelo que habría sido atenuado por mediana/Huber (Inv. 2) recibe peso dominante $w_{k,c} > 0.5$ bajo la regla adaptativa (Inv. 3).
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

### 6.1 Contrato de entradas y validaciones heredadas (Infraestructura común)

Hereda las 5 validaciones previas sin alterar audio definidas en Investigación 1 (`sample_rate` idéntico al Mix, estéreo 2 canales L/R exactos, longitud exacta $N$ muestras, finitud sin `NaN`/`Inf`, hashes SHA-256) más las etiquetas de alcance `target_scope` definidas en Investigación 2. Admite $K \ge 2$ entradas por rama (`branch_sdv`, `branch_sdi`).

### 6.2 Parámetros específicos configurables (independientes por rama)

- `fusion_domain`: `"mask_stft"` (Vía B) | `"complex_stft"` (Vía A espectral complejo) | `"waveform"` (Vía A temporal, restringida a Variante 3 por bloques con *crossfade* y verificación de correlación de fase).
- `mask_extraction_mode` (si `"mask_stft"`): `"projected_real"` ($M^{(proj)} \in [0,1]$) | `"magnitude_ratio"` ($M^{(mag)} \in [0,1]$).
- `adaptive_mode`: `"subband_soft_gating"` | `"dynamic_ensemble_selection"` | `"viterbi_segment_selection"` | `"hysteresis_segment_selection"`.
- `band_scheme`: `"mel_bands"` | `"critical_bark"` | `"custom_hz_edges"` (número de subbandas $B$, p. ej. `8`–`24`), con `band_interp`: `"linear_center"` para transición suave entre bandas.
- `regime_cues`: lista opcional habilitada de `["hpss_percussiveness", "spectral_flux_onset", "vocal_activity_conservative", "projection_excess", "silent_vocal_bleed"]`.
- `model_profiles` (opcional): diccionario de afinidades declaradas por entrada $\Phi_k$ (p. ej. afinidad transitoria, armónica o por subbanda; si se omite, todas las entradas parten con perfil neutro $\Phi_k = 0$).
- `gating_params`:
  - `softmax_temperature` ($\beta > 0$);
  - `des_margin` ($\Delta_{\text{comp}} \ge 0$) o `des_top_m` ($1 \le M_{\text{top}} \le K$);
  - `temporal_ema` ($\lambda_t \in [0,1)$), `band_smooth_radius` (entero $\ge 0$);
  - `viterbi_switch_penalty` ($\lambda_{\text{switch}} > 0$), `segment_duration_sec` ($T_{\text{seg}} > 0$), `xfade_duration_sec` ($T_{\text{xfade}} \ge 0$);
  - `hysteresis_margin` ($\Delta_{\text{hyst}} \ge 0$), `hysteresis_hold_blocks` ($N_{\text{hold}} \ge 1$).
- `stereo_gating_mode`: `"independent_lr_gating"` | `"shared_read_only_regime"` (con `silent_channel_ratio` $\tau_{\text{sil}} \in (0,1)$).
- `safety_fallback`: `prior_weights` $\pi_k > 0$ ($\sum \pi_k = 1$, por defecto $1/K$) y piso `den_eps` (p. ej. `1e-12`).

### 6.3 Secuencia operativa y reglas deterministas de seguridad

1. **Análisis de solo lectura del Mix Original:** Calcular $X_c(t,f)$ (STFT bajo condiciones COLA/NOLA de Inv. 1) y extraer los descriptores $\mathbf{r}_c(t,b)$ habilitados sin modificar $X_c(t,f)$ ni mezclar señales L y R.
2. **Cálculo de puntajes $S_{k,c}(t,b)$ y sanitización numérica:** Si cualquier rasgo o puntaje produce `NaN`/`Inf` o el denominador del *softmax* o normalización es inválido ($\le \text{den\_eps}$), aplicar **fallback determinista inmediato** a los pesos base $\pi_k$ (equivalente a promedio ponderado estático de Investigación 1) incrementando el contador `adaptive_fallback_to_prior`.
3. **Validación de suma unitaria y suavizado:** Tras aplicar *DES*, *softmax*, Viterbi o histéresis y suavizado espacio-temporal, verificar $\sum_{k=1}^K w_{k,c}(t,f) = 1$ y $w_{k,c}(t,f) \in [0,1]$ en todo $(t,f)$ para impedir ganancias espurias (>1 o negativas) y respetar la prohibición de alteración global de ganancia/EQ (Sección 10).
4. **Cierre de segmento en `waveform` (si aplica):** Si `fusion_domain == "waveform"` con Variante 3 y $\hat{k}_m \neq \hat{k}_{m-1}$, calcular la correlación de fase local en la ventana de cruce $T_{\text{xfade}}$; si la correlación cruzada normalizada cae por debajo de un umbral de seguridad (riesgo de cancelación en contrafase), registrar `xfade_phase_warning` y evitar la conmutación o degradar a peso base en esa frontera según configuración.
5. **Derivación final desde el Mix Original:** Calcular $\widehat{S}_{inst,c}$ / $M_{inst,c}$ y $\widehat{S}_{voc,c}$ / $M_{voc,c}$ de forma independiente y obtener $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ manteniendo L y R separados en iSTFT y exportación PCM sin postprocesado prohibido.

### 6.4 Salidas y trazabilidad adicional (`report.json`)

Además de `SDV.wav`, `SDI.wav` y los campos estándar:
- Registrar métricas resumidas de comportamiento adaptativo por rama (`branch_sdv`, `branch_sdi`): entropía promedio de pesos $H_w$, tasa de conmutación (*switch rate*), variación temporal media $\text{TV}_t(w)$, uso relativo promedio $\bar{w}_k$ por modelo y por banda, porcentaje de frames afectados por compuerta vocal (`vocal_gate_active_ratio`), contadores `adaptive_fallback_to_prior` y `xfade_phase_warning`, y distribución diagnóstica del residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Demostrado en la bibliografía vs. Hipótesis para SDV-SDI_SGM

| Aspecto técnico | Demostrado en la bibliografía externa | Hipótesis propuesta para SDV-SDI_SGM (no probada aún) |
| :--- | :--- | :--- |
| **Fusión dinámica vs. selección de 1 modelo** | Pesos dinámicos (DNN supervisada) superaron a selección única en SDR en mejora de habla y extracción vocal (Jaureguiberry et al., 2016). | El enrutamiento suave por subbandas y régimen del Mix puede aproximar parte de esa ganancia **sin requerir entrenamiento supervisado ni referencia limpia**. |
| **Especialización espectral/temporal y por bandas** | Modelos de onda vs. espectrograma y arquitecturas por subbandas (BSRNN, Mel-RoFormer) exhiben fortalezas distintas por rango y tipo de sonido (Yu & Cheuk, 2021; Luo & Yu, 2023; Lu et al., 2023). | Enrutar por subbandas + transitoriedad HPSS protegerá ataques instrumentales y sibilancias minoritarias mejor que Inv. 1 e Inv. 2. |
| **DES (subconjunto competente)** | Seleccionar un subconjunto local competente mejora frente a selección de un único clasificador en MCS (Ko et al., 2008; Britto et al., 2014). | Aplicar DES suavizado en $(t,b)$ mejorará la limpieza sin perder la reducción de varianza cuando varios modelos son competentes. |
| **Suavizado anti-*musical noise*** | Las variaciones rápidas de ganancia en STFT generan *musical noise*; suavizar en tiempo/frecuencia lo atenúa (Ephraim & Malah, 1984; Cappé, 1994; Wisdom et al., 2019). | El suavizado $\lambda_t$ + interpolación de subbandas evitará burbujeo y saltos de fase en `mask_stft` sin borrar transitorios rápidos. |
| **Predicción ciega de calidad** | 2f-model/NISQA/SRMR predicen calidad perceptual en sus dominios de habla/codificación; Manilow et al. (2017) predicen SDR en algoritmos de pistas clásicas (Torcoli et al., 2021; Mittag et al., 2021; Falk et al., 2010). | Las heurísticas no circulares basadas en el Mix ($e^{\text{sil}}$, $e^{\text{proj}}$) son preferibles a métricas de habla (NISQA/SRMR) porque estas últimas podrían penalizar la reverberación musical en SDV. |

### 7.2 Verificación de conformidad con el Plan Maestro

| Regla / Control del Plan Maestro | Cumplimiento en Investigación 3 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados del Mix Original (Regla 1) | Cumplido: $SDV = Mix - \widehat{S}_{inst}$ y $SDI = Mix - \widehat{S}_{voc}$ | Conforme |
| Consenso vocal e instrumental independientes (Regla 2) | Cumplido: ramas, rasgos, pesos y modos configurables por separado | Conforme |
| Sin complementariedad ni suma exacta forzada (Reglas 4–5) | Cumplido: sin acoplamiento $M_{inst}+M_{voc}=1$ ni $SDV+SDI=Mix$ | Conforme |
| Procesamiento estéreo independiente L/R (Regla 6) | Cumplido: sin downmix mono; señales L/R y sus iSTFT independientes | Conforme |
| Protección de detalles minoritarios legítimos | Cumplido: se evita la trampa de "confianza por acuerdo" y se priorizan pistas del Mix | Conforme |
| Límites de Sección 10 (sin código, audio, ni ganador) | Cumplido: investigación estrictamente documental sin declarar ganador | Conforme |

---

## 8. Etapa 8 — Estado preliminar, limitaciones y cuestiones abiertas (No aprobada)

### 8.1 Estado administrativo y técnico actual

- **Estado documental:** **`en investigación`** (**NO aprobada documentalmente**). Su posible aprobación documental queda pendiente de auditoría técnica independiente (ChatGPT) y revisión final del usuario.
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

### 8.2 Dudas, limitaciones y aspectos no verificables en fase documental

1. **Ausencia de verificación auditiva real:** No es posible saber de antemano si el suavizado temporal $\lambda_t$ necesario para suprimir *musical/zipper noise* en Vía B introduce borrosidad perceptible en consonantes rápidas o ataques de percusión en SDV-SDI.
2. **Riesgo real de errores en detección de actividad vocal ($a_{\text{voc}}$) y HPSS:** En mezclas densas con instrumentos solistas de rango vocal (saxofón, guitarra con distorsión armónica, sintetizadores formánticos) o reverberaciones muy largas, ningún detector de actividad vocal ni HPSS no supervisado es infalible; queda abierto determinar experimentalmente qué márgenes conservadores ($\tau_{\text{sil\_voc}}$, $T_{\text{min\_sil}}$) evitan por completo mutilar la voz en SDV y las colas vocales en SDI.
3. **Dependencia de metadatos de perfil de modelo ($\Phi_k$):** Si las entradas provienen de modelos heterogéneos sin perfil conocido de especialidad por banda/transitorio, la parte de enrutamiento por perfil ($\Phi_k$) se vuelve neutra y la adaptación depende únicamente de penalizaciones intrínsecas respecto al Mix ($e^{\text{sil}}$, $e^{\text{proj}}$), cuya ganancia auditiva real frente a Inv. 1 e Inv. 2 está por comprobar.
4. **Comportamiento del exceso de proyección ($e^{\text{proj}}$) en bins con cancelación previa en el Mix:** En pasajes polifónicos donde voz e instrumento están parcialmente en contrafase en la mezcla, una fuente real puede superar localmente a $|X_c|$ ($M^{(proj)} > 1$); usar $e^{\text{proj}}$ como penalización demasiado fuerte podría castigar erróneamente estimaciones válidas.
5. **Brecha frente al selector oráculo:** Queda abierto cuantificar experimentalmente qué fracción de la mejora teórica de un selector *Oráculo* puede capturarse sin acceso a los stems originales.
6. **Imposibilidad de verificar calibración de parámetros sin audio real:** Los valores óptimos de $B$, $\beta$, $\lambda_t$, $\Delta_{\text{comp}}$, $\lambda_{\text{switch}}$ y el balance entre `"independent_lr_gating"` y `"shared_read_only_regime"` no pueden fijarse teóricamente y requieren experimentos controlados futuros (C1–C3).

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
*Borrador técnico inicial de Investigación 3. No aprobada documentalmente; pendiente de auditoría técnica independiente y revisión final del usuario conforme a la Opción C.*

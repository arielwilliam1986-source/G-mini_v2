# Investigación 4 — Consensos estadísticos y probabilísticos

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 4 — Consensos estadísticos y probabilísticos  
**Predecesoras cerradas:**  
- Investigación 1 — Promedios y ponderaciones (`aprobado documentalmente`)  
- Investigación 2 — Consensos robustos (`aprobado documentalmente`)  
- Investigación 3 — Consensos adaptativos y selección (`aprobado documentalmente`)  
**Estado:** **`aprobado documentalmente`** *(cierre documental aprobado tras auditoría técnica independiente `READY_FOR_DOCUMENTARY_APPROVAL` y confirmación formal del usuario; hallazgos **H4-01 a H4-07** resueltos; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)*  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, principios invariables y límites de esta etapa

De acuerdo con la **Estrategia Opción C** (Sección 3), las **Reglas invariables** (Sección 2) y los **Límites y controles** (Sección 10) del Plan maestro:

1. **Principios acústicos invariables del proyecto:**
   - **SDV** y **SDI** se derivan siempre de forma independiente desde el **Mix Original**:
     $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
   - El consenso vocal (`branch_sdi`) y el consenso instrumental (`branch_sdv`) son independientes entre sí (pueden diferir en modelos, stems, $K$, dominio y formulación estadística).
   - **No** se exige complementariedad perfecta ($M_{inst} + M_{voc} = 1$) ni reconstrucción exacta ($SDV + SDI = Mix$).
   - Se conserva estrictamente el **procesamiento estéreo independiente L/R**; no se admite *downmix* mono ni intercambio de audio entre canales como sustituto de la evaluación estéreo.
   - Se priorizan la **naturalidad**, la **espacialidad**, la **reverberación** y la **preservación de detalles musicales legítimos** por encima de métricas estadísticas agregadas; **no se confunde incertidumbre estadística ni error cuadrático esperado con calidad perceptual**.
   - **Una estimación estadísticamente minoritaria puede contener detalles musicales válidos** (consonantes, respiraciones, transitorios o colas de reverberación) que la mayoría correlacionada de modelos suprimió.
2. **Límites estrictos respetados:**
   - Este documento es **exclusivamente investigación documental**.
   - **No** se implementan motores, **no** se modifican motores archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2), **no** se ejecutan separaciones ni pruebas sobre audio real, **no** se fijan valores empíricos arbitrarios como calibrados, **no** se presentan hipótesis como resultados demostrados y **no** se declara ningún método ganador.
3. **Estatus administrativo:**
   - Esta investigación cuenta con **cierre documental aprobado (`aprobado documentalmente`)** tras auditoría técnica independiente (`READY_FOR_DOCUMENTARY_APPROVAL`) y aprobación formal del usuario conforme a la Opción C; dicha aprobación **no** constituye validación auditiva ni experimental, **no** declara método ganador y **no** autoriza la implementación ni modificación de motores.

---

## 1. Etapa 1 — Investigación documental y fundamentos científicos

### 1.1 Motivación y posición respecto a las Investigaciones 1, 2 y 3

Las tres líneas predecesoras exploraron sucesivamente pesos estáticos (Inv. 1), resistencia frente a valores atípicos mediante dispersión marginal (Inv. 2) y enrutamiento por contexto acústico del Mix Original (Inv. 3). Sin embargo, dejaron abiertas tres cuestiones estructurales que justifican estudiar métodos estadísticos y probabilísticos en la **Investigación 4**:

1. **Correlación y redundancia entre errores de modelos:** Si $K = 4$ modelos de entrada incluyen tres variantes entrenadas con arquitectura y datos casi idénticos (p. ej. tres modelos espectrales similares) y un único modelo arquitectónicamente distinto (p. ej. temporal o híbrido), tanto el promedio aritmético (Inv. 1) como la mediana (Inv. 2) otorgan de facto un peso combinado de $\approx 3/4$ al bloque redundante frente a $1/4$ al modelo diverso. La teoría de combinación de estimadores utiliza la matriz de covarianza de errores $\Sigma_e$ precisamente para descontar redundancia informacional cuando sus supuestos se cumplen (Bates & Granger, 1969; Timmermann, 2006).
2. **Cuantificación explícita de incertidumbre:** Los métodos previos devuelven una estimación puntual consensuada ($\widehat{S}_c$ o $M_c$), sin modelar explícitamente la incertidumbre residual ni distinguir entre incertidumbre intrínseca de los datos y desacuerdo epistémico entre modelos (Kendall & Gal, 2017).
3. **Limitación crítica que motiva la cautela en SDV-SDI:** A diferencia de problemas con señal verdadera observable (*ground truth*) o modelos probabilísticos bien especificados, en separación musical ciega **la fuente limpia $S_c$ no se observa en inferencia**. En consecuencia, las técnicas clásicas basadas en covarianza, máxima verosimilitud (MLE/EM) o ponderación Bayesiana por precisión inversa enfrentan problemas severos de **identificabilidad**, **colinealidad** y **sesgo compartido**, pudiendo comportarse igual o peor que un promedio simple si se aplican de manera ingenua.

### 1.2 Revisión crítica de la bibliografía científica y distinción de dominios

A continuación se analiza la evidencia publicada relevante, distinguiendo estrictamente lo demostrado en su dominio original de las limitaciones de traslación a **SDV-SDI_SGM**:

1. **Combinación lineal óptima por covarianza, Mínimos Cuadrados y el *Forecast Combination Puzzle*:**
   - **Bates, J. M., & Granger, C. W. J. (1969).** *The Combination of Forecasts.* Operational Research Quarterly, 20(4), 451–468.
     - *Demostrado en la bibliografía:* Para estimadores insesgados con matriz de covarianza de errores $\Sigma_e$ conocida y definida positiva, la combinación lineal de mínima varianza (equivalente a mínimos cuadrados generalizados bajo suma unitaria) utiliza pesos $\mathbf{w}^* = \Sigma_e^{-1}\mathbf{1}/(\mathbf{1}^T\Sigma_e^{-1}\mathbf{1})$, logrando varianza menor o igual que cualquiera de los estimadores individuales y explotando baja o negativa correlación entre errores.
     - *Limitaciones para SDV-SDI:* Exige conocer o estimar $\Sigma_e$ respecto a una verdad conocida (inalcanzable en inferencia ciega sin conjunto calibrado), asume sesgo igual o nulo y estacionariedad de $\Sigma_e$, y minimiza únicamente el error cuadrático medio (MSE), no la calidad perceptual musical.
   - **Granger, C. W. J., & Ramanathan, R. (1984).** *Improved Methods of Combining Forecasts.* Journal of Forecasting, 3(2), 197–204.
     - *Demostrado en la bibliografía:* Demuestra la equivalencia algebraica entre pesos óptimos de mínima varianza y regresión por Mínimos Cuadrados Ordinarios (OLS) sobre salidas reales (con o sin término independiente y restricción de suma unitaria).
   - **Timmermann, A. (2006).** *Forecast Combinations.* En *Handbook of Economic Forecasting*, Vol. 1, pp. 135–196.
     - *Demostrado en la bibliografía:* Documenta empírica y analíticamente el llamado ***"Forecast Combination Puzzle"***: en muestras finitas y ante modelos con errores altamente correlacionados o no estacionarios, invertir la matriz de covarianza muestral $\widehat{\Sigma}_e^{-1}$ amplifica ruido de muestreo y produce pesos extremos e inestables que frecuentemente obtienen **peor error fuera de muestra que la media aritmética uniforme $1/K$**.
   - **Ledoit, O., & Wolf, M. (2004).** *A well-conditioned estimator for large-dimensional covariance matrices.* Journal of Multivariate Analysis, 88(2), 365–411.
     - *Demostrado en la bibliografía:* Proponen el estimador de **encogimiento lineal (*shrinkage*)** $\widehat{\Sigma}_{\text{shrunk}} = (1-\delta_{\text{lw}})\widehat{\Sigma} + \delta_{\text{lw}} F$ hacia una matriz objetivo bien condicionada $F$ (con intensidad asintóticamente óptima bajo norma de Frobenius sin asumir normalidad), garantizando invertibilidad y condicionamiento numérico estable cuando la dimensión respecto al número de muestras degrada $\widehat{\Sigma}$.
     - *Aplicación a SDV-SDI:* Indispensable si se desea regularizar matrices de covarianza entre $K$ modelos en ventanas temporales cortas o ante alta colinealidad inter-modelo.

2. **Estimación de fiabilidad y varianzas sin referencia limpia (*Unsupervised Reliability, EM & 3CH*):**
   - **Grubbs, F. E. (1948).** *On Estimating Precision of Measuring Instruments and Product Variability.* Journal of the American Statistical Association, 43(242), 243–264; **Gray, J. E., & Allan, D. W. (1974).** *A Method for Estimating the Frequency Stability of an Individual Oscillator.* Proceedings of the 28th Annual Symposium on Frequency Control (*Three-Cornered Hat*, 3CH); y **Premoli, A., & Tavella, P. (1993).** *A revisited three-cornered hat method for estimating frequency standard instability.* IEEE Transactions on Instrumentation and Measurement, 42(1), 7–13.
     - *Demostrado en la bibliografía:* Con $K = 3$ estimadores bajo errores aditivos mutuamente no correlacionados, las varianzas de diferencias pareadas $\operatorname{Var}(\widehat{Y}_k - \widehat{Y}_j)$ permiten identificar $\sigma_k^2$ sin señal verdadera. Premoli & Tavella (1993) muestran que cuando existen correlaciones cruzadas no nulas, el problema de covarianza completa queda **estructuralmente subdeterminado** y el estimador clásico sin correlación puede arrojar **varianzas negativas** (además de sufrir variabilidad muestral finita).
     - *Limitación crítica para SDV-SDI:* En separación musical los errores de modelos distintos suelen presentar correlación positiva ($\sigma_{kj} > 0$) y variabilidad muestral en ventanas cortas, impidiendo identificar de manera única $\sigma_k^2$ sin hipótesis adicionales o calibración.
   - **Dempster, A. P., Laird, N. M., & Rubin, D. B. (1977).** *Maximum Likelihood from Incomplete Data via the EM Algorithm.* JRSS Series B, 39(1), 1–38; **Dawid, A. P., & Skene, A. M. (1979).** *Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm.* Applied Statistics, 28(1), 20–28; **Raykar, V. C., Yu, S., Zhao, L. H., et al. (2010).** *Learning From Crowds.* JMLR, 11, 1297–1322; **Parisi, F., Strino, F., Nadler, B., & Kluger, Y. (2014).** *Ranking and combining multiple predictors without labeled data.* PNAS, 111(4), 1253–1258; y **Li, Q., Li, Y., Gao, J., Zhao, B., Fan, W., & Han, J. (2014).** *Resolving Conflicts in Heterogeneous Data by Truth Discovery and Source Reliability Estimation.* ACM SIGMOD 2014 (CRH).
     - *Demostrado en la bibliografía:* Dempster et al. (1977) fundamentan el algoritmo EM formal mediante la esperanza de la log-verosimilitud completa respecto a la distribución posterior exacta de las variables latentes (incluyendo momentos de segundo orden, lo que garantiza ascenso monótono de la verosimilitud observada bajo regularidad estándar); Dawid-Skene, Raykar, Parisi y CRH adaptan la estimación conjunta de verdad latente y fiabilidad bajo **independencia condicional** (o su aproximación en datos heterogéneos).
     - *Limitación crítica para SDV-SDI:* Los modelos de separación no cumplen independencia condicional de errores ni garantizan ascenso monótono si se introducen heurísticas de peso ajenas a la verosimilitud; además, si $K-1$ modelos comparten un sesgo sistemático (suprimir colas de reverberación o respiraciones), cualquier criterio iterativo basado en concordancia mayoritaria puede atenuar al modelo minoritario valioso.

3. **Inferencia Bayesiana, Bayes Empírico, BMA vs. *Predictive Stacking*, Incertidumbre y Modelado Gaussiano en Audio:**
   - **Morris, C. N. (1983).** *Parametric Empirical Bayes Inference: Theory and Applications.* JASA, 78(381), 47–55; y **Efron, B. (2010).** *Large-Scale Inference: Empirical Bayes Methods for Estimation, Testing, and Prediction.* Cambridge University Press.
     - *Demostrado en la bibliografía:* En Bayes Empírico, cuando los parámetros del *prior* se estiman a partir de un conjunto de unidades o datos relacionados, el estimador puntual incorpora encogimiento útil, pero la **varianza posterior ingenua que trata los hiperparámetros estimados como fijos subestima la incertidumbre real** y no equivale a una actualización Bayesiana con *prior* externo independiente sobre la misma observación puntual.
   - **Hoeting, J. A., Madigan, D., Raftery, A. E., & Volinsky, C. T. (1999).** *Bayesian Model Averaging: A Tutorial.* Statistical Science, 14(4), 382–417; **Clyde, M., & Iversen, E. S. (2013).** *Bayesian Model Averaging in the M-Open Predictive Framework.* En *Bayesian Theory and Applications*, Oxford University Press, pp. 483–498; y **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions.* Bayesian Analysis, 13(3), 917–1007.
     - *Demostrado en la bibliografía:* Hoeting et al. (1999) sistematizan BMA bajo el enfoque estándar ($\mathcal{M}$-cerrado). Clyde & Iversen (2013) y Yao et al. (2018) distinguen el marco $\mathcal{M}$-abierto (ningún modelo candidato es el generador exacto de la realidad, como ocurre en separación musical): bajo muestreo creciente ($N \to \infty$) y verosimilitudes estándar dominadas por divergencia KL con un único minimizador estricto, los pesos posteriores de BMA pueden **concentrarse asintóticamente** en un solo modelo (actuando de facto como selección suave de modelo), aunque en muestras finitas, modelos casi colineales/empatados en KL o verosimilitudes templadas BMA puede repartir peso entre múltiples modelos. Frente a la interpretación de probabilidad de modelo verdadero, el **apilamiento predictivo (*Bayesian Predictive Stacking*)** optimiza directamente pesos convexos de combinación predictiva mediante validación cruzada (*PSIS-LOO*) bajo reglas de puntuación propias.
   - **Kendall, A., & Gal, Y. (2017).** *What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?* NeurIPS 2017.
     - *Demostrado en la bibliografía:* Distingue formalmente entre **incertidumbre aleatoria** (*aleatoric*: ruido o ambigüedad inherente al dato que no desaparece con más datos, modelable como varianza heteroescedástica $\sigma^2(x)$) e **incertidumbre epistémica** (*epistemic*: ignorancia del modelo fuera de distribución o desacuerdo entre hipótesis paramétricas, capturable mediante conjuntos/muestreo).
   - **Nugraha, A. A., Liutkus, A., & Vincent, E. (2016).** *Multichannel Audio Source Separation with Deep Neural Networks.* IEEE/ACM TASLP, 24(10), 1652–1664; **Uhlich, S., Porcu, M., Giron, F., et al. (2017).** *Improving Music Source Separation Based on Deep Neural Networks Through Data Augmentation and Network Blending.* IEEE ICASSP 2017; y **Vincent, E., Virtanen, T., & Gannot, S. (Eds.) (2018).** *Audio Source Separation and Speech Enhancement.* Wiley.
     - *Demostrado en la bibliografía:* Formalizan la separación espectral en STFT complejo bajo el **Modelo Gaussiano Local (LGM)** ($\mathbf{s}_j(t,f) \sim \mathcal{N}_c(\mathbf{0}, v_j(t,f)\mathbf{R}_j(f))$), donde el estimador MMSE posterior coincide con el **filtro de Wiener**; Uhlich et al. (2017) muestran empíricamente en DSD100 que mezclar linealmente salidas espectrales de redes complementarias (FFNN + LSTM) seguido de filtrado de Wiener multicanal supera a modelos individuales en SDR.
     - *Limitación crítica para SDV-SDI:* Los modelos preentrenados externos utilizados por separado no entregan sus covarianzas espaciales internas ni sus estimaciones de PSD calibradas al nivel común exacto; además, aplicar atenuación de Wiener excesiva basada en varianza inter-modelo en lugar de PSD real de fuente puede erosionar colas suaves de reverberación y transitorios delicados.
   - **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM TASLP, 29, 1530–1541.
     - *Demostrado en la bibliografía:* Reitera que métricas cuadráticas o de razón de energía (SDR, SNR, MSE) dependen del dominio y no equivalen a juicios perceptuales humanos.

### 1.3 Principio de identificabilidad sin referencia limpia e incertidumbre vs. calidad perceptual

Este apartado constituye la piedra angular matemática de la **Investigación 4**:

#### A. Geometría exacta de lo observable sin señal de referencia
Sea $S_c(t,f)$ la fuente objetivo desconocida (instrumental para `branch_sdv` o vocal para `branch_sdi`) y sea cada estimación observada $\widehat{Y}_{k,c}(t,f) = S_c(t,f) + e_{k,c}(t,f)$, donde el error real $e_{k,c} = b_k + \tilde{e}_{k,c}$ puede tener componente de sesgo sistemático $b_k$ y componente aleatoria $\tilde{e}_{k,c}$.

1. **Lo que NO es identificable en inferencia ciega:**
   Sin acceso a $S_c$, **no podemos observar $e_{k,c}$ directamente** ni medir la covarianza real de errores $\Sigma_e(b) = \mathbb{E}[\mathbf{e}_c \mathbf{e}_c^H]$. Medir la covarianza entre *estimaciones* $\operatorname{Cov}(\widehat{Y}_{k,c}, \widehat{Y}_{j,c}) = \operatorname{Var}(S_c) + \operatorname{Cov}(S_c, e_k + e_j) + \Sigma_{e,kj}$ está dominado por la energía común de la señal $\operatorname{Var}(S_c)$ (como ya se probó en Inv. 1).
2. **Lo que SÍ es algebraicamente observable sin referencia (el subespacio de diferencias pareadas):**
   Tomando como pivote cualquiera de los modelos (o el centroide muestral $\bar{Y}_c = \frac{1}{K}\sum_{k=1}^K \widehat{Y}_{k,c}$), la señal común desconocida $S_c$ **se cancela exactamente**:
   $$\Delta_{kj,c}(t,f) = \widehat{Y}_{k,c}(t,f) - \widehat{Y}_{j,c}(t,f) = e_{k,c}(t,f) - e_{j,c}(t,f)$$
   Si definimos la matriz de diferencias centradas respecto al promedio $\mathbf{D}_c(t,f) = \big(\widehat{Y}_{1,c} - \bar{Y}_c,\ \dots,\ \widehat{Y}_{K,c} - \bar{Y}_c\big)^T = \mathbf{P}_{\mathbf{1}^\perp} \mathbf{e}_c$, donde $\mathbf{P}_{\mathbf{1}^\perp} = I_K - \frac{1}{K}\mathbf{1}\mathbf{1}^T$ es el proyector ortogonal al vector $\mathbf{1}$, entonces la matriz observable de covarianza de diferencias:
   $$\widehat{\mathbf{\Omega}}_c(b) = \mathbb{E}\big[\mathbf{D}_c \mathbf{D}_c^H\big] = \mathbf{P}_{\mathbf{1}^\perp} \big(\Sigma_e(b) + \mathbf{b}\mathbf{b}^H\big) \mathbf{P}_{\mathbf{1}^\perp}$$
   tiene rango como máximo $K - 1$.
   - **Consecuencia matemática exacta (teorema de no identificabilidad del modo común):** La matriz observable $\widehat{\mathbf{\Omega}}_c(b)$ revela completamente la estructura de *discrepancia relativa y redundancia* en el subespacio ortogonal a $\mathbf{1}$ ($K-1$ grados de libertad), pero deja **matemáticamente inobservable** el error común paralelo a $\mathbf{1}$ ($\frac{1}{K}\sum_k e_k$, esto es, cuando todos los modelos omiten o distorsionan lo mismo) y **no distingue sin supuestos adicionales** entre "un modelo con error alto" y "un modelo único que no comparte el error de la mayoría".
   - **Consecuencia para el *Modo Calibrado* vs. *Modo Ciego*:** Solo si se realiza calibración previa *offline* sobre un conjunto de validación con stems limpios $\mathcal{D}_{\text{cal}}$ es posible estimar directamente $\Sigma_e(b)$ (para GLS, *Bayesian Stacking* o *prior* de sesgo). En inferencia ciega sobre música nueva, solo es observable $\widehat{\mathbf{\Omega}}_c(b)$ y las relaciones respecto al Mix Original $X_c(t,f)$.

#### B. Diferencia estricta entre incertidumbre estadística y calidad perceptual
- **Incertidumbre estadística:** Mide dispersión o varianza esperada de una estimación puntual respecto a una distribución de probabilidad o respecto a pérdida cuadrática $L_2$ ($\sigma_{\text{post}}^2$, entropía predictiva, MSE).
- **Calidad perceptual en SDV-SDI:** Depende de propiedades psicoacústicas no lineales: enmascaramiento frecuencial, ausencia de *musical noise* o bombeo, naturalidad de consonantes, textura de aire y continuidad de reverberación estéreo.
- **Implicación práctica directa:** Un estimador estadísticamente óptimo en varianza mínima (MMSE / Wiener / media de máxima precisión) puede promediar desfases o atenuar colas débiles de alta incertidumbre, sonando apagado o antinatural; inversamente, un modelo que conserva reverberación rica puede mostrar mayor varianza cuadrática local frente a un objetivo seco. Por ello, **ninguna estimación de incertidumbre estadística demuestra ni garantiza por sí sola calidad perceptual auditiva** (Plan Maestro, Sección 9).

### 1.4 Taxonomía de métodos estadísticos y probabilísticos estudiados

| Familia / Método | Base matemática | ¿Requiere $\mathcal{D}_{\text{cal}}$ con referencia? | Manejo de correlación entre errores | Riesgo sobre modelo minoritario valioso | Viabilidad conceptual en SDV-SDI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. GLS / Bates-Granger regularizado con *Shrinkage* y Simplex** | $\min_{\mathbf{w}\in\Delta_K} \mathbf{w}^T \widehat{\Sigma}_{\text{shrunk}} \mathbf{w}$ | Idealmente sí (para $\Sigma_e$ real); en modo ciego usa $\widehat{\mathbf{\Omega}}_{\text{shrunk}}$ con regularización hacia $\pi_k$ | **Explícito:** penaliza bloques de modelos con errores altamente correlacionados | **Moderado-Bajo** si $\Sigma$ modela redundancia del bloque mayoritario y se impone piso $w_{\min}$ | **Alta** (especial valor para controlar modelos redundantes) |
| **2. Fusión Bayesiana (Prior Externo) vs. Regularización por Encogimiento + *Stacking*** | (2A) Bayes conjugado con *prior* externo disjunto; (2B) encogimiento hacia $\boldsymbol{\pi}(b)$ sin reutilización Bayesiana inválida; (2C) *Stacking* en $\mathcal{D}_{\text{cal}}$ | (2A) Sí si el *prior* se calibra *offline*; (2B) no en modo ciego; (2C) **sí** ($\mathcal{D}_{\text{cal}}$) | Modela correlación si usa $\widehat{\Sigma}_{e,\text{shrunk}}$ o $\widehat{\mathbf{R}}_{\text{reg},c}$ | **Controlable** mediante piso de peso y encogimiento hacia $\boldsymbol{\pi}(b)$ | **Alta** (distingue claramente *prior* independiente, regularización y *Stacking*) |
| **3A. EM de Verosimilitud Compuesta Acotada (`composite_em_bounded`)** | E-step con $(\hat{\mu}_i, v_i)$ y M-step Inv-Gamma con $v_i$ en $[\sigma_{\min}^2, \sigma_{\max}^2]$ y $a_k$ fijos | No (inferencia ciega sobre bloques/bandas) | Aproximación por pesos compuestos $a_k$; asume independencia residual | **Moderado** (piso automático por $\sigma_{\max}^2 < \infty$, vulnerable a sesgo diverso compartido) | **Media** (derivación EM coherente, pero sin garantía de óptimo global ni ausencia de sesgo) |
| **3B. Estimación Iterativa Regularizada (`regularized_iterative_reweighting`, NO EM)** | Ponderación iterativa con mezcla $\eta_{\text{floor}}\boldsymbol{\pi}(b)$ (heurística CRH) | No (inferencia ciega con $\boldsymbol{\pi}$ base) | Descuenta redundancia vía $a_k$ y ancla hacia $\boldsymbol{\pi}(b)$ | **Moderado-Controlable** por $\eta_{\text{floor}}$, sin garantía de ascenso monótono | **Media** (heurística operativa estable; no atribuirle propiedades EM) |
| **4. *Three-Cornered Hat* (Grubbs) acotado** | Diferencias pareadas $V_{kj}$; NNLS $\mathbf{v} \ge \sigma_{\min}^2\mathbf{1}$ en $K \ge 4$ | No ($K \ge 3$) | **No identificable** si $\sigma_{kj} \neq 0$; NNLS absorbe $-2\sigma_{kj}$ sesgando $\hat{\sigma}_k^2$ | **Alto** (sesga a la baja bloques correlacionados y al alza modelos disidentes) | **Baja / Diagnóstica** (salvaguardas operativas ante $\hat{\sigma}_k^2 < 0$ o $< \sigma_{\min}^2$) |
| **5. Atenuación Posterior Tipo Wiener sobre Incertidumbre** | Factor de ganancia $G_c = \frac{\hat{P}_S}{\hat{P}_S + \gamma_w \hat{\sigma}_{\text{unc}}^2}$ sobre consenso | No (dispersión empírica) o sí ($\widehat{\Sigma}_e$ calibrada) | Depende de la medida de incertidumbre (no usa $\sigma_{\text{post}}^2$ inválido) | **Muy Alto** sobre reverberación y colas suaves (las atenúa como "ruido") | **Baja / Exploratoria** (exige piso de ganancia y validación auditiva estricta) |

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Compatibilidad por cardinalidad variable ($K_{inst}, K_{voc}$) y dependencia de referencia

Los consensos estadísticos presentan requisitos estrictos según la cantidad de estimaciones disponibles por rama:

- **$K = 1$:** No existe consenso ni matriz de diferencias.
- **$K = 2$:**
  - En **inferencia ciega sin calibración previa**, el sistema está **algebraicamente subdeterminado**: solo existe una diferencia observable ($\widehat{Y}_1 - \widehat{Y}_2$) para estimar dos varianzas y una covarianza ($\sigma_1^2, \sigma_2^2, \sigma_{12}$). Por tanto, **3CH/Grubbs y EM no son identificables con $K=2$** (sin *prior* externo asimétrico, EM simétrico degenera o asigna igual incertidumbre a ambos).
  - Con **calibración previa en $\mathcal{D}_{\text{cal}}$** (GLS / Bates-Granger / *Bayesian Stacking*), $K = 2$ **sí es plenamente compatible**, permitiendo combinar dos modelos complementarios ponderados por sus varianzas y covarianza calibradas en subbandas.
- **$K = 3$:**
  - Mínimo algebraico teórico para 3CH/Grubbs únicamente bajo el supuesto estricto de errores no correlacionados ($\sigma_{12}=\sigma_{13}=\sigma_{23}=0$), supuesto habitualmente violado en separación musical. En EM y GLS regularizado con $K=3$, la matriz $\widehat{\mathbf{\Omega}}$ tiene rango máximo $2$, exigiendo encogimiento de Ledoit-Wolf para evitar singularidad y pisos $\sigma_{\min}^2$ para evitar colapso binario.
- **$K \ge 4$:**
  - Rango operativo natural de los métodos estadísticos ciegos y semi-supervisados: proporciona $\binom{K}{2} \ge 6$ pares para diagnosticar redundancia entre grupos de modelos (p. ej. detectar si $3$ de $4$ modelos son casi colineales en $\mathbf{D}_c$) y permite estimar matrices regularizadas de covarianza de diferencias con mayor estabilidad numérica en subbandas.

### 2.2 Compatibilidad entre dominios (Vía B vs. Vía A) y coherencia estadística

1. **Vía B — Consenso estadístico sobre máscaras reales ($M_{k,c} \in [0,1]$ en STFT común):**
   - Permite definir medias, varianzas, matrices de covarianza reales simétricas $\Sigma(b) \in \mathbb{R}^{K \times K}$ y optimización cuadrática convexa en el **simplex unitario** $\Delta_K = \{\mathbf{w} \in \mathbb{R}^K : w_k \ge 0,\ \sum_k w_k = 1\}$.
   - Restringir $\mathbf{w} \in \Delta_K$ evita que pesos negativos de GLS sin restricción generen máscaras fuera de $[0,1]$, manteniendo validez física de atenuación sobre $X_c(t,f)$ y conservando la fase del Mix Original.
   - Mantiene las limitaciones propias de $M^{(proj)}/M^{(mag)}$ documentadas en Investigación 1.
2. **Vía A — Dominio espectral complejo (`complex_stft`, $Z_{k,c} \in \mathbb{C}$):**
   - Para aplicar combinaciones lineales de mínima varianza sobre coeficientes complejos manteniendo preservación de amplitud y fase esperadas, la matriz de covarianza pasa a ser **hermitiana compleja** ($\Sigma(b) = \mathbb{E}[\mathbf{e}_c \mathbf{e}_c^H] \in \mathbb{C}^{K \times K}$) o bien se restringe a **pesos reales no negativos** $w_k \in \Delta_K$ calculados sobre la parte hermitiana real $\operatorname{Re}(\widehat{\Sigma})$.
   - *Advertencia crítica:* En `complex_stft`, permitir pesos complejos arbitrarios o pesos reales negativos rota fases de forma no controlada y puede cancelar señal deseada; restringirse a pesos reales convexos $w_k \in \Delta_K$ sobre estimaciones complejas sigue sujeto a cancelación parcial si los modelos $Z_{k,c}$ presentan desfases locales cercanos a $180^\circ$.
3. **Vía A — Dominio temporal (`waveform`, $\hat{s}_{k,c}(n) \in \mathbb{R}$):**
   - Compatible estadísticamente con combinaciones lineales convexas globales o por sub-bloques largos usando matrices de covarianza temporales reales (estimadas en $\mathcal{D}_{\text{cal}}$ o en bloques estacionarios con encogimiento), pero **incompatible** con variaciones rápidas de pesos muestra-a-muestra o ganancia Wiener agresiva directa (que produciría modulación temporal audible y cancelación por desfase).

### 2.3 Precondiciones de entrada y compatibilidad asimétrica de stems

- **Acreditación previa de alineación temporal y polaridad:** Se hereda íntegramente el protocolo de la **Sección 6.1 de Investigación 3** (acreditación obligatoria por procedencia `source_mix_sha256`, `sample_rate`, longitud exacta $N$ muestras, ausencia de recortes/*offsets*/latencia residual declarada y polaridad nominal coherente, conservando NCC únicamente como diagnóstico auxiliar sin rechazos automáticos por baja correlación y prohibiendo desplazamientos temporales o inversiones automáticas). Si una entrada no está alineada temporalmente, su covarianza con las demás se distorsiona por rotación de fase $e^{j\omega\Delta n}$, invalidando cualquier matriz $\widehat{\Sigma}$ o varianza 3CH.
- **Compatibilidad de definiciones acústicas (`target_scope`):** Como se estableció en Investigaciones 2 y 3, los estimadores estadísticos globales (GLS, EM, 3CH) asumen que todos los $K$ modelos estiman la **misma cantidad física objetivo $S_c$** (salvo diferencia aleatoria de varianza o error acotado). Mezclar un stem *Karaoke Lead-only* o *De-Reverb* junto a stems de voz completa viola el supuesto de media común $\mu$, introduciendo sesgo estructural $b_k \neq 0$ que el estimador estadístico confundirá con error.

---

## 3. Etapa 3 — Diseño conceptual y formulación matemática

### 3.1 Arquitectura dual probabilística e independiente

Para cada rama (`branch_sdv` con $K_{inst}$ modelos instrumentales; `branch_sdi` con $K_{voc}$ modelos vocales) y **de forma estrictamente independiente por canal $c \in \{L, R\}$**:

1. **Separación de modos de estimación estadística:**
   - **Submodo A — Calibrado *offline* con referencia ($\mathcal{D}_{\text{cal}}$):** La matriz de covarianza de errores $\widehat{\Sigma}_e(b)$ (o pesos de *Bayesian Stacking*) se estima *offline* por subbanda $b \in \{1..B\}$ sobre un conjunto de validación independiente con referencias limpias, produciendo pesos base estadísticamente fundados $\mathbf{w}_{\text{cal}}(b)$ (distintos por rama).
   - **Submodo B — Inferencia ciega por bloques/subbandas (sin referencia):** En cada ventana de análisis $m$ y subbanda $b$, se analizan las $K$ estimaciones mediante el subespacio observable de diferencias $\mathbf{D}_c(t,f) = \mathbf{P}_{\mathbf{1}^\perp} \widehat{\mathbf{Y}}_c(t,f)$ y su relación de energía/consistencia acotada con $X_c(t,f)$, bajo regularización estricta hacia el *prior* base $\pi_k(b)$ y salvaguardas de preservación minoritaria.
2. **Derivación final invariable desde el Mix Original:**
   $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
   sin acoplar jamás $SDV$ con $SDI$ ni promediar canales L y R.

### 3.2 Caracterización de incertidumbre, redundancia y dependencia sin referencia limpia

Para un canal $c$, subbanda $b$ y ventana temporal $m$ (de $N_{m,b} = |m|\cdot|b|$ puntos tiempo-frecuencia con energía media del Mix $E_{X,c}(m,b) > E_{\text{floor}}$), sea $\mathbf{y}_{c}(t,f) \in \mathbb{R}^K$ (en Vía B `mask_stft`) o $\in \mathbb{C}^K$ (en `complex_stft`) el vector de las $K$ estimaciones individuales en $(t,f)$:

1. **Matriz empírica de covarianza de diferencias pareadas:**
   Sea $\bar{y}_c(t,f) = \frac{1}{K}\sum_{k=1}^K y_{k,c}(t,f)$ y $\mathbf{d}_c(t,f) = \mathbf{y}_c(t,f) - \bar{y}_c(t,f)\mathbf{1}$. La matriz observable en la ventana $(m,b)$ es:
   $$\widehat{\mathbf{\Omega}}_c(m,b) = \frac{1}{N_{m,b}} \sum_{(t,f) \in (m,b)} \operatorname{Re}\!\big(\mathbf{d}_c(t,f)\,\mathbf{d}_c(t,f)^H\big) \in \mathbb{R}^{K \times K}$$
   *(Nota: $\widehat{\mathbf{\Omega}}_c$ es simétrica semidefinida positiva pero **estructuralmente singular**, pues $\widehat{\mathbf{\Omega}}_c \mathbf{1} = \mathbf{0}$).*

2. **Matriz de covarianza de discrepancias regularizada (invertible para ponderación de redundancia):**
   Añadiendo la diagonal de varianzas marginales respecto al centroide (o encogiendo hacia el objetivo diagonal bien condicionado $F_c(m,b) = \bar{v}_c(m,b)\, I_K$, donde $\bar{v}_c = \frac{1}{K}\operatorname{tr}(\widehat{\mathbf{\Omega}}_c)$ y piso $\sigma_{\min}^2 > 0$):
   $$\widehat{\mathbf{\Omega}}_{\text{reg}, c}(m,b) = (1 - \delta_{\text{lw}}) \, \widehat{\mathbf{\Omega}}_c(m,b) + \delta_{\text{lw}} \, \max(\bar{v}_c(m,b),\ \sigma_{\min}^2) \, I_K + \sigma_{\min}^2 I_K$$
   con intensidad de encogimiento $\delta_{\text{lw}} \in (0, 1]$ (calculable por Ledoit-Wolf sobre las muestras centradas o fijada explícitamente como hiperparámetro calibrable). Esta matriz es **estrictamente definida positiva** en todo $(m,b)$.

3. **Caracterización espectral de la discrepancia centrada ($\text{ESS}_{\text{diff}}$) — Derivación, rango exacto y límites [H4-01]:**
   A partir de $\widehat{\mathbf{\Omega}}_c(m,b)$, siempre que ningún modelo tenga varianza centrada degenerada ($\min_k \widehat{\Omega}_{kk,c}(m,b) > \sigma_{\text{deg}}^2$), se define la matriz de correlaciones de las diferencias centradas:
   $$\widehat{\rho}_{kj, c}^{\text{diff}}(m,b) = \frac{\widehat{\Omega}_{kj,c}(m,b)}{\sqrt{\widehat{\Omega}_{kk,c}(m,b)\,\widehat{\Omega}_{jj,c}(m,b)}} \in [-1, 1], \qquad \widehat{\mathbf{R}}_c^{\text{diff}}(m,b) = \big[\widehat{\rho}_{kj, c}^{\text{diff}}(m,b)\big]_{k,j=1}^K$$
   *(Nota de caso degenerado: si todos los modelos son idénticos en $(m,b)$, i.e. $\widehat{\mathbf{\Omega}}_c(m,b) = \mathbf{0}$, no existe discrepancia observable —consenso idéntico— y el indicador no se evalúa como diversidad $K-1$, sino como `zero_discrepancy_consensus` con $\text{ESS}_{\text{diff}} = 0$).*
   Con los autovalores $\{\mu_r\}_{r=1}^K$ de $\widehat{\mathbf{R}}_c^{\text{diff}}(m,b)$ ($\mu_r \ge 0$), la razón de participación espectral sobre diferencias centradas es:
   $$\text{ESS}_{\text{diff}}(m,b) = \frac{\big(\sum_{r=1}^K \mu_r\big)^2}{\sum_{r=1}^K \mu_r^2}$$
   **Derivación algebraica exacta de sus límites reales ($[1, K-1]$, nunca $K$):**
   - Por construcción, $\mathbf{d}_c = \mathbf{P}_{\mathbf{1}^\perp}\mathbf{e}_c$ implica $\widehat{\mathbf{\Omega}}_c \mathbf{1} = \mathbf{0}$. Sea $D = \operatorname{diag}(\widehat{\Omega}_{11,c}^{1/2},\dots,\widehat{\Omega}_{KK,c}^{1/2})$; entonces $\widehat{\mathbf{R}}_c^{\text{diff}} = D^{-1}\widehat{\mathbf{\Omega}}_c D^{-1}$ verifica $\widehat{\mathbf{R}}_c^{\text{diff}}(D\mathbf{1}) = \mathbf{0}$, por lo que **al menos un autovalor es exactamente $\mu_K = 0$** y $\operatorname{rank}(\widehat{\mathbf{R}}_c^{\text{diff}}) \le K - 1$. Aplicando la desigualdad de Cauchy-Schwarz sobre los a lo sumo $K-1$ autovalores no nulos y usando $\sum_{r=1}^K \mu_r = \operatorname{tr}(\widehat{\mathbf{R}}_c^{\text{diff}}) = K$, se obtiene estrictamente:
     $$1 \le \text{ESS}_{\text{diff}}(m,b) \le K - 1 \qquad (\text{para todo } K \ge 2 \text{ con } \widehat{\mathbf{\Omega}}_c \neq \mathbf{0})$$
   - **Verificación en el caso de errores independientes e igual varianza ($\Sigma_e = \sigma^2 I_K$):** La matriz poblacional de diferencias centradas es $\mathbf{\Omega}_c = \mathbf{P}_{\mathbf{1}^\perp}(\sigma^2 I_K)\mathbf{P}_{\mathbf{1}^\perp} = \sigma^2\big(I_K - \frac{1}{K}\mathbf{1}\mathbf{1}^T\big)$, con diagonal $\Omega_{kk} = \sigma^2\frac{K-1}{K}$ y fuera de diagonal $\Omega_{kj} = -\frac{\sigma^2}{K}$. Al normalizar a correlaciones resulta:
     $$\mathbf{R}^{\text{diff}} = \frac{K}{K-1}\left(I_K - \frac{1}{K}\mathbf{1}\mathbf{1}^T\right) \implies R_{kk}^{\text{diff}} = 1, \quad R_{kj}^{\text{diff}} = -\frac{1}{K-1} \quad (k \neq j)$$
     Sus autovalores exactos son $\mu_1 = \dots = \mu_{K-1} = \frac{K}{K-1}$ (multiplicidad $K-1$) y $\mu_K = 0$. En consecuencia, $\sum_{r=1}^K \mu_r = K$ y $\sum_{r=1}^K \mu_r^2 = (K-1)\left(\frac{K}{K-1}\right)^2 = \frac{K^2}{K-1}$, obteniéndose:
     $$\text{ESS}_{\text{diff}} = \frac{K^2}{K^2/(K-1)} = K - 1$$
     *(Por ejemplo, para $K=2$, $\mathbf{R}^{\text{diff}} = \begin{psmallmatrix} 1 & -1 \\ -1 & 1 \end{psmallmatrix}$ tiene autovalores $2$ y $0$, dando $\text{ESS}_{\text{diff}} = 1$, nunca $2$; para $K=3$, da $\text{ESS}_{\text{diff}} = 2$, nunca $3$).*
   - **Distinción conceptual obligatoria (sin confundir magnitudes):**
     1. **Cantidad de modelos disponibles ($K$):** número total de estimaciones acreditadas en la rama.
     2. **Dimensión observable de discrepancia ($K-1$):** máximo de grados de libertad observables en $\mathbf{1}^\perp$ sin señal de referencia limpia.
     3. **Diversidad efectiva observable de discrepancia ($\text{ESS}_{\text{diff}} \in [1, K-1]$):** número efectivo de modos ortogonales de *desacuerdo relativo* dentro de $\mathbf{1}^\perp$. Si $K-1$ modelos son casi copias entre sí y $1$ difiere, $\operatorname{rank}(\widehat{\mathbf{\Omega}}_c) \approx 1 \implies \text{ESS}_{\text{diff}} \approx 1$.
   - **Por qué $\text{ESS}_{\text{diff}}$ NO mide independencia real de los errores respecto a una referencia limpia:** Si $\Sigma_e = \sigma^2 I_K + c\,\mathbf{1}\mathbf{1}^T$ (errores correlacionados mediante un componente común compartido $c > 0$), se cumple $\mathbf{P}_{\mathbf{1}^\perp}(\sigma^2 I_K + c\,\mathbf{1}\mathbf{1}^T)\mathbf{P}_{\mathbf{1}^\perp} = \sigma^2 \mathbf{P}_{\mathbf{1}^\perp}$, produciendo exactamente el **mismo** $\text{ESS}_{\text{diff}} = K-1$ que cuando los errores son independientes. Únicamente en **Submodo Calibrado ($\mathcal{D}_{\text{cal}}$)** con $\widehat{\Sigma}_e$ medida contra stems limpios puede definirse un $\text{ESS}_{\text{err}} \in [1, K]$ sobre $\widehat{\mathbf{R}}_e$.

4. **Mapa diagnóstico de desacuerdo empírico entre modelos ($\hat{u}_c^{\text{dis}}(t,b)$):**
   $$\hat{u}_c^{\text{dis}}(t,b) = \frac{\frac{1}{K} \sum_{k=1}^K \frac{1}{|b|} \sum_{f\in b} |y_{k,c}(t,f) - \bar{y}_c(t,f)|^2}{\frac{1}{K} \sum_{k=1}^K \frac{1}{|b|} \sum_{f\in b} |y_{k,c}(t,f) - \bar{y}_c(t,f)|^2 + \tau_{\text{unc}}} \in [0, 1)$$
   *(Mide exclusivamente desacuerdo empírico inter-modelo, no varianza posterior Bayesiana calibrada ni calidad perceptual; $\tau_{\text{unc}} > 0$, $\sigma_{\text{deg}}^2$ y $\sigma_{\min}^2$ pendientes de calibración).*

---

### 3.3 Formulación matemática de los métodos estadísticos y probabilísticos candidatos

#### Método 1 — Combinación Lineal Óptima Regularizada por Covarianza (*Shrinkage GLS + Simplex*)
Busca los pesos que minimizan la varianza cuadrática esperada respetando el dominio físico convexo:

- **Variante 1A (Submodo Calibrado sobre $\mathcal{D}_{\text{cal}}$, $\widehat{\Sigma}_e(b)$ disponible):**
  Se aplica encogimiento de Ledoit-Wolf (2004) a la matriz de covarianza de errores $\widehat{\Sigma}_{e,\text{shrunk}}(b) = (1-\delta_{\text{lw}})\widehat{\Sigma}_e(b) + \delta_{\text{lw}}\,\bar{\sigma}_e^2(b)\, I_K + \sigma_{\min}^2 I_K$ y se resuelve el problema cuadrático convexo estricto:
  $$\mathbf{w}_c^*(b) = \arg\min_{\mathbf{w} \in \Delta_K} \Big[ \mathbf{w}^T \widehat{\Sigma}_{e,\text{shrunk}}(b) \, \mathbf{w} + \gamma_{\text{prior}} \, \|\mathbf{w} - \boldsymbol{\pi}(b)\|_2^2 \Big]$$
  sujeto a $w_k(b) \ge w_{\min}$ y $\sum_{k=1}^K w_k(b) = 1$ (donde $w_{\min} \in [0, 1/K]$ es un piso mínimo anti-descarte y $\gamma_{\text{prior}} \ge 0$ regula el encogimiento hacia $\boldsymbol{\pi}(b)$ de Investigación 1).
  - *Propiedad en ausencia de restricción activa ($w_k > w_{\min}$):* cuando $\gamma_{\text{prior}} = 0$, la solución sin restricción de signo recupera exactamente el estimador de Bates-Granger (1969) regularizado $\big(\widehat{\Sigma}_{e,\text{shrunk}}^{-1}\mathbf{1}\big) / \big(\mathbf{1}^T \widehat{\Sigma}_{e,\text{shrunk}}^{-1}\mathbf{1}\big)$; imponer $\mathbf{w} \in \Delta_K$ evita pesos negativos que invertirían fase o sacarían la máscara de $[0,1]$.
- **Variante 1B (Submodo Ciego — Ponderación Anti-Redundancia sobre $\widehat{\mathbf{\Omega}}_{\text{reg},c}$):**
  Sin referencia limpia, no se debe interpretar la diagonal de $\widehat{\mathbf{\Omega}}_c$ como varianza de error puro (pues castigaría al modelo minoritario). En su lugar, puede aislarse **únicamente la estructura de correlación de redundancia** normalizando $\widehat{\mathbf{\Omega}}_{\text{reg},c}(m,b)$ a su matriz de correlación regularizada $\widehat{\mathbf{R}}_{\text{reg},c}(m,b)$ (con diagonal igual a $1$, tratando a priori a todos los modelos con igual varianza nominal pero descontando copias correlacionadas):
  $$\mathbf{w}_c^*(m,b) = \arg\min_{\mathbf{w} \in \Delta_K} \Big[ \mathbf{w}^T \widehat{\mathbf{R}}_{\text{reg},c}(m,b) \, \mathbf{w} + \gamma_{\text{prior}} \, \|\mathbf{w} - \boldsymbol{\pi}(b)\|_2^2 \Big], \qquad w_k \ge w_{\min}$$
  - *Propiedad matemática verificable:* Si $K-1$ modelos son casi idénticos ($\hat{\rho}_{jm} \to 1$) y $1$ modelo es distinto ($\hat{\rho}_{jk} \approx 0$), esta formulación **divide el voto del bloque redundante en lugar de penalizar la varianza del disidente**, protegiendo activamente la diversidad arquitectónica.

#### Método 2 — Fusión Bayesiana (con *Prior* Externo), Regularización por Encogimiento hacia $\boldsymbol{\pi}(b)$ y *Predictive Stacking* [H4-02, H4-05]

1. **Distinción probabilística obligatoria frente a la reutilización de $\mathbf{y}_c(t,f)$ [H4-02]:**
   En inferencia Bayesiana conjugada estándar, el *prior* $p(\theta_{c}(t,f)) = \mathcal{N}(\mu_{0,c}^{\text{ext}}, \sigma_0^2)$ debe ser **independiente de la observación puntual $\mathbf{y}_c(t,f)$** incorporada en la verosimilitud $\mathbf{y}_c \mid \theta_c \sim \mathcal{N}(\theta_c\mathbf{1}, \Sigma_{\text{mod},c})$. Si se tomase $\mu_{0,c} = \boldsymbol{\pi}(b)^T \mathbf{y}_c(t,f)$ como media *prior* sobre ese mismo $\mathbf{y}_c(t,f)$:
   - Se incurre en **reutilización circular de datos (*double-counting*)**, pues $\mu_{0,c}$ y el estimador de verosimilitud comparten exactamente el mismo ruido aleatorio $\mathbf{e}_c(t,f)$.
   - En consecuencia, la fórmula conjugada ingenua $\sigma_{\text{post}}^2 = (\sigma_0^{-2} + \mathbf{1}^T\Sigma_{\text{mod}}^{-1}\mathbf{1})^{-1}$ **no representa la varianza posterior real** del estimador resultante $\mathbf{w}_{\text{reg}}^T\mathbf{y}_c$: por ejemplo, si $\sigma_0^2 \to 0$, $\sigma_{\text{post}}^2 \to 0$, mientras que la varianza real del error de estimación converge a $\boldsymbol{\pi}^T \Sigma_e \boldsymbol{\pi} > 0$, produciendo falsa sobreconfianza.
   Para evitar atribuciones Bayesianas inválidas sin introducir información de referencia inexistente en modo ciego, se separan explícitamente dos formulaciones:
   - **Variante 2A — Actualización Bayesiana conjugada con *prior* externo independiente (sin reutilizar $\mathbf{y}_c(t,f)$):** Aplicable únicamente cuando $(\mu_{0,c}^{\text{ext}}, \sigma_0^2(b))$ proviene de fuentes disjuntas respecto a $\mathbf{y}_c(t,f)$ (por ejemplo, en Vía B un *prior* neutro o calibrado *offline* sobre $\mathcal{D}_{\text{cal}}$ en Submodo Calibrado, o un procedimiento **Empírico-Bayesiano** estimado sobre ventanas/conjuntos disjuntos, advirtiendo según Morris, 1983 y Efron, 2010 que la varianza posterior ingenua sigue subestimando la incertidumbre al tratar los hiperparámetros estimados como fijos):
     $$\sigma_{\text{post}, c}^{-2}(m,b) = \sigma_0^{-2}(b) + \mathbf{1}^T \Sigma_{\text{mod}, c}^{-1}(m,b) \mathbf{1}, \qquad \hat{\theta}_{\text{post}, c}(t,f) = \sigma_{\text{post}, c}^2 \Big( \sigma_0^{-2}(b)\,\mu_{0,c}^{\text{ext}} + \mathbf{1}^T \Sigma_{\text{mod}, c}^{-1} \mathbf{y}_c(t,f) \Big)$$
     En **Submodo Ciego** no se asume disponible una señal de referencia externa $S_c$ para fijar $\mu_{0,c}^{\text{ext}}$.
   - **Variante 2B — Regularización cuadrática (encogimiento lineal) hacia el consenso base $\boldsymbol{\pi}(b)$ de Investigación 1 [H4-02, H4-06, H4-07]:** Cuando se desea anclar la solución hacia $\mu_{\text{ref},c}(t,f) = \boldsymbol{\pi}(b)^T \mathbf{y}_c(t,f)$ empleando el mismo vector $\mathbf{y}_c(t,f)$, la operación **se formula y documenta como regularización determinista**, **no** como actualización Bayesiana ni con $\sigma_{\text{post}}^2$ conjugada:
     - **Demostración de igualdad del minimizador inducido (sin afirmar igualdad puntual de valores objetivo) [H4-07]:** Dada $\Sigma_{\text{mod},c}(m,b) \in \mathbb{R}^{K\times K}$ simétrica definida positiva ($\Sigma_{\text{mod},c} \succ 0$), $\boldsymbol{\pi}(b) \in \Delta_K$ con $\pi_k(b) \ge w_{\min}$, e hiperparámetro calibrable $\lambda_{\text{reg}}(b) \ge 0$, defínase:
       $$q_c = \mathbf{1}^T \Sigma_{\text{mod}, c}^{-1}(m,b)\mathbf{1} > 0$$
       1. *Minimización del objetivo escalar $f(\theta)$:* Para $\theta \in \mathbb{C}$ (o $\mathbb{R}$ en `mask_stft`), considérese:
          $$f(\theta) = (\mathbf{y}_c(t,f) - \theta\mathbf{1})^H \Sigma_{\text{mod}, c}^{-1}(m,b) (\mathbf{y}_c(t,f) - \theta\mathbf{1}) + \lambda_{\text{reg}}(b)\,\big|\theta - \boldsymbol{\pi}(b)^T \mathbf{y}_c(t,f)\big|^2$$
          Anulando $\frac{\partial f}{\partial \theta^*} = 0$, se obtiene $-\mathbf{1}^T\Sigma_{\text{mod},c}^{-1}\mathbf{y}_c + q_c\,\theta^* + \lambda_{\text{reg}}(b)\big(\theta^* - \boldsymbol{\pi}(b)^T\mathbf{y}_c\big) = 0$, luego:
          $$\theta^* = \frac{\mathbf{1}^T \Sigma_{\text{mod}, c}^{-1}(m,b)\mathbf{y}_c(t,f) + \lambda_{\text{reg}}(b)\,\boldsymbol{\pi}(b)^T\mathbf{y}_c(t,f)}{q_c + \lambda_{\text{reg}}(b)}$$
          Con $\beta_c = \frac{\lambda_{\text{reg}}(b)}{\lambda_{\text{reg}}(b) + q_c} \in [0, 1)$, el vector de pesos inducido en $\theta^* = (\mathbf{w}_f^*)^T \mathbf{y}_c(t,f)$ es exactamente:
          $$\mathbf{w}_f^* = (1 - \beta_c)\,\frac{\Sigma_{\text{mod}, c}^{-1}(m,b)\mathbf{1}}{q_c} + \beta_c\,\boldsymbol{\pi}(b) = (1 - \beta_c)\,\mathbf{w}_{\text{GLS},c}^{\text{unc}}(m,b) + \beta_c\,\boldsymbol{\pi}(b)$$
          donde $\mathbf{w}_{\text{GLS},c}^{\text{unc}}(m,b) = \frac{\Sigma_{\text{mod},c}^{-1}(m,b)\mathbf{1}}{q_c}$ es la solución GLS sin restricciones de desigualdad (que admite componentes negativos).
       2. *Minimización de $J(\mathbf{w})$ bajo $\mathbf{1}^T\mathbf{w} = 1$:* Considérese el objetivo cuadrático sobre pesos $\mathbf{w} \in \mathbb{R}^K$:
          $$\min_{\mathbf{w} \in \mathbb{R}^K : \mathbf{1}^T\mathbf{w}=1} J(\mathbf{w}), \qquad J(\mathbf{w}) = \mathbf{w}^T \Sigma_{\text{mod}, c}(m,b)\,\mathbf{w} + \frac{\lambda_{\text{reg}}(b)}{q_c} \, (\mathbf{w} - \boldsymbol{\pi}(b))^T \Sigma_{\text{mod}, c}(m,b)(\mathbf{w} - \boldsymbol{\pi}(b))$$
          Formando el Lagrangiano $\mathcal{L}(\mathbf{w}, \nu) = J(\mathbf{w}) - 2\nu(\mathbf{1}^T\mathbf{w} - 1)$ y denotando $\alpha_c = \lambda_{\text{reg}}(b)/q_c$, la condición de estacionariedad $\nabla_{\mathbf{w}}\mathcal{L} = \mathbf{0}$ da $(1+\alpha_c)\Sigma_{\text{mod},c}\mathbf{w} = \alpha_c\Sigma_{\text{mod},c}\boldsymbol{\pi}(b) + \nu\mathbf{1}$, esto es:
          $$\mathbf{w}_J^* = \frac{\alpha_c}{1+\alpha_c}\boldsymbol{\pi}(b) + \frac{\nu}{1+\alpha_c}\Sigma_{\text{mod},c}^{-1}\mathbf{1}$$
          Imponiendo $\mathbf{1}^T\mathbf{w}_J^* = 1$ (usando $\mathbf{1}^T\boldsymbol{\pi}(b) = 1$ y $\mathbf{1}^T\Sigma_{\text{mod},c}^{-1}\mathbf{1} = q_c$) se obtiene $\frac{\nu}{1+\alpha_c} = \frac{1}{(1+\alpha_c)q_c}$; dado que $\frac{\alpha_c}{1+\alpha_c} = \frac{\lambda_{\text{reg}}(b)}{\lambda_{\text{reg}}(b) + q_c} = \beta_c$ y $\frac{1}{1+\alpha_c} = 1 - \beta_c$, resulta el **mismo minimizador no restringido**:
          $$\mathbf{w}_{\text{reg},c}^{\text{unc}}(m,b) = \mathbf{w}_J^* = (1 - \beta_c)\,\frac{\Sigma_{\text{mod}, c}^{-1}(m,b)\mathbf{1}}{q_c} + \beta_c\,\boldsymbol{\pi}(b) = \mathbf{w}_f^*$$
       3. *Distinción obligatoria entre minimizador y valor objetivo:* Lo demostrado es exclusivamente la **igualdad del minimizador inducido** ($\mathbf{w}_J^* = \mathbf{w}_f^*$ en el problema sin restricciones de desigualdad), **no** la igualdad de los valores numéricos de ambas funciones objetivo ($f(\mathbf{w}^T\mathbf{y}_c)$ depende de la muestra puntual $\mathbf{y}_c(t,f)$ y en general $f(\mathbf{w}^T\mathbf{y}_c) \neq J(\mathbf{w})$).
     - **Condición KKT exacta sobre $\mathbf{w}_{\text{reg},c}^{\text{unc}}$ frente al simplex $\Delta_{K,w_{\min}}$ [H4-07]:** Al imponer no negatividad y piso anti-descarte, el conjunto factible es $\Delta_{K,w_{\min}} = \{\mathbf{w}\in\mathbb{R}^K : \mathbf{1}^T\mathbf{w}=1,\ w_k \ge w_{\min}\}$ ($w_{\min} \in [0, 1/K]$, con $\pi_k(b) \ge w_{\min}$). Por convexidad estricta de $J(\mathbf{w})$, la factibilidad y la activación de restricciones KKT deben comprobarse sobre el **minimizador regularizado no restringido** $\mathbf{w}_{\text{reg},c}^{\text{unc}} = (1-\beta_c)\mathbf{w}_{\text{GLS},c}^{\text{unc}} + \beta_c\boldsymbol{\pi}(b)$:
       - Si todas las componentes cumplen $w_{\text{reg},k}^{\text{unc}} \ge w_{\min}$ para todo $k$, entonces $\mathbf{w}_{\text{reg},c}^{\text{unc}} \in \Delta_{K,w_{\min}}$ es factible y **resuelve también el problema restringido** (multiplicadores KKT de desigualdad nulos $\mu_k = 0$), **incluso si $\mathbf{w}_{\text{GLS},c}^{\text{unc}}$ por sí solo presentaba alguna componente inferior a $w_{\min}$**; que $\mathbf{w}_{\text{GLS},c}^{\text{unc}}$ incumpla una cota no basta por sí solo para concluir que las restricciones quedan activas tras el encogimiento hacia $\boldsymbol{\pi}(b)$.
       - Si $\mathbf{w}_{\text{reg},c}^{\text{unc}}$ incumple alguna cota ($w_{\text{reg},k}^{\text{unc}} < w_{\min}$ para algún $k$), el minimizador no restringido no es factible y debe resolverse directamente el problema cuadrático restringido $\min_{\mathbf{w}\in\Delta_{K,w_{\min}}} J(\mathbf{w})$ mediante sus condiciones KKT (activando multiplicadores $\mu_k \ge 0$ sobre las cotas saturadas).
     - **Advertencia sobre interpolación operativa proyectada vs. óptimo restringido:** Si operativamente se adopta la interpolación factible obtenida proyectando GLS a $\Delta_{K,w_{\min}}$ e interpolando hacia $\boldsymbol{\pi}(b)$:
       $$\mathbf{w}_{\text{shrink},c}(m,b) = (1 - \beta_c)\,\mathbf{w}_{\text{base},c}^{\text{proj}}(m,b) + \beta_c\,\boldsymbol{\pi}(b), \qquad \hat{\theta}_{\text{shrink}, c}(t,f) = \mathbf{w}_{\text{shrink},c}(m,b)^T \mathbf{y}_c(t,f)$$
       (con $\mathbf{w}_{\text{base},c}^{\text{proj}} \in \Delta_{K,w_{\min}}$), dicha interpolación garantiza factibilidad convexa en $\Delta_{K,w_{\min}}$, **pero NO garantiza coincidir con el minimizador óptimo de $J(\mathbf{w})$ bajo cotas activas** (ni equivale a una solución cerrada exacta del problema restringido cuando $\mathbf{w}_{\text{GLS},c}^{\text{unc}} \notin \Delta_{K,w_{\min}}$). Para obtener el óptimo restringido exacto debe resolverse directamente el problema cuadrático $\min_{\mathbf{w}\in\Delta_{K,w_{\min}}} J(\mathbf{w})$.
     - **Distinción entre modos y calibración pendiente:** En **Submodo Calibrado**, $\Sigma_{\text{mod},c} = \widehat{\Sigma}_{e,\text{shrunk}}(b)$ estimada en $\mathcal{D}_{\text{cal}}$; en **Submodo Ciego**, $\Sigma_{\text{mod},c} = \widehat{\mathbf{R}}_{\text{reg},c}(m,b)$ es una matriz regularizada de desacuerdo/anti-redundancia (no una covarianza de errores verdaderos respecto a $S_c$), por lo que $q_c = \mathbf{1}^T\widehat{\mathbf{R}}_{\text{reg},c}^{-1}\mathbf{1}$ actúa como escala adimensional de anti-redundancia y $\lambda_{\text{reg}}(b)$ permanece pendiente de calibración experimental.

2. **BMA vs. *Bayesian Predictive Stacking* en entornos $\mathcal{M}$-abiertos (Submodo Calibrado $\mathcal{D}_{\text{cal}}$) [H4-05]:**
   - **Condiciones de concentración posterior en BMA:** El *Bayesian Model Averaging* (Hoeting et al., 1999) asigna pesos $p(M_k \mid \mathcal{D}) \propto p(\mathcal{D} \mid M_k)p(M_k)$ interpretables como la probabilidad posterior de que $M_k$ sea el modelo generador verdadero. En entornos $\mathcal{M}$-abiertos (ningún modelo coincide exactamente con el proceso generador musical $p^*$), cuando el tamaño muestral crece ($N \to \infty$) bajo verosimilitudes estándar dominadas por la divergencia de Kullback-Leibler y existe un único modelo estrictamente más cercano en KL, el posterior de BMA tiende a **concentrarse asintóticamente** en ese modelo, operando en el límite como **selección discreta de modelo** más que como combinación diversa (Clyde & Iversen, 2013; Yao et al., 2018). Sin embargo, esta concentración **no es universal en todo régimen**: en muestras finitas, ante modelos casi equivalentes o empatados en KL, con *priors* informativos sobre complejidad o verosimilitudes templadas, BMA puede mantener pesos repartidos.
   - **Diferencia con *Predictive Stacking*:** El apilamiento predictivo (Yao et al., 2018) no busca la probabilidad de que un modelo sea verdadero, sino los pesos de **combinación predictiva** $\mathbf{w} \in \Delta_K$ que optimizan directamente la mezcla de distribuciones predictivas fuera de muestra sobre $\mathcal{D}_{\text{cal}}$ (v.g. validación cruzada por canciones / *PSIS-LOO* bajo *log-score* propio):
     $$\max_{\mathbf{w} \in \Delta_K} \frac{1}{|\mathcal{D}_{\text{cal}}|} \sum_{i \in \mathcal{D}_{\text{cal}}} \log \left( \sum_{k=1}^K w_k(b) \, p_k\big(s_i \mid x_i, \mathcal{D}_{\text{cal}, -i}\big) \right)$$
   - **Límites explícitos para SDV-SDI:** *Stacking* depende críticamente de la calidad y representatividad de $\mathcal{D}_{\text{cal}}$ (particionada por canciones completas para evitar fuga) y de la regla de puntuación elegida; optimizar un *log-score* predictivo **no garantiza superioridad auditiva o perceptual** frente a BMA ni frente a pesos uniformes, por lo que únicamente se estudia como candidato *offline* para calibrar $\boldsymbol{\pi}(b)$ sujeto a verificación auditiva.

#### Método 3 — EM de Verosimilitud Compuesta Acotada vs. Estimación Iterativa Regularizada [H4-03]

Se distinguen dos formulaciones explícitas para evitar atribuir el nombre "EM" a actualizaciones heurísticas que no maximizan una función objetivo EM coherente:

##### Submétodo 3A — EM formal de verosimilitud compuesta ponderada y varianza acotada (`composite_em_bounded`, $K \ge 3$)
- **Modelo generativo y variables latentes:** En la ventana-subbanda $(m,b)$ de $N_{m,b}$ puntos $i = (t,f)$, sea $\{S_{c,i}\}_{i=1}^{N_{m,b}}$ el conjunto de variables latentes reales (Vía B o componente real proyectada por canal/fase en `complex_stft` bajo pesos reales; en complejos $Z \in \mathbb{C}$ se duplica el factor $1/2 \to 1$ de la normal circular compleja manteniendo la misma estructura). Para evitar que copias redundantes dominen la verosimilitud, se fijan **antes de iterar** pesos de observación compuestos $a_k = \big(1 + \sum_{j \neq k} \max(0, \hat{\rho}_{kj}^{\text{diff}})\big)^{-1} \in (0, 1]$ derivados de $\widehat{\mathbf{\Omega}}_{\text{reg},c}(m,b)$, definiendo la **log-verosimilitud compuesta (*power-likelihood*)** de parámetros $\boldsymbol{\sigma}_c^2 = (\sigma_{1,c}^2, \dots, \sigma_{K,c}^2)$:
  $$\mathcal{L}_{\text{comp}}(\mathbf{S}_c, \boldsymbol{\sigma}_c^2) = \sum_{i=1}^{N_{m,b}} \sum_{k=1}^K a_k \log \mathcal{N}\!\big(y_{k,c,i} \mid S_{c,i},\ \sigma_{k,c}^2\big)$$
  con *prior* sobre el latente $S_{c,i} \sim \mathcal{N}(m_{0,i}, \tau_0^2)$ (externo a $\mathbf{y}_c$, o límite impropio plano $\tau_0^{-2} \to 0$ en inferencia ciega) y *priors* independientes conjugados $\sigma_{k,c}^2 \sim \operatorname{Inv-Gamma}(\alpha_0, \beta_0)$ ($\alpha_0, \beta_0 > 0$) restringidos al intervalo compacto $\sigma_{k,c}^2 \in [\sigma_{\min}^2, \sigma_{\max}^2]$ ($0 < \sigma_{\min}^2 < \sigma_{\max}^2 < \infty$).
- **E-step (distribución posterior completa de $S_{c,i}$, incluyendo varianza $v_i^{(r)}$):**
  Fijado $\boldsymbol{\sigma}_c^{2\,(r-1)}$, la posterior compuesta $q^{(r)}(S_{c,i}) = \mathcal{N}\big(\hat{\mu}_i^{(r)}, v_i^{(r)}\big)$ viene dada exactamente por:
  $$v_i^{(r)} = \left(\tau_0^{-2} + \sum_{k=1}^K \frac{a_k}{\sigma_{k,c}^{2\,(r-1)}}\right)^{-1}, \qquad \hat{\mu}_i^{(r)} = v_i^{(r)}\!\left(\tau_0^{-2} m_{0,i} + \sum_{k=1}^K \frac{a_k}{\sigma_{k,c}^{2\,(r-1)}} y_{k,c,i}\right)$$
  En el límite ciego $\tau_0^{-2} \to 0$, los pesos normalizados son $w_k^{(r)} = \frac{a_k / \sigma_{k,c}^{2\,(r-1)}}{\sum_{j=1}^K a_j / \sigma_{j,c}^{2\,(r-1)}}$. Porque $\sigma_{k,c}^2 \in [\sigma_{\min}^2, \sigma_{\max}^2]$, todo modelo acreditado conserva automáticamente el piso de peso positivo:
  $$w_k^{(r)} \ge \frac{a_k / \sigma_{\max}^2}{\sum_{j=1}^K a_j / \sigma_{\min}^2} > 0$$
  **compatible con la propia función objetivo**, sin mezclas *post-hoc* con $\boldsymbol{\pi}(b)$.
- **M-step (verificación exacta de conjugación Gamma-Inversa con término $v_i^{(r)}$):**
  Sustituyendo $\mathbb{E}_{q^{(r)}}[(y_{k,c,i} - S_{c,i})^2] = |y_{k,c,i} - \hat{\mu}_i^{(r)}|^2 + v_i^{(r)}$ en $Q(\boldsymbol{\sigma}_c^2 \mid \boldsymbol{\sigma}_c^{2\,(r-1)}) + \sum_k \log p(\sigma_{k,c}^2)$ (con $p(\sigma_k^2) \propto (\sigma_k^2)^{-(\alpha_0+1)}\exp(-\beta_0/\sigma_k^2)$):
  $$Q_k(\sigma_{k,c}^2) = -\left(\frac{a_k N_{m,b}}{2} + \alpha_0 + 1\right)\log \sigma_{k,c}^2 - \frac{\beta_0 + \frac{a_k}{2}\sum_{i=1}^{N_{m,b}}\big(|y_{k,c,i} - \hat{\mu}_i^{(r)}|^2 + v_i^{(r)}\big)}{\sigma_{k,c}^2}$$
  La derivada respecto a $\sigma_{k,c}^2$ es unimodal (convexa en $1/\sigma_{k,c}^2$), por lo que el máximo exacto restringido a $[\sigma_{\min}^2, \sigma_{\max}^2]$ es:
  $$\hat{\sigma}_{k,c}^{2\,\text{unc},(r)} = \frac{2\beta_0 + a_k \sum_{i=1}^{N_{m,b}}\big(|y_{k,c,i} - \hat{\mu}_i^{(r)}|^2 + v_i^{(r)}\big)}{a_k N_{m,b} + 2(\alpha_0 + 1)}, \qquad \sigma_{k,c}^{2\,(r)} = \operatorname{clip}\!\big(\hat{\sigma}_{k,c}^{2\,\text{unc},(r)},\ \sigma_{\min}^2,\ \sigma_{\max}^2\big)$$
  *(Nótese la diferencia esencial frente a formulaciones heurísticas: aparece la varianza posterior $v_i^{(r)} > 0$ del E-step y el peso muestral acumulado $a_k N_{m,b}$ en lugar de normalizar arbitrariamente por $N_{m,b}$).*
- **Alcance y límites reales de Submétodo 3A:** Bajo $a_k$ fijos, el algoritmo incrementa localmente la log-verosimilitud posterior *compuesta* acotada (análoga a Dempster et al., 1977 sobre la función compuesta regularizada), pero **no garantiza convergencia al óptimo global** ni equivale a verosimilitud conjunta exacta cuando existen correlaciones residuales; además, en el límite ciego $\tau_0^{-2} = 0$, la verosimilitud compuesta es invariante ante desplazamientos comunes de todos los modelos, por lo que no identifica sesgo compartido ni protege al modelo minoritario si $K-1$ modelos diversos entre sí omiten el mismo detalle musical.

##### Submétodo 3B — Estimación iterativa regularizada hacia $\boldsymbol{\pi}(b)$ (`regularized_iterative_reweighting`, NO es EM)
- Si por seguridad operativa se desea mezclar los pesos en cada iteración con el consenso base de Investigación 1 mediante $\tilde{w}_k^{(r)} = (1-\eta_{\text{floor}})w_k^{(r)} + \eta_{\text{floor}}\pi_k(b)$ (o actualizar varianzas sin el término $v_i^{(r)}$ sobre residuos puntuales), esa mezcla **deja de corresponder al posterior $q(S_i)$ de la verosimilitud declarada**.
- En consecuencia, **no constituye un algoritmo EM formal** ni hereda garantías de ascenso monótono de verosimilitud o convergencia de Dempster et al. (1977). Se documenta y parametriza explícitamente como **estimación iterativa regularizada con piso híbrido** (heurística de consenso ponderado inspirada en CRH / Li et al., 2014), sujeta a un máximo fijo de iteraciones $R_{\max}$ y fallback determinista a $\boldsymbol{\pi}(b)$ ante no estabilización.

#### Método 4 — Descomposición de Varianza Tipo *Three-Cornered Hat* (Grubbs) Acotada (Diagnóstico en $K \ge 3$) [H4-04]
Para $K$ modelos con modelo aditivo $y_{k,c} = S_c + \varepsilon_{k,c}$, la varianza observable de la diferencia entre pares es exactamente:
$$V_{kj} = \operatorname{Var}(y_{k,c} - y_{j,c}) = \sigma_k^2 + \sigma_j^2 - 2\sigma_{kj}$$
- **Condiciones de identificabilidad en $K = 3$:** El estimador algebraico clásico cumple:
  $$\hat{\sigma}_{k, \text{3CH}}^2 = \frac{1}{2}\big(\widehat{V}_{kj} + \widehat{V}_{km} - \widehat{V}_{jm}\big), \qquad \mathbb{E}[\hat{\sigma}_{k, \text{3CH}}^2] = \sigma_k^2 + (\sigma_{jm} - \sigma_{kj} - \sigma_{km})$$
  Por tanto, 3CH identifica los componentes $\sigma_k^2$ **únicamente** bajo ausencia de correlación neta ($\sigma_{jm} - \sigma_{kj} - \sigma_{km} = 0$, típicamente errores no correlacionados $\sigma_{kj} = 0\ \forall k \neq j$), estacionariedad dentro de $(m,b)$ y muestreo suficiente. Cuando las correlaciones cruzadas $\sigma_{kj}$ son desconocidas y libres, el sistema dispone de $\binom{K}{2}$ ecuaciones observables frente a $K + \binom{K}{2}$ incógnitas $(\sigma_k^2, \sigma_{kj})$, siendo **estructuralmente subdeterminado** (Premoli & Tavella, 1993).
- **Limitaciones de NNLS para $K \ge 4$ bajo errores correlacionados:** Resolver por mínimos cuadrados no negativos:
  $$\hat{\mathbf{v}}_{\text{NNLS}} = \arg\min_{\mathbf{v} \ge \sigma_{\min}^2 \mathbf{1}} \sum_{1 \le k < j \le K} \big(\widehat{V}_{kj} - (v_k + v_j)\big)^2$$
  ajusta un modelo **sin términos cruzados** $-2\sigma_{kj}$ sobre observaciones que sí los contienen. En presencia de correlación positiva ($\sigma_{kj} > 0$, habitual entre modelos redundantes), NNLS absorbe los términos negativos $-2\sigma_{kj}$ reduciendo artificialmente los $v_k$ estimados del grupo correlacionado (llevándolos incluso hacia el piso $\sigma_{\min}^2$) e inflando la varianza aparente del modelo no correlacionado; por ello, **NNLS garantiza únicamente positividad operativa del vector, no recupera $\sigma_k^2$ reales ni resuelve la correlación**.
- **Separación estricta de estados y reformulación de *fallbacks* como salvaguardas operativas:**
  1. **Varianza negativa ($\hat{\sigma}_{k,\text{3CH}}^2 < 0$):** Resultado no físico del estimador muestral clásico. Puede originarse por correlación positiva ($\sigma_{jm} > 0$) **o** por fluctuación muestral finita cuando $\sigma_k^2$ verdadera es pequeña frente a $\sigma_j^2, \sigma_m^2$ en ventanas cortas. Activa *fallback* operativo a $\boldsymbol{\pi}(b)$ (`3ch_negative_estimate_fallback`), sin declararse prueba concluyente de correlación por sí sola.
  2. **Varianza no identificable:** Toda situación con $K = 2$ o con covarianzas inter-modelo libres desconocidas.
  3. **Varianza no negativa inferior al piso ($0 \le \hat{\sigma}_{k,\text{3CH}}^2 \le \sigma_{\min}^2$):** Un estimador legítimamente preciso con varianza real pequeña puede caer legítimamente por debajo de cualquier $\sigma_{\min}^2 > 0$ elegido. Por tanto, **no se usa $\sigma_{\min}^2$ como prueba estadística de violación de independencia**; acotar $\max(\hat{\sigma}_{k,\text{3CH}}^2, \sigma_{\min}^2)$ se define exclusivamente como **salvaguarda numérica operativa** (`3ch_floor_clamped`) para prevenir inestabilidad o divisiones por cero.
  4. **Incumplimiento de supuestos ($\sigma_{kj} \neq 0$, dependencia señal-error, no estacionariedad):** Solo puede evaluarse en calibración $\mathcal{D}_{\text{cal}}$ con referencias limpias o acotando la matriz de covarianzas completa con hipótesis adicionales. En consecuencia, Método 4 se clasifica como **herramienta diagnóstica secundaria**, no candidata preferente para ponderación directa.

#### Método 5 — Atenuación Posterior Probabilística Tipo Wiener (Exploratoria sobre `mask_stft` o `complex_stft`)
Dado un consenso puntual $\hat{\theta}_c(t,f)$ (obtenido por Método 1, 2A/2B o 3) y una medida declarada de dispersión/incertidumbre $\hat{\sigma}_{\text{unc},c}^2(t,f)$ (exclusivamente varianza posterior válida bajo *prior* externo en 2A/3A o varianza de desacuerdo calibrada/empírica entre modelos, **nunca** la $\sigma_{\text{post}}^2$ inválida procedente de reutilizar $\mathbf{y}_c$):
$$G_c^{\text{Wiener}}(t,f) = \max\!\left(G_{\min},\ \frac{|\hat{\theta}_c(t,f)|^2}{|\hat{\theta}_c(t,f)|^2 + \gamma_w \, \hat{\sigma}_{\text{unc},c}^2(t,f) + E_{\text{floor}}}\right), \qquad \widehat{Y}_c^{\text{MMSE}}(t,f) = G_c^{\text{Wiener}}(t,f) \cdot \hat{\theta}_c(t,f)$$
- **Advertencia crítica:** A diferencia de las combinaciones convexas en $\Delta_K$, $G_c^{\text{Wiener}} < 1$ **altera la energía de salida respecto a la envolvente convexa** de las entradas. Si $\hat{\sigma}_{\text{unc}}^2$ proviene de desacuerdo entre modelos en colas de reverberación vocal o sibilancias, $G_c^{\text{Wiener}}$ las atenuará como si fueran ruido de estimación, degradando naturalidad (en `branch_sdv` podría dejar pasar bleed instrumental en SDV si atenúa $\widehat{S}_{inst}$). Exige piso conservador $G_{\min}$ cercano a $1$ y evaluación auditiva separada.

### 3.4 Salvaguardas específicas para estimaciones minoritarias y tratamiento estéreo L/R

1. **Salvaguardas anti-descarte minoritario:**
   - **Piso convexo obligatorio (`min_model_weight` $w_{\min} > 0$, $\sigma_{\max}^2 < \infty$ en 3A o $\eta_{\text{floor}} > 0$ en 3B):** Garantiza que ningún modelo acreditado desaparezca por votación estadística ciega.
   - **Descuento explícito de redundancia (`anti_redundancy_correlation`):** Mediante $\widehat{\mathbf{R}}_{\text{reg},c}$ en Método 1B o los factores $a_k$ en Método 3A/3B, se evita que múltiples variantes casi idénticas sumen votos repetidos contra un modelo diverso.
   - **Prohibición de confundir desacuerdo con error:** El mapa de desacuerdo $\hat{u}_c^{\text{dis}}(t,b)$ se registra como señal diagnóstica para localización de inspección auditiva, nunca para castigar sin límite a modelos solitarios.
2. **Independencia estéreo L/R estricta (Regla Invariable 6):**
   - Cada canal $c \in \{L, R\}$ estima por separado sus matrices $\widehat{\mathbf{\Omega}}_c$, pesos $\mathbf{w}_c^*$, factores EM $\hat{\sigma}_{k,c}^2$ y salidas $\widehat{S}_{inst,c}, \widehat{S}_{voc,c}$, sin promediar audio ni acoplar matrices de covarianza entre canales (conservando la asimetría estéreo real de reverberación e instrumentos panoramizados).

---

## 4. Etapa 4 — Análisis de riesgos

1. **Riesgo del *Forecast Combination Puzzle* e inestabilidad de $\widehat{\Sigma}^{-1}$:**
   - *Mecanismo:* Con pocos bins/tramas o modelos altamente colineales, invertir una covarianza muestral $\widehat{\Sigma}$ sin regularizar amplifica errores de muestreo generando pesos explosivos positivos y negativos (Timmermann, 2006).
   - *Mitigación conceptual propuesta:* Encogimiento de Ledoit-Wolf obligatorio ($\delta_{\text{lw}} > 0$), restricción estricta al simplex $\mathbf{w} \in \Delta_K$ ($w_k \ge w_{\min} \ge 0$), y *fallback* determinista a $\pi_k(b)$ si el número de condición supera `max_cov_cond`.
2. **Riesgo de colapso de consenso sobre sesgo mayoritario compartido (destrucción de detalle minoritario):**
   - *Mecanismo:* En Submétodo 3A/3B o 3CH sin referencia, si $K-1$ modelos comparten un sesgo de supresión (p. ej. cortar respiraciones o reverberación vocal), coinciden entre sí, haciendo que la varianza empírica entre ellos disminuya y el consenso penalice al único modelo fiel.
   - *Mitigación conceptual propuesta:* Factores anti-redundancia ($\widehat{\mathbf{R}}_{\text{reg},c}$ y $a_k$), dominio acotado $[\sigma_{\min}^2, \sigma_{\max}^2]$ y *prior* $(\alpha_0, \beta_0)$ en 3A, piso híbrido $\eta_{\text{floor}}$ en 3B, piso de peso $w_{\min}$ y prohibición de usar atenuación Wiener sin piso $G_{\min}$ auditado.
3. **Riesgo de sobre-suavizado MMSE frente a calidad perceptual:**
   - *Mecanismo:* Minimizar varianza cuadrática esperada ($L_2$) o aplicar factores Wiener cuando hay dispersión entre modelos promedia detalles finos de fase/magnitud y puede apagar colas de reverberación y ataques percusivos, aunque mejore el MSE o el SDR matemático.
   - *Mitigación conceptual propuesta:* Separar estrictamente evaluación objetiva de evaluación auditiva A/B contra Inv. 1, Inv. 2 e Inv. 3; no declarar ganador por MSE, *log-score* ni incertidumbre posterior.
4. **Riesgo de pesos negativos, extrapolación fuera de $[0,1]$ y cancelación en Vía A:**
   - *Mecanismo:* La solución cerrada de Bates-Granger sin restricción de no negatividad admite $w_k < 0$, lo que en `mask_stft` produciría máscaras negativas o mayores que $1$ y en `complex_stft` invertiría fase.
   - *Mitigación conceptual propuesta:* Restricción obligatoria al simplex convexo $\Delta_K$ en optimización cuadrática (prohibiendo pesos negativos en fusión de audio).
5. **Riesgo de discontinuidad temporal si se reestiman $\mathbf{w}_c^*(m,b)$ por ventanas cortas:**
   - *Mecanismo:* Variar matrices $\widehat{\mathbf{\Omega}}_{\text{reg},c}(m,b)$ entre ventanas contiguas puede introducir saltos de peso similares a los estudiados en Inv. 3.
   - *Mitigación conceptual propuesta:* Operar en ventanas macro estables o aplicar suavizado causal/bidireccional heredado de Inv. 3 sobre $\mathbf{w}_c^*(m,b)$ antes de proyectar a bins.
6. **Complejidad computacional asintótica:**
   - Por ventana $(m,b)$ y canal, acumular $\widehat{\mathbf{\Omega}}_c$ requiere $O(K^2 \cdot |m| \cdot |b|)$; resolver el encogimiento y optimización QP/inversión sobre $K \times K$ cuesta $O(K^3)$ por bloque y banda (muy pequeño para $K \le 10$); EM de $R_{\max}$ iteraciones cuesta $O(R_{\max} \cdot K \cdot |m| \cdot |b|)$. El coste real en ejecución dependerá de la implementación y no debe anticiparse sin mediciones.

---

## 5. Etapa 5 — Criterios de evaluación

Las evaluaciones objetivas y auditivas se documentan por separado, tomando como **líneas base obligatorias de comparación** las líneas ya cerradas documentalmente: **Investigación 1** (Media aritmética), **Investigación 2** (Mediana / Huber IRLS) e **Investigación 3** (*Soft Gating* adaptativo).

### 5.1 Métricas objetivas específicas de Investigación 4

*(Ninguna métrica estadística objetiva demuestra por sí sola mejora perceptual).*

- **Diagnóstico de redundancia y condicionamiento:**
  - Diversidad efectiva observable de discrepancias $\text{ESS}_{\text{diff}}(m,b) \in [1, K-1]$ (junto con tasa de `zero_discrepancy_consensus`); y únicamente en Submodo Calibrado sobre $\widehat{\Sigma}_e$, $\text{ESS}_{\text{err}} \in [1, K]$.
  - Número de condición de la matriz de covarianza $\kappa(\widehat{\mathbf{\Omega}}_{\text{reg},c})$ y frecuencia de activación de encogimiento/fallback.
  - Frecuencia de activación de las salvaguardas operativas 3CH (`3ch_negative_estimate_fallback` y `3ch_floor_clamped`), reportadas sin atribuirles diagnóstico unívoco de causa estadística.
- **Comportamiento de pesos y dispersión:**
  - Entropía normalizada de pesos $H_w$, distancia respecto a pesos uniformes $\|\mathbf{w} - \frac{1}{K}\mathbf{1}\|_2$, y estabilidad temporal entre ventanas $\text{TV}_m(\mathbf{w})$.
- **Calibración de incertidumbre (únicamente en datasets con stems de referencia conocidos):**
  - *Negative Log-Likelihood* (NLL) predictiva y correlación entre el desacuerdo empírico $\hat{u}_c^{\text{dis}}$ (o la varianza posterior externa en 2A/3A) y el error real $|\widehat{S} - S_{\text{ref}}|$.
- **Localización de discrepancia minoritaria respecto a líneas base:**
  - Medición de divergencia de salida entre Inv. 4 e Inv. 1/2/3 en regiones de baja diversidad efectiva ($\text{ESS}_{\text{diff}} \approx 1$ para $K \ge 3$) y alto desacuerdo ($\hat{u}_c^{\text{dis}}$ elevado) para dirigir la escucha A/B obligatoria.

### 5.2 Criterios de evaluación auditiva (prioritarios y eliminatorios)

1. **No destrucción de detalles minoritarios en bloques redundantes (criterio eliminatorio):** En conjuntos de prueba deliberadamente desbalanceados (p. ej. $3$ modelos espectrales correlacionados que pierden una reverberación o transitorio $+ 1$ modelo distinto que lo conserva), verificar en escucha A/B si el descuento de redundancia (Método 1B / Método 3A o 3B) preserva mejor ese detalle que la media uniforme (Inv. 1) o la mediana (Inv. 2).
2. **Ausencia de sobre-suavizado / pérdida de reverberación:** Comprobar si la ponderación por varianza o el filtro Wiener posterior (Método 5) apaga colas vocales, aire o brillo instrumental frente a Inv. 1 e Inv. 3.
3. **Estabilidad temporal sin bombeo ni artefactos espectrales:** Verificar que los cambios de pesos estadísticos entre ventanas macro no generan fluctuaciones tímbricas ni *musical noise*.
4. **Coherencia estéreo L/R:** Comprobar con auriculares que el cálculo autónomo por canal L y R mantiene intacta la anchura, las colas panorámicas y la localización central sin *stereo jitter*.

### 5.3 Diseño de experimentos controlados futuros (Sección 5 del Plan)

1. **Experimento D1 (Prueba controlada de redundancia):** Evaluar $K=4$ modelos ($3$ altamente correlacionados + $1$ diverso) comparando Inv. 1 (media), Inv. 2 (mediana/Huber), Inv. 4 Método 1B (GLS *shrinkage* anti-redundancia) e Inv. 4 Métodos 3A/3B, midiendo $\text{ESS}_{\text{diff}} \in [1,3]$ y realizando escucha ciega sobre detalles minoritarios.
2. **Experimento D2 (Submodo Calibrado vs. Submodo Ciego y *Combination Puzzle*):** Comparar en partición *train/val/test* sin fuga de canciones: media aritmética (Inv. 1) vs. GLS sin regularizar vs. GLS con *Ledoit-Wolf Shrinkage + Simplex* (Método 1A) vs. BMA vs. *Bayesian Predictive Stacking* (Método 2C) para verificar si la calibración estadística generaliza fuera de muestra sin sobreajuste y si aporta mejora auditiva.
3. **Experimento D3 (Impacto perceptual de atenuación Wiener posterior):** Comparar combinaciones convexas (Métodos 1–2) frente a Método 5 (con distintos $G_{\min}$) sobre colas de reverberación en **SDV** y pasajes densos en **SDI**.

---

## 6. Etapa 6 — Especificación técnica (Conceptual, sin implementación)

### 6.1 Contrato de entradas y precondiciones

Hereda íntegramente las validaciones de contrato de Investigación 1 (`sample_rate`, 2 canales L/R exactos, longitud $N$, finitud sin `NaN`/`Inf`, SHA-256), las etiquetas `target_scope` de Investigación 2, y el protocolo de acreditación de alineación y polaridad basado en procedencia (`source_mix_sha256`, `declared_offset_samples == 0`, `declared_trim_samples == 0`, `known_residual_lag_samples == 0`, sin desplazamiento ni inversión automáticos y con NCC únicamente como diagnóstico auxiliar) definido en Investigación 3.

Requisitos mínimos de cardinalidad acreditada por rama:
- **Submodo Calibrado ($\mathbf{w}_{\text{cal}}(b)$ previo):** admite $K \ge 2$ entradas acreditadas con correspondencia declarada al perfil calibrado.
- **Submodo Ciego (`cov_anti_redundancy`, `composite_em_bounded`, `regularized_iterative_reweighting`, `bounded_3ch_variance`, `shrinkage_to_prior_weights`):** requiere **$K \ge 3$ entradas acreditadas** (y recomendable $K \ge 4$ para diagnóstico de $\widehat{\mathbf{\Omega}}_c$; con $K < 3$ en modo ciego se suspende o degrada determinísticamente a `prior_weights` de Inv. 1).

### 6.2 Parámetros específicos configurables (independientes por rama)

*(Nota de fase documental: todos los umbrales numéricos, intensidades de regularización y escalas de varianza marcados como pendientes de calibración no deben fijarse como valores definitivos validados hasta ejecutarse el laboratorio experimental D1–D3).*

- `stat_mode`: `"cov_gls_simplex"` (Método 1A/1B) | `"bayesian_external_prior"` (Método 2A, solo con *prior* externo independiente de $\mathbf{y}_c$) | `"shrinkage_to_prior_weights"` (Método 2B) | `"composite_em_bounded"` (Método 3A, EM compuesto acotado) | `"regularized_iterative_reweighting"` (Método 3B, heurística iterativa no EM) | `"bounded_3ch_variance"` (Método 4, diagnóstico) | `"probabilistic_wiener_posterior"` (Método 5, exploratorio).
- `calibration_source`: `"blind_per_window"` (Submodo Ciego sobre $\widehat{\mathbf{\Omega}}_c$) | `"offline_calibrated_sigma"` (Submodo Calibrado $\widehat{\Sigma}_e(b)$ / *Stacking*).
- `fusion_domain`: `"mask_stft"` (Vía B: `projected_real` o `magnitude_ratio`) | `"complex_stft"` (Vía A espectral complejo con pesos reales convexos) | `"waveform"` (Vía A temporal en banda completa $B=1$ restringida a variantes sin atenuación Wiener ni conmutación abrupta).
- `band_scheme` y `analysis_window`: esquema de subbandas $B$ y duración de ventana estadística $T_{\text{win\_sec}}$ con suavizado causal o bidireccional opcional entre ventanas adyacentes.
- `regularization_params`:
  - `shrinkage_mode`: `"ledoit_wolf_auto"` | `"fixed_delta"` (`shrinkage_delta` $\delta_{\text{lw}} \in (0, 1]$);
  - `min_variance_floor` ($\sigma_{\min}^2 > 0$), `max_variance_ceiling` ($\sigma_{\max}^2 > \sigma_{\min}^2$), `deg_variance_tol` ($\sigma_{\text{deg}}^2 > 0$, **pendientes de calibración**);
  - `min_model_weight` ($w_{\min} \in [0, 1/K]$, piso simplex anti-descarte);
  - `prior_shrinkage_gamma` ($\gamma_{\text{prior}} \ge 0$), `reg_lambda` ($\lambda_{\text{reg}} \ge 0$), `prior_weights` ($\boldsymbol{\pi}(b)$);
  - `external_prior_params` (solo si Método 2A con *prior* disjunto de $\mathbf{y}_c$): `external_prior_mean` ($\mu_0^{\text{ext}}$), `external_prior_var` ($\sigma_0^2(b) > 0$).
- `em_and_iter_params` (si `"composite_em_bounded"` o `"regularized_iterative_reweighting"`): `max_iters` ($R_{\max} \ge 1$), `conv_tol`, `inv_gamma_alpha0` ($\alpha_0 > 0$), `inv_gamma_beta0` ($\beta_0 > 0$), `use_anti_redundancy_weights: bool`, y `iter_weight_floor_mix` ($\eta_{\text{floor}} \in (0, 1]$, exclusivo de 3B).
- `wiener_params` (si `"probabilistic_wiener_posterior"`): `wiener_gain_floor` ($G_{\min} \in (0, 1]$), `wiener_over_sub` ($\gamma_w \ge 0$), `mix_energy_floor` ($E_{\text{floor}} > 0$).
- `safety_fallback`: `max_cov_cond` (umbral máximo de número de condición), `den_eps`, `sum_tol`.

### 6.3 Secuencia operativa y reglas deterministas de seguridad

1. **Acreditación de entradas y análisis de solo lectura del Mix:** Verificar contrato, `target_scope`, procedencia/alineación (suspender si $K$ acreditado incumple mínimo) y calcular $X_c(t,f)$ manteniendo L y R separados.
2. **Construcción regularizada de matriz de covarianza / incertidumbre por canal $c$ y subbanda $b$:** Calcular $\widehat{\mathbf{\Omega}}_c(m,b)$ (o cargar $\widehat{\Sigma}_e(b)$ calibrada) en regiones activas ($E_{X,c} > E_{\text{floor}}$), aplicar encogimiento de Ledoit-Wolf y piso $\sigma_{\min}^2 I_K$.
3. **Resolución convexa con salvaguardas operativas deterministas:**
   - Si el optimizador QP o el proceso iterativo (3A/3B) no se estabiliza dentro de `max_iters` o produce `NaN`/`Inf`, o el número de condición supera `max_cov_cond`, aplicar **fallback determinista inmediato** a $\boldsymbol{\pi}(b)$ incrementando `stat_fallback_to_prior` (y `iter_non_converged`).
   - En 3CH ($K=3$ clásico), si $\hat{\sigma}_{k,\text{3CH}}^2 < 0$, aplicar fallback operativo inmediato a $\boldsymbol{\pi}(b)$ registrando `3ch_negative_estimate_fallback`; si $0 \le \hat{\sigma}_{k,\text{3CH}}^2 \le \sigma_{\min}^2$, acotar numéricamente a $\sigma_{\min}^2$ registrando `3ch_floor_clamped` (sin interpretarlo como prueba de correlación).
   - Verificar estrictamente $w_{k,c} \in [w_{\min}, 1]$ y $|\sum_{k=1}^K w_{k,c} - 1| \le \text{sum\_tol}$ en todo $(t,f)$ (recordando que la normalización convexa asegura permanecer dentro de la envolvente convexa en combinaciones lineales, salvo si Método 5 aplica $G_c^{\text{Wiener}} < 1$).
4. **Derivación independiente desde el Mix Original:** Construir $\widehat{S}_{inst,c}, \widehat{S}_{voc,c}$ por separado y derivar $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ con iSTFT y exportación L/R independientes sin postprocesado prohibido.

### 6.4 Salidas y trazabilidad adicional (`report.json`)

Además de `SDV.wav`, `SDI.wav` y trazabilidad base:
- Registrar por rama (`branch_sdv`, `branch_sdi`) y canal: `stat_mode`, `calibration_source`, $\text{ESS}_{\text{diff}}$ promedio y mínimo en $[1, K-1]$ (junto con tasa de `zero_discrepancy_consensus`, y $\text{ESS}_{\text{err}}$ si Submodo Calibrado), número de condición medio $\kappa(\widehat{\mathbf{\Omega}}_{\text{reg},c})$, intensidad de encogimiento media $\bar{\delta}_{\text{lw}}$, mapa resumen de desacuerdo empírico $\hat{u}_c^{\text{dis}}$, pesos promedio $\bar{w}_k$ por subbanda, contadores `stat_fallback_to_prior`, `3ch_negative_estimate_fallback`, `3ch_floor_clamped` y `iter_non_converged`, y diagnóstico del residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Demostrado vs. Deducción Matemática vs. Hipótesis para SDV-SDI_SGM

| Aspecto técnico | Demostrado en bibliografía externa | Deducción matemática directa (sin prueba en audio) | Hipótesis propuesta para SDV-SDI_SGM (no probada aún) |
| :--- | :--- | :--- | :--- |
| **Covarianza óptima vs. *Combination Puzzle*** | $\Sigma_e^{-1}\mathbf{1}$ minimiza varianza si $\Sigma_e$ es exacta (Bates & Granger, 1969), pero en muestras finitas/colineales empeora fuera de muestra (Timmermann, 2006); Ledoit-Wolf (2004) condiciona $\widehat{\Sigma}$. | En $\Delta_K$, el encogimiento hacia $I_K$ o $\boldsymbol{\pi}(b)$ acota la norma de $\mathbf{w}$ y evita pesos negativos; en diferencias centradas, $\text{ESS}_{\text{diff}} \in [1, K-1]$. | El GLS regularizado con descuento de redundancia ($\widehat{\mathbf{R}}_{\text{reg},c}$) **podría** proteger un modelo minoritario diverso frente a $K-1$ variantes redundantes *(requiere Experimento D1–D2)*. |
| **Identificabilidad sin referencia limpia (3CH / EM)** | 3CH (Grubbs, 1948; Gray & Allan, 1974) exige ausencia de correlación neta y queda subdeterminado con covarianzas libres (Premoli & Tavella, 1993); EM formal exige momento completo de $q(S)$ (Dempster et al., 1977). | Las diferencias pareadas cancelan $S_c$ ($\mathbf{D}_c = \mathbf{P}_{\mathbf{1}^\perp}\mathbf{e}_c$, rango $\le K-1$), dejando inobservable el error común $\parallel \mathbf{1}$; NNLS $K \ge 4$ absorbe $-2\sigma_{kj}$ si hay correlación. | Restringir la inferencia ciega a correlación de redundancia y *priors* acotados evitará falsas certezas sobre errores compartidos *(pendiente de verificación)*. |
| ***Prior* externo vs. reutilización, BMA y *Stacking*** | Reutilizar datos en el *prior* rompe la actualización Bayesiana estándar y Bayes Empírico ingenuo subestima varianza (Morris, 1983; Efron, 2010); en $\mathcal{M}$-abierto bajo KL estricta BMA puede concentrarse asintóticamente mientras *Stacking* optimiza mezcla predictiva (Clyde & Iversen, 2013; Yao et al., 2018). | Encoger hacia $\boldsymbol{\pi}(b)^T\mathbf{y}_c$ equivale a regularización lineal en pesos, no a posterior Bayesiano conjugado; la concentración asintótica de BMA depende de $N\to\infty$ y ausencia de empates/templado. | Usar *Stacking* sobre $\mathcal{D}_{\text{cal}}$ disjunto **podría** calibrar $\boldsymbol{\pi}(b)$ mejor que OLS sin regularizar *(pendiente Experimento D2; sin garantía auditiva)*. |
| **Wiener / LGM vs. calidad perceptual** | En LGM de audio, MMSE equivale a Wiener multicanal (Nugraha et al., 2016; Vincent et al., 2018; Uhlich et al., 2017); métricas cuadráticas difieren de calidad perceptual (Torcoli et al., 2021). | Atenuar por dispersión inter-modelo reduce amplitud en regiones con $|\widehat{Y}_k - \bar{Y}|^2 > 0$. | La atenuación posterior tipo Wiener sobre dispersión **podría** dañar colas de reverberación tenue si $G_{\min}$ es bajo *(hipótesis de riesgo a verificar en D3)*. |

### 7.2 Verificación de conformidad con el Plan Maestro

| Regla / Control del Plan Maestro | Cumplimiento documental en Investigación 4 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados del Mix Original (Regla 1) | Cumplido: $SDV = Mix - \widehat{S}_{inst}$ y $SDI = Mix - \widehat{S}_{voc}$ | Conforme |
| Consenso vocal e instrumental independientes (Regla 2) | Cumplido: matrices, *priors*, modos y parámetros separados por rama | Conforme |
| Cardinalidad variable de modelos y stems (Regla 3) | Cumplido: $K \ge 2$ en modo calibrado, $K \ge 3$ en modo ciego | Conforme |
| Sin complementariedad ni suma exacta forzada (Reglas 4–5) | Cumplido: sin restricción $M_{inst}+M_{voc}=1$ ni $SDV+SDI=Mix$ | Conforme |
| Procesamiento estéreo independiente L/R (Regla 6) | Cumplido: cálculo autónomo de matrices y pesos en $L$ y $R$ sin *downmix* | Conforme |
| Límites de Sección 10 (sin código, audio, ni ganador) | Cumplido: estrictamente documental, sin calibraciones arbitrarias ni ganador | Conforme |

---

## 8. Etapa 8 — Cierre documental, limitaciones y cuestiones abiertas

### 8.1 Estado administrativo y técnico actual

- **Estado documental:** **`aprobado documentalmente`** *(cierre documental aprobado tras dictamen favorable de auditoría técnica independiente `READY_FOR_DOCUMENTARY_APPROVAL` y confirmación formal del usuario; hallazgos **H4-01 a H4-07** resueltos conforme a la Opción C; no implica validación experimental ni implementación)*.
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

### 8.2 Limitaciones estructurales y cuestiones abiertas

1. **Inobservabilidad del error común en inferencia ciega:** Ningún método estadístico sin referencia limpia puede detectar cuándo *todos* los modelos del conjunto comparten el mismo error o pierden el mismo detalle musical ($e_k \parallel \mathbf{1}$), ni $\text{ESS}_{\text{diff}} \in [1, K-1]$ mide independencia real respecto a $S_c$.
2. **Riesgo persistente contra minorías y límites de EM compuesto / 3CH:** En ausencia de correlación medible entre los modelos que omiten un detalle fino, las salvaguardas anti-redundancia no bastan; además, 3CH queda subdeterminado bajo errores correlacionados (y NNLS para $K \ge 4$ absorbe $-2\sigma_{kj}$), mientras el EM compuesto 3A no garantiza óptimo global y 3B carece de ascenso monótono.
3. **Dependencia de representatividad en el Submodo Calibrado ($\mathcal{D}_{\text{cal}}$):** Tanto $\widehat{\Sigma}_e(b)$ como *Bayesian Predictive Stacking* (y cualquier *prior* externo calibrado en 2A) dependen críticamente de $\mathcal{D}_{\text{cal}}$ sin fuga entre canciones y pueden degradarse ante cambios de género o reverberación (*domain shift*).
4. **Brecha entre optimalidad $L_2$ / *log-score* y audición musical:** Que una combinación minimice MSE, varianza o *log-score* (o que *Stacking* evite la concentración posterior asintótica de BMA en $\mathcal{M}$-abierto) no garantiza superioridad perceptual frente a Investigación 1 o Investigación 3.
5. **Parámetros explícitamente pendientes de calibración experimental (D1–D3):** Requieren pruebas controladas futuras: $\delta_{\text{lw}}$, $\sigma_{\min}^2$, $\sigma_{\max}^2$, $\sigma_{\text{deg}}^2$, $w_{\min}$, $\gamma_{\text{prior}}$, $\lambda_{\text{reg}}$, $\sigma_0^2(b)$, $\alpha_0$, $\beta_0$, $\eta_{\text{floor}}$, $G_{\min}$, $\gamma_w$, $E_{\text{floor}}$, $\tau_{\text{unc}}$, $T_{\text{win\_sec}}$ y `max_cov_cond`.

---

## 9. Bibliografía y fuentes consultadas

1. **Bates, J. M., & Granger, C. W. J. (1969).** *The Combination of Forecasts.* Operational Research Quarterly, 20(4), 451–468.
2. **Clyde, M., & Iversen, E. S. (2013).** *Bayesian Model Averaging in the M-Open Predictive Framework.* En P. Damien, P. Dellaportas, N. Polson, & D. Stephens (Eds.), *Bayesian Theory and Applications*, Oxford University Press, pp. 483–498.
3. **Dawid, A. P., & Skene, A. M. (1979).** *Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm.* Journal of the Royal Statistical Society: Series C (Applied Statistics), 28(1), 20–28.
4. **Dempster, A. P., Laird, N. M., & Rubin, D. B. (1977).** *Maximum Likelihood from Incomplete Data via the EM Algorithm.* Journal of the Royal Statistical Society: Series B (Methodological), 39(1), 1–38.
5. **Efron, B. (2010).** *Large-Scale Inference: Empirical Bayes Methods for Estimation, Testing, and Prediction.* Cambridge University Press.
6. **Granger, C. W. J., & Ramanathan, R. (1984).** *Improved Methods of Combining Forecasts.* Journal of Forecasting, 3(2), 197–204.
7. **Gray, J. E., & Allan, D. W. (1974).** *A Method for Estimating the Frequency Stability of an Individual Oscillator.* Proceedings of the 28th Annual Symposium on Frequency Control, pp. 243–246.
8. **Grubbs, F. E. (1948).** *On Estimating Precision of Measuring Instruments and Product Variability.* Journal of the American Statistical Association, 43(242), 243–264.
9. **Hoeting, J. A., Madigan, D., Raftery, A. E., & Volinsky, C. T. (1999).** *Bayesian Model Averaging: A Tutorial.* Statistical Science, 14(4), 382–417.
10. **Kendall, A., & Gal, Y. (2017).** *What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?* Advances in Neural Information Processing Systems (NeurIPS 2017), 30.
11. **Ledoit, O., & Wolf, M. (2004).** *A well-conditioned estimator for large-dimensional covariance matrices.* Journal of Multivariate Analysis, 88(2), 365–411.
12. **Li, Q., Li, Y., Gao, J., Zhao, B., Fan, W., & Han, J. (2014).** *Resolving Conflicts in Heterogeneous Data by Truth Discovery and Source Reliability Estimation.* Proceedings of the 2014 ACM SIGMOD International Conference on Management of Data, pp. 1187–1198.
13. **Morris, C. N. (1983).** *Parametric Empirical Bayes Inference: Theory and Applications.* Journal of the American Statistical Association (JASA), 78(381), 47–55.
14. **Nugraha, A. A., Liutkus, A., & Vincent, E. (2016).** *Multichannel Audio Source Separation with Deep Neural Networks.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(10), 1652–1664.
15. **Parisi, F., Strino, F., Nadler, B., & Kluger, Y. (2014).** *Ranking and combining multiple predictors without labeled data.* Proceedings of the National Academy of Sciences (PNAS), 111(4), 1253–1258 (https://doi.org/10.1073/pnas.1219097111).
16. **Premoli, A., & Tavella, P. (1993).** *A revisited three-cornered hat method for estimating frequency standard instability.* IEEE Transactions on Instrumentation and Measurement, 42(1), 7–13.
17. **Raykar, V. C., Yu, S., Zhao, L. H., Hermosillo Valadez, G., Florin, C., Bogoni, L., & Moy, L. (2010).** *Learning From Crowds.* Journal of Machine Learning Research (JMLR), 11, 1297–1322.
18. **Timmermann, A. (2006).** *Forecast Combinations.* En G. Elliott, C. W. J. Granger, & A. Timmermann (Eds.), *Handbook of Economic Forecasting*, Vol. 1, pp. 135–196. Elsevier.
19. **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 29, 1530–1541.
20. **Uhlich, S., Porcu, M., Giron, F., Enenkl, M., Kemp, T., Takahashi, N., & Mitsufuji, Y. (2017).** *Improving Music Source Separation Based on Deep Neural Networks Through Data Augmentation and Network Blending.* IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2017), pp. 261–265.
21. **Vincent, E., Virtanen, T., & Gannot, S. (Eds.) (2018).** *Audio Source Separation and Speech Enhancement.* John Wiley & Sons.
22. **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions.* Bayesian Analysis, 13(3), 917–1007.

---
*Cierre documental aprobado de Investigación 4 (`aprobado documentalmente`, dictamen `READY_FOR_DOCUMENTARY_APPROVAL`, hallazgos H4-01 a H4-07 resueltos; no ejecutado, no evaluado auditivamente, no implementado) conforme a la Opción C del Plan Maestro.*

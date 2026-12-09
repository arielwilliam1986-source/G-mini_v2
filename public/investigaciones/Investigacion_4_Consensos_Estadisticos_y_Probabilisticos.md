# Investigación 4 — Consensos estadísticos y probabilísticos

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 4 — Consensos estadísticos y probabilísticos  
**Predecesoras cerradas:**  
- Investigación 1 — Promedios y ponderaciones (`aprobado documentalmente`)  
- Investigación 2 — Consensos robustos (`aprobado documentalmente`)  
- Investigación 3 — Consensos adaptativos y selección (`aprobado documentalmente`)  
**Estado:** **`en investigación`** *(investigación documental inicial autorizada tras el cierre de Investigación 3; **no aprobada documentalmente**, pendiente de auditoría técnica independiente y revisión final; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)*  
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
   - Esta investigación se registra explícitamente como **`en investigación`** y **no está aprobada documentalmente**; su eventual cierre documental quedará sujeto a auditoría técnica independiente y aprobación explícita del usuario conforme a la Opción C.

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
   - **Grubbs, F. E. (1948).** *On Estimating Precision of Measuring Instruments and Product Variability.* Journal of the American Statistical Association, 43(242), 243–264; y **Gray, J. E., & Allan, D. W. (1974).** *A Method for Estimating the Frequency Stability of an Individual Oscillator.* Proceedings of the 28th Annual Symposium on Frequency Control (*Three-Cornered Hat*, 3CH).
     - *Demostrado en la bibliografía:* Demuestran que con $K \ge 3$ estimadores del mismo objetivo bajo errores aditivos mutuamente no correlacionados, las varianzas de las diferencias pareadas $\operatorname{Var}(\widehat{Y}_k - \widehat{Y}_j)$ permiten identificar algebraicamente las varianzas individuales $\sigma_k^2$ sin conocer la señal verdadera.
     - *Limitación crítica para SDV-SDI:* Si los errores de dos modelos están correlacionados positivamente ($\sigma_{jm} > 0$, lo cual ocurre sistemáticamente en redes de separación entrenadas en música similar), el estimador clásico 3CH queda sesgado e incluso produce **varianzas negativas matemáticamente inválidas** para modelos redundantes mientras penaliza al modelo diferente (siendo el sistema subdeterminado respecto a correlaciones sin restricciones adicionales o $K \ge 4$).
   - **Dawid, A. P., & Skene, A. M. (1979).** *Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm.* Applied Statistics, 28(1), 20–28; **Raykar, V. C., Yu, S., Zhao, L. H., et al. (2010).** *Learning From Crowds.* JMLR, 11, 1297–1322; **Parisi, F., Strino, F., Nadler, B., & Kluger, Y. (2014).** *Ranking and combining multiple predictors without labeled data.* PNAS, 111(4), 1253–1258; y **Li, Q., Li, Y., Gao, J., Zhao, B., Fan, W., & Han, J. (2014).** *Resolving Conflicts in Heterogeneous Data by Truth Discovery and Source Reliability Estimation.* ACM SIGMOD 2014 (CRH).
     - *Demostrado en la bibliografía:* Formalizan la estimación no supervisada conjunta de una verdad latente y de la fiabilidad de $K$ fuentes heterogéneas mediante EM / verosimilitud máxima (Dawid-Skene, Raykar), aproximación espectral sobre el autovector principal de la covarianza entre predictores bajo independencia condicional (Parisi et al., 2014) u optimización conjunta verdad-confiabilidad ponderada en datos continuos y heterogéneos (CRH, Li et al., 2014).
     - *Limitación crítica para SDV-SDI:* Todas estas formulaciones suponen, en su base, que las fuentes son mayoritariamente más fiables que aleatorias y **condicionalmente independientes** respecto a sus errores. Si $K-1$ modelos comparten un sesgo sistemático (suprimir colas de reverberación o respiraciones), el algoritmo EM/CRH converge a la mayoría sesgada, colapsando su varianza estimada y descartando al modelo minoritario valioso.

3. **Inferencia Bayesiana, *BMA* vs. *Bayesian Stacking*, Incertidumbre y Modelado Gaussiano en Audio:**
   - **Hoeting, J. A., Madigan, D., Raftery, A. E., & Volinsky, C. T. (1999).** *Bayesian Model Averaging: A Tutorial.* Statistical Science, 14(4), 382–417; y **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions.* Bayesian Analysis, 13(3), 917–1007.
     - *Demostrado en la bibliografía:* Hoeting et al. (1999) sistematizan el promediado Bayesiano clásico (*Bayesian Model Averaging*, BMA), ponderando modelos por su probabilidad posterior. Yao et al. (2018) demuestran que en entornos $\mathcal{M}$-abiertos (donde ningún modelo es el generador exacto de la realidad, como ocurre siempre en separación musical), BMA clásico tiende asintóticamente a **colapsar asignando peso $1$ a un único modelo** y $0$ a los demás; frente a ello, el **apilamiento predictivo Bayesiano (*Bayesian Predictive Stacking*)** optimiza combinaciones lineales convexas mediante validación cruzada (*PSIS-LOO*) bajo reglas de puntuación propias (*log score*), preservando complementariedad y calibración.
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
| **2. Fusión Bayesiana Gaussiana con *Prior* Informativo** | $\hat{\theta}_{\text{post}}$ combinando verosimilitud de $\widehat{\mathbf{y}}$ y *prior* $(\mu_0, \sigma_0^2)$ | No obligatorio (puede usar *priors* declarados o $\mathcal{D}_{\text{cal}}$) | Modela correlación si usa $\Sigma_{\text{shrunk}}^{-1}$; asume independencia si es diagonal | **Controlable** mediante *prior* de piso $\sigma_0^2$ y pesos mínimos | **Alta** (evita pesos extremos cuando la incertidumbre es alta) |
| **3. *Bayesian Predictive Stacking* vs. BMA** | Combinación de distribuciones predictivas optimizando *log-score* (LOO) | **Sí** (requiere $\mathcal{D}_{\text{cal}}$ para evaluar *log-score* fuera de muestra) | **Explícito** en optimización conjunta de pesos predictivos | **Bajo** en $\mathcal{M}$-abierto (evita el colapso de BMA hacia un solo modelo) | **Media-Alta** como método de calibración *offline* de $\pi_k(b)$ |
| **4. EM Latente Regularizado / Máxima Verosimilitud con Redundancia** | $\max_{\mu, \{\sigma_k^2\}} \mathcal{L}$ con penalización de redundancia y piso $\sigma_{\min}^2$ | No (inferencia ciega sobre bloques/bandas) | **Frágil** sin matriz de correlación; mejorable ponderando similitud entre columnas de $\mathbf{D}$ | **Alto** sin regularización (*likelihood spike*); **Moderado** con piso $\sigma_{\min}^2$ y peso anti-redundancia | **Media** (exige pisos estrictos para no destruir minorías) |
| **5. *Three-Cornered Hat* (Grubbs) acotado** | Descomposición de varianzas de diferencias pareadas $\sigma_{kj}^2$ | No ($K \ge 3$) | **Vulnerable:** falla y da $\hat{\sigma}_k^2 < 0$ si los errores están correlacionados | **Alto** (infla $\hat{\sigma}_k^2$ del modelo disidente frente a copias correlacionadas) | **Baja / Diagnóstica** (útil solo con acotación no negativa o como alerta) |
| **6. Atenuación Posterior Tipo Wiener sobre Incertidumbre** | Factor de ganancia $G_c = \frac{\hat{P}_S}{\hat{P}_S + \gamma_w \hat{\sigma}_{\text{post}}^2}$ sobre $\hat{\mu}$ | No (opera sobre varianza inter-modelo local) | Depende de $\hat{\sigma}_{\text{post}}^2$ (subestimada si ignora correlación) | **Muy Alto** sobre reverberación y colas suaves (las atenúa como "ruido") | **Baja / Exploratoria** (exige piso de ganancia y validación auditiva estricta) |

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

3. **Medida de redundancia inter-modelo y Número Efectivo de Modelos Independientes ($\text{ESS}_K$):**
   A partir de las correlaciones normalizadas entre las discrepancias $d_{k,c}$ y $d_{j,c}$ (o sobre el error en Submodo A calibrado $\widehat{\Sigma}_e$):
   $$\widehat{\rho}_{kj, c}^{\text{diff}}(m,b) = \frac{\widehat{\Omega}_{kj,c}(m,b)}{\sqrt{\widehat{\Omega}_{kk,c}(m,b)\,\widehat{\Omega}_{jj,c}(m,b)} + \varepsilon} \in [-1, 1]$$
   Definimos un índice diagnóstico de diversidad efectiva del conjunto en $(m,b)$ mediante la razón de participación espectral de los autovalores positivos $\{\mu_r\}$ de la matriz de correlación (o mediante suma de similitudes positivas):
   $$\text{ESS}_K(m,b) = \frac{\big(\sum_{r=1}^K \mu_r\big)^2}{\sum_{r=1}^K \mu_r^2} \in [1, K]$$
   Si todos los $K$ modelos tienen errores no correlacionados, $\text{ESS}_K \approx K$; si $K-1$ modelos son casi copias redundantes entre sí, $\text{ESS}_K \ll K$.

4. **Mapa diagnóstico de incertidumbre epistémica / desacuerdo ($\hat{u}_c^{\text{epist}}(t,b)$):**
   $$\hat{u}_c^{\text{epist}}(t,b) = \frac{\frac{1}{K} \sum_{k=1}^K \frac{1}{|b|} \sum_{f\in b} |y_{k,c}(t,f) - \bar{y}_c(t,f)|^2}{\frac{1}{K} \sum_{k=1}^K \frac{1}{|b|} \sum_{f\in b} |y_{k,c}(t,f) - \bar{y}_c(t,f)|^2 + \tau_{\text{unc}}} \in [0, 1)$$
   *(Mide exclusivamente desacuerdo estadístico entre modelos, nunca calidad perceptual; $\tau_{\text{unc}} > 0$ y $\sigma_{\min}^2$ pendientes de calibración en laboratorio).*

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

#### Método 2 — Fusión Bayesiana Gaussiana con *Prior* Informativo (*Bayesian Precision Fusion*) y *Bayesian Predictive Stacking*
1. **Fusión Bayesiana puntual por precisión regularizada (en inferencia por ventana/banda):**
   Dada una verosimilitud gaussiana sobre $\mathbf{y}_c(t,f) \mid \theta_c(t,f) \sim \mathcal{N}\big(\theta_c(t,f)\mathbf{1},\ \Sigma_{\text{mod}, c}(m,b)\big)$ (con $\Sigma_{\text{mod}} = \widehat{\Sigma}_{e,\text{shrunk}}$ en Submodo Calibrado, o diagonal con pisos calibrables en Submodo Ciego) y un *prior* conjugado centrado en el estimador de referencia conservador $\mu_{0,c}(t,f) = \sum_{k=1}^K \pi_k(b) y_{k,c}(t,f)$ con varianza *prior* $\sigma_0^2(b) > 0$:
   $$\sigma_{\text{post}, c}^{-2}(m,b) = \sigma_0^{-2}(b) + \mathbf{1}^T \Sigma_{\text{mod}, c}^{-1}(m,b) \mathbf{1}$$
   $$\hat{\theta}_{\text{post}, c}(t,f) = \sigma_{\text{post}, c}^2(m,b) \Big( \sigma_0^{-2}(b)\,\mu_{0,c}(t,f) + \mathbf{1}^T \Sigma_{\text{mod}, c}^{-1}(m,b) \, \mathbf{y}_c(t,f) \Big)$$
   - *Efecto del prior:* A diferencia de MLE puro, cuando las varianzas de error o de discrepancia son altas ($\Sigma_{\text{mod}}$ grande), la precisión $\mathbf{1}^T\Sigma_{\text{mod}}^{-1}\mathbf{1}$ disminuye y la estimación se encoge de manera suave y determinista hacia el consenso base $\mu_{0,c}$ (Investigación 1).
   - *Cautela de normalización:* Si la solución se implementa imponiendo $\Sigma_{\text{mod}}^{-1}\mathbf{1} \ge \mathbf{0}$ (o proyección simplex de pesos efectivos), $\hat{\theta}_{\text{post},c}$ permanece estrictamente en la envolvente convexa de los $K$ modelos.
2. ***Bayesian Predictive Stacking* frente a BMA (en Submodo Calibrado $\mathcal{D}_{\text{cal}}$):**
   Siguiendo a Yao et al. (2018), en lugar de calcular probabilidades posteriores marginales de BMA (que colapsan hacia un único modelo en $\mathcal{M}$-abierto), el ajuste *offline* de $\boldsymbol{\pi}(b)$ busca $\mathbf{w}^* \in \Delta_K$ maximizando el puntaje logarítmico predictivo cruzado (*LOO log-score*) sobre $\mathcal{D}_{\text{cal}}$:
   $$\max_{\mathbf{w} \in \Delta_K} \frac{1}{|\mathcal{D}_{\text{cal}}|} \sum_{i \in \mathcal{D}_{\text{cal}}} \log \left( \sum_{k=1}^K w_k(b) \, p_k\big(s_i \mid x_i, \mathcal{D}_{\text{cal}, -i}\big) \right)$$
   donde $p_k$ es la densidad predictiva de cada modelo calibrado sobre *stems* reales. Se trata de un método *offline* para fijar $\mathbf{w}_{\text{cal}}(b)$ con mejor calibración de incertidumbre que BMA, sujeto a que el error predictivo en $\mathcal{D}_{\text{cal}}$ se traduzca en fidelidad auditiva.

#### Método 3 — Máxima Verosimilitud / EM Latente Regularizado con Salvaguarda Anti-Colapso
Adaptación regularizada de Dawid-Skene / Raykar et al. (2010) / CRH (Li et al., 2014) para datos continuos sin referencia limpia ($K \ge 3$), formulada explícitamente con salvaguardas para evitar el colapso de varianza sobre bloques mayoritarios:
- Se introduce un factor de des-ponderación por redundancia $a_k(m,b) \in (0, 1]$ derivado de $\widehat{\mathbf{R}}_{\text{reg},c}(m,b)$ (p. ej. inverso a la suma de correlaciones positivas de $k$ con los demás modelos: $a_k = \big(1 + \sum_{j\neq k} \max(0, \hat{\rho}_{kj}^{\text{diff}})\big)^{-1}$).
- Inicialización ($r = 0$): $\hat{\mu}^{(0)} = \sum_k \pi_k(b) y_k$ y $\hat{\sigma}_k^{2\,(0)} = \sigma_{\text{init}}^2$.
- Iteración EM regularizada ($r = 1, \dots, R_{\max}$):
  - **E-step (media latente con pesos acotados y factor anti-redundancia):**
    $$w_k^{(r)} = \frac{a_k \, \big(\hat{\sigma}_k^{2\,(r-1)}\big)^{-1}}{\sum_{j=1}^K a_j \, \big(\hat{\sigma}_j^{2\,(r-1)}\big)^{-1}}, \qquad \tilde{w}_k^{(r)} = (1-\eta_{\text{floor}})\, w_k^{(r)} + \eta_{\text{floor}} \, \pi_k(b), \qquad \hat{\mu}^{(r)} = \sum_{k=1}^K \tilde{w}_k^{(r)} y_k$$
  - **M-step (actualización de varianza con *prior* conjugado Gamma-Inverso $(\nu_0, \sigma_{\min}^2)$):**
    $$\hat{\sigma}_k^{2\,(r)} = \frac{\nu_0 \, \sigma_{\min}^2 + \frac{1}{N_{m,b}} \sum_{(t,f)\in(m,b)} \big|y_{k,c}(t,f) - \hat{\mu}^{(r)}(t,f)\big|^2}{\nu_0 + 1} \ge \frac{\nu_0}{\nu_0 + 1} \sigma_{\min}^2$$
- **Propiedad crítica de seguridad:** El término $\nu_0 \sigma_{\min}^2 > 0$ impide que $\hat{\sigma}_k^2 \to 0$ (*likelihood spike*), y $\eta_{\text{floor}} \in (0,1]$ garantiza que ningún modelo reciba peso nulo. Aun así, si $K-1$ modelos son diversos entre sí pero todos fallan en conservar un detalle fino, EM seguirá atenuando al disidente hacia $\eta_{\text{floor}}\pi_k$.

#### Método 4 — Descomposición de Varianza Tipo *Three-Cornered Hat* (Grubbs) Acotada (Solo $K \ge 3$)
Para el modelo $y_k = S + \varepsilon_k$ bajo hipótesis de errores no correlacionados:
- Con $K = 3$, sea $V_{kj} = \widehat{\operatorname{Var}}(y_k - y_j)$ en $(m,b)$. El estimador algebraico clásico es:
  $$\hat{\sigma}_{k, \text{3CH}}^2 = \frac{1}{2}\big(V_{kj} + V_{km} - V_{jm}\big) \qquad (\{k,j,m\} = \{1,2,3\})$$
- Con $K \ge 4$, se estima el vector $\hat{\boldsymbol{\sigma}}_{\text{3CH}}^2$ resolviendo el sistema de mínimos cuadrados sobre las $\binom{K}{2}$ ecuaciones $V_{kj} \approx \sigma_k^2 + \sigma_j^2$ sujeto a restricción de no negatividad y piso estricto:
  $$\hat{\boldsymbol{\sigma}}_{\text{3CH}}^2 = \arg\min_{\mathbf{v} \ge \sigma_{\min}^2 \mathbf{1}} \sum_{1 \le k < j \le K} \big(V_{kj} - (v_k + v_j)\big)^2$$
- **Regla estricta de seguridad:** Si en $K=3$ el estimador algebraico produce cualquier $\hat{\sigma}_{k,\text{3CH}}^2 \le \sigma_{\min}^2$ (indicador directo de violación del supuesto de independencia por correlación entre errores), se **descarta la solución 3CH** en esa ventana (`3ch_negative_variance_detected`) y se aplica proyección acotada o *fallback* a $\pi_k(b)$. Su uso se considera principalmente **diagnóstico**, no candidato preferente para ponderación directa.

#### Método 5 — Atenuación Posterior Probabilística Tipo Wiener (Exploratoria sobre `mask_stft` o `complex_stft`)
Dado un consenso posterior puntual $\hat{\theta}_{\text{post},c}(t,f)$ y su varianza posterior estimada $\hat{\sigma}_{\text{post},c}^2(t,f)$ en $(m,b)$, bajo analogía de filtrado MMSE / Wiener (Vincent et al., 2018):
$$G_c^{\text{Wiener}}(t,f) = \max\!\left(G_{\min},\ \frac{|\hat{\theta}_{\text{post},c}(t,f)|^2}{|\hat{\theta}_{\text{post},c}(t,f)|^2 + \gamma_w \, \hat{\sigma}_{\text{post},c}^2(t,f) + E_{\text{floor}}}\right), \qquad \widehat{Y}_c^{\text{MMSE}}(t,f) = G_c^{\text{Wiener}}(t,f) \cdot \hat{\theta}_{\text{post},c}(t,f)$$
- **Advertencia crítica:** A diferencia de las Variantes 1–3, $G_c^{\text{Wiener}} < 1$ **altera la energía de salida respecto a la envolvente convexa** de las entradas. Si $\hat{\sigma}_{\text{post}}^2$ proviene de desacuerdo entre modelos en colas de reverberación vocal o sibilancias, $G_c^{\text{Wiener}}$ las atenuará como si fueran ruido de estimación, degradando naturalidad (en `branch_sdv` podría dejar pasar bleed instrumental en SDV si atenúa $\widehat{S}_{inst}$; en `branch_sdi` podría dejar escapar bleed vocal o viceversa). Por ello exige piso conservador $G_{\min}$ cercano a $1$ y evaluación auditiva separada frente a combinaciones convexas puras ($\mathbf{w} \in \Delta_K$).

### 3.4 Salvaguardas específicas para estimaciones minoritarias y tratamiento estéreo L/R

1. **Salvaguardas anti-descarte minoritario:**
   - **Piso convexo obligatorio (`min_model_weight` $w_{\min} > 0$ o $\eta_{\text{floor}} > 0$):** Garantiza que ningún modelo acreditado desaparezca por votación estadística ciega.
   - **Descuento explícito de redundancia (`anti_redundancy_correlation`):** Mediante $\widehat{\mathbf{R}}_{\text{reg},c}$ en Método 1B o los factores $a_k$ en Método 3, se evita que múltiples variantes casi idénticas sumen votos repetidos contra un modelo diverso.
   - **Prohibición de confundir desacuerdo con error:** El mapa de desacuerdo $\hat{u}_c^{\text{epist}}(t,b)$ se registra como señal diagnóstica para localización de inspección auditiva, nunca para castigar sin límite a modelos solitarios.
2. **Independencia estéreo L/R estricta (Regla Invariable 6):**
   - Cada canal $c \in \{L, R\}$ estima por separado sus matrices $\widehat{\mathbf{\Omega}}_c$, pesos $\mathbf{w}_c^*$, factores EM $\hat{\sigma}_{k,c}^2$ y salidas $\widehat{S}_{inst,c}, \widehat{S}_{voc,c}$, sin promediar audio ni acoplar matrices de covarianza entre canales (conservando la asimetría estéreo real de reverberación e instrumentos panoramizados).

---

## 4. Etapa 4 — Análisis de riesgos

1. **Riesgo del *Forecast Combination Puzzle* e inestabilidad de $\widehat{\Sigma}^{-1}$:**
   - *Mecanismo:* Con pocos bins/tramas o modelos altamente colineales, invertir una covarianza muestral $\widehat{\Sigma}$ sin regularizar amplifica errores de muestreo generando pesos explosivos positivos y negativos (Timmermann, 2006).
   - *Mitigación conceptual propuesta:* Encogimiento de Ledoit-Wolf obligatorio ($\delta_{\text{lw}} > 0$), restricción estricta al simplex $\mathbf{w} \in \Delta_K$ ($w_k \ge w_{\min} \ge 0$), y *fallback* determinista a $\pi_k(b)$ si el número de condición supera `max_cov_cond`.
2. **Riesgo de colapso de consenso sobre sesgo mayoritario compartido (destrucción de detalle minoritario):**
   - *Mecanismo:* En EM ciego o 3CH sin referencia, si $K-1$ modelos comparten un sesgo de supresión (p. ej. cortar respiraciones o reverberación vocal), coinciden entre sí, haciendo que EM/3CH interprete esa coincidencia como "alta fiabilidad" y penalice al único modelo fiel.
   - *Mitigación conceptual propuesta:* Factores anti-redundancia ($\widehat{\mathbf{R}}_{\text{reg},c}$ y $a_k$), *prior* conjugado $\nu_0 \sigma_{\min}^2$ en EM, piso de peso $w_{\min}$ y prohibición de usar atenuación Wiener sin piso $G_{\min}$ auditado.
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
  - Número efectivo de modelos independientes $\text{ESS}_K(m,b) \in [1, K]$.
  - Número de condición de la matriz de covarianza $\kappa(\widehat{\mathbf{\Omega}}_{\text{reg},c})$ y frecuencia de activación de encogimiento/fallback.
  - Tasa de varianzas negativas detectadas en 3CH clásico (indicador directo de violación del supuesto de independencia entre errores).
- **Comportamiento de pesos y dispersión:**
  - Entropía normalizada de pesos $H_w$, distancia respecto a pesos uniformes $\|\mathbf{w} - \frac{1}{K}\mathbf{1}\|_2$, y estabilidad temporal entre ventanas $\text{TV}_m(\mathbf{w})$.
- **Calibración de incertidumbre (únicamente en datasets con stems de referencia conocidos):**
  - *Negative Log-Likelihood* (NLL) predictiva y correlación entre la incertidumbre estimada $\hat{u}_c^{\text{epist}}$ y el error real $|\widehat{S}_{\text{post}} - S_{\text{ref}}|$ (evaluando si el desacuerdo predice realmente regiones difíciles).
- **Localización de discrepancia minoritaria respecto a líneas base:**
  - Medición de divergencia de salida entre Inv. 4 e Inv. 1/2/3 en regiones de alta redundancia ($\text{ESS}_K \ll K$) y alta incertidumbre ($\hat{u}_c^{\text{epist}}$ elevado) para dirigir la escucha A/B obligatoria.

### 5.2 Criterios de evaluación auditiva (prioritarios y eliminatorios)

1. **No destrucción de detalles minoritarios en bloques redundantes (criterio eliminatorio):** En conjuntos de prueba deliberadamente desbalanceados (p. ej. $3$ modelos espectrales correlacionados que pierden una reverberación o transitorio $+ 1$ modelo distinto que lo conserva), verificar en escucha A/B si el descuento de redundancia (Método 1B / Método 3 regularizado) preserva mejor ese detalle que la media uniforme (Inv. 1) o la mediana (Inv. 2).
2. **Ausencia de sobre-suavizado / pérdida de reverberación:** Comprobar si la ponderación por varianza o el filtro Wiener posterior (Método 5) apaga colas vocales, aire o brillo instrumental frente a Inv. 1 e Inv. 3.
3. **Estabilidad temporal sin bombeo ni artefactos espectrales:** Verificar que los cambios de pesos estadísticos entre ventanas macro no generan fluctuaciones tímbricas ni *musical noise*.
4. **Coherencia estéreo L/R:** Comprobar con auriculares que el cálculo autónomo por canal L y R mantiene intacta la anchura, las colas panorámicas y la localización central sin *stereo jitter*.

### 5.3 Diseño de experimentos controlados futuros (Sección 5 del Plan)

1. **Experimento D1 (Prueba controlada de redundancia):** Evaluar $K=4$ modelos ($3$ altamente correlacionados + $1$ diverso) comparando Inv. 1 (media), Inv. 2 (mediana/Huber), Inv. 4 Método 1B (GLS *shrinkage* anti-redundancia) e Inv. 4 Método 3 (EM regularizado), midiendo $\text{ESS}_K$ y realizando escucha ciega sobre detalles minoritarios.
2. **Experimento D2 (Submodo Calibrado vs. Submodo Ciego y *Combination Puzzle*):** Comparar en partición *train/val/test* sin fuga de canciones: media aritmética (Inv. 1) vs. GLS sin regularizar vs. GLS con *Ledoit-Wolf Shrinkage + Simplex* (Método 1A) vs. *Bayesian Predictive Stacking* (Método 2) para verificar si los pesos estadísticos calibrados generalizan fuera de muestra sin sobreajuste.
3. **Experimento D3 (Impacto perceptual de atenuación Wiener posterior):** Comparar Método 2 (combinación convexa pura) frente a Método 5 (con distintos $G_{\min}$) sobre colas de reverberación en **SDV** y pasajes densos en **SDI**.

---

## 6. Etapa 6 — Especificación técnica (Conceptual, sin implementación)

### 6.1 Contrato de entradas y precondiciones

Hereda íntegramente las validaciones de contrato de Investigación 1 (`sample_rate`, 2 canales L/R exactos, longitud $N$, finitud sin `NaN`/`Inf`, SHA-256), las etiquetas `target_scope` de Investigación 2, y el protocolo de acreditación de alineación y polaridad basado en procedencia (`source_mix_sha256`, `declared_offset_samples == 0`, `declared_trim_samples == 0`, `known_residual_lag_samples == 0`, sin desplazamiento ni inversión automáticos y con NCC únicamente como diagnóstico auxiliar) definido en Investigación 3.

Requisitos mínimos de cardinalidad acreditada por rama:
- **Submodo Calibrado ($\mathbf{w}_{\text{cal}}(b)$ previo):** admite $K \ge 2$ entradas acreditadas con correspondencia declarada al perfil calibrado.
- **Submodo Ciego (`cov_anti_redundancy`, `regularized_em_latent`, `bounded_3ch_variance`, `bayesian_precision`):** requiere **$K \ge 3$ entradas acreditadas** (y recomendable $K \ge 4$ para diagnóstico estable de $\widehat{\mathbf{\Omega}}_c$; con $K < 3$ en modo ciego se suspende o degrada determinísticamente a `prior_weights` de Inv. 1).

### 6.2 Parámetros específicos configurables (independientes por rama)

*(Nota de fase documental: todos los umbrales numéricos, intensidades de regularización y escalas de varianza marcados como pendientes de calibración no deben fijarse como valores definitivos validados hasta ejecutarse el laboratorio experimental D1–D3).*

- `stat_mode`: `"cov_gls_simplex"` (Método 1A/1B) | `"bayesian_precision_prior"` (Método 2) | `"regularized_em_latent"` (Método 3) | `"bounded_3ch_variance"` (Método 4, principalmente diagnóstico) | `"probabilistic_wiener_posterior"` (Método 5, exploratorio).
- `calibration_source`: `"blind_per_window"` (Submodo Ciego sobre $\widehat{\mathbf{\Omega}}_c$) | `"offline_calibrated_sigma"` (Submodo Calibrado $\widehat{\Sigma}_e(b)$ / *Stacking*).
- `fusion_domain`: `"mask_stft"` (Vía B: `projected_real` o `magnitude_ratio`) | `"complex_stft"` (Vía A espectral complejo con pesos reales convexos) | `"waveform"` (Vía A temporal en banda completa $B=1$ restringida a variantes sin atenuación Wiener ni conmutación abrupta).
- `band_scheme` y `analysis_window`: esquema de subbandas $B$ y duración de ventana estadística $T_{\text{win\_sec}}$ con suavizado causal o bidireccional opcional entre ventanas adyacentes.
- `regularization_params`:
  - `shrinkage_mode`: `"ledoit_wolf_auto"` | `"fixed_delta"` (`shrinkage_delta` $\delta_{\text{lw}} \in (0, 1]$);
  - `min_variance_floor` ($\sigma_{\min}^2 > 0$, **pendiente de calibración**);
  - `min_model_weight` ($w_{\min} \in [0, 1/K]$, piso simplex anti-descarte);
  - `prior_shrinkage_gamma` ($\gamma_{\text{prior}} \ge 0$), `prior_weights` ($\pi_k(b)$);
  - `bayesian_prior_variance` ($\sigma_0^2(b) > 0$, para Método 2).
- `em_params` (si `"regularized_em_latent"`): `em_max_iters` ($R_{\max} \ge 1$), `em_tol`, `em_prior_df` ($\nu_0 > 0$), `em_weight_floor_mix` ($\eta_{\text{floor}} \in (0, 1]$), `use_anti_redundancy_weights: bool`.
- `wiener_params` (si `"probabilistic_wiener_posterior"`): `wiener_gain_floor` ($G_{\min} \in (0, 1]$), `wiener_over_sub` ($\gamma_w \ge 0$), `mix_energy_floor` ($E_{\text{floor}} > 0$).
- `safety_fallback`: `max_cov_cond` (umbral máximo de número de condición), `den_eps`, `sum_tol`.

### 6.3 Secuencia operativa y reglas deterministas de seguridad

1. **Acreditación de entradas y análisis de solo lectura del Mix:** Verificar contrato, `target_scope`, procedencia/alineación (suspender si $K$ acreditado incumple mínimo) y calcular $X_c(t,f)$ manteniendo L y R separados.
2. **Construcción regularizada de matriz de covarianza / incertidumbre por canal $c$ y subbanda $b$:** Calcular $\widehat{\mathbf{\Omega}}_c(m,b)$ (o cargar $\widehat{\Sigma}_e(b)$ calibrada) en regiones activas ($E_{X,c} > E_{\text{floor}}$), aplicar encogimiento de Ledoit-Wolf y piso $\sigma_{\min}^2 I_K$.
3. **Resolución convexa con salvaguardas numéricas deterministas:**
   - Si el optimizador QP/EM no converge, produce `NaN`/`Inf`, el número de condición supera `max_cov_cond`, o 3CH en $K=3$ arroja varianza negativa ($\hat{\sigma}_{k,\text{3CH}}^2 \le \sigma_{\min}^2$), aplicar **fallback determinista inmediato** a $\pi_k(b)$ incrementando `stat_fallback_to_prior` (y `3ch_negative_variance_detected` o `em_non_converged`).
   - Verificar estrictamente $w_{k,c} \in [w_{\min}, 1]$ y $|\sum_{k=1}^K w_{k,c} - 1| \le \text{sum\_tol}$ en todo $(t,f)$ (recordando que la normalización convexa asegura permanecer dentro de la envolvente convexa en combinaciones lineales, salvo si Método 5 aplica $G_c^{\text{Wiener}} < 1$).
4. **Derivación independiente desde el Mix Original:** Construir $\widehat{S}_{inst,c}, \widehat{S}_{voc,c}$ por separado y derivar $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ con iSTFT y exportación L/R independientes sin postprocesado prohibido.

### 6.4 Salidas y trazabilidad adicional (`report.json`)

Además de `SDV.wav`, `SDI.wav` y trazabilidad base:
- Registrar por rama (`branch_sdv`, `branch_sdi`) y canal: `stat_mode`, `calibration_source`, $\text{ESS}_K$ promedio y mínimo, número de condición medio $\kappa(\widehat{\mathbf{\Omega}}_{\text{reg},c})$, intensidad de encogimiento media $\bar{\delta}_{\text{lw}}$, mapa resumen de incertidumbre epistémica $\hat{u}_c^{\text{epist}}$, pesos promedio $\bar{w}_k$ por subbanda, contadores `stat_fallback_to_prior`, `3ch_negative_variance_detected` y `em_non_converged`, y diagnóstico del residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Demostrado vs. Deducción Matemática vs. Hipótesis para SDV-SDI_SGM

| Aspecto técnico | Demostrado en bibliografía externa | Deducción matemática directa (sin prueba en audio) | Hipótesis propuesta para SDV-SDI_SGM (no probada aún) |
| :--- | :--- | :--- | :--- |
| **Covarianza óptima vs. *Combination Puzzle*** | $\Sigma_e^{-1}\mathbf{1}$ minimiza varianza si $\Sigma_e$ es exacta (Bates & Granger, 1969), pero en muestras finitas/colineales empeora fuera de muestra (Timmermann, 2006); Ledoit-Wolf (2004) condiciona $\widehat{\Sigma}$. | En $\Delta_K$, el encogimiento hacia $I_K$ o $\pi_k$ acota la norma de $\mathbf{w}$ y evita pesos negativos que sacarían las máscaras de $[0,1]$. | El GLS regularizado con descuento de redundancia ($\widehat{\mathbf{R}}_{\text{reg},c}$) **podría** proteger un modelo minoritario diverso frente a $K-1$ variantes redundantes *(requiere Experimento D1–D2)*. |
| **Identificabilidad sin referencia limpia** | 3CH (Grubbs, 1948; Gray & Allan, 1974) y EM/CRH (Raykar et al., 2010; Li et al., 2014) estiman fiabilidad sin etiquetas solo bajo independencia condicional / no correlación de errores. | Las diferencias pareadas cancelan $S_c$ ($\mathbf{D}_c = \mathbf{P}_{\mathbf{1}^\perp}\mathbf{e}_c$, rango $\le K-1$), dejando inobservable el error común paralelo a $\mathbf{1}$. | Restringir la inferencia ciega a correlación de redundancia y *priors* acotados evitará falsas certezas de fiabilidad sobre errores compartidos *(pendiente de verificación)*. |
| **BMA vs. *Bayesian Predictive Stacking*** | BMA colapsa hacia 1 modelo en $\mathcal{M}$-abierto; *Stacking* con LOO preserva complementariedad (Yao et al., 2018). | Con *prior* $\sigma_0^2 < \infty$, la media posterior Bayesiana se encoge suavemente hacia $\mu_0$ ante alta incertidumbre. | Usar *Stacking* en calibración *offline* $\mathcal{D}_{\text{cal}}$ **podría** producir $\boldsymbol{\pi}(b)$ más estables que OLS no regularizado *(pendiente Experimento D2)*. |
| **Wiener / LGM vs. calidad perceptual** | En LGM de audio, MMSE equivale a Wiener multicanal (Nugraha et al., 2016; Vincent et al., 2018; Uhlich et al., 2017); métricas cuadráticas difieren de calidad perceptual (Torcoli et al., 2021). | Atenuar por varianza inter-modelo reduce amplitud en regiones con dispersión $|\widehat{Y}_k - \bar{Y}|^2 > 0$. | La atenuación posterior tipo Wiener sobre dispersión **podría** dañar colas de reverberación tenue si $G_{\min}$ es bajo *(hipótesis de riesgo a verificar en D3)*. |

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

## 8. Etapa 8 — Estado preliminar, limitaciones y cuestiones abiertas (No aprobada)

### 8.1 Estado administrativo y técnico actual

- **Estado documental:** **`en investigación`** *(versión documental inicial de Investigación 4; **no aprobada documentalmente**, sujeta a auditoría técnica independiente y revisión final del usuario conforme a la Opción C)*.
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

### 8.2 Limitaciones estructurales y cuestiones abiertas

1. **Inobservabilidad del error común en inferencia ciega:** Ningún método estadístico sin referencia limpia puede detectar cuándo *todos* los modelos del conjunto comparten el mismo error o pierden el mismo detalle musical ($e_k \parallel \mathbf{1}$).
2. **Riesgo persistente contra minorías en ausencia de redundancia medible:** Si los modelos que omiten un detalle fino son suficientemente distintos entre sí (por ejemplo, diferentes errores de fase en otros bins), el descuento por correlación puede no bastar para proteger al único modelo que conservó el detalle minoritario.
3. **Dependencia de representatividad en el Submodo Calibrado ($\mathcal{D}_{\text{cal}}$):** Cualquier $\widehat{\Sigma}_e(b)$ o peso de *Bayesian Stacking* aprendido en un género o catálogo puede degradarse en mezclas con instrumentación, reverberación o densidad distinta (*domain shift*).
4. **Brecha entre optimalidad $L_2$ (varianza mínima) y audición musical:** Que una combinación lineal minimice MSE o *log-score* no garantiza que su timbre, ataque transitorio o cola reverberante resulte preferible a una simple media aritmética (Inv. 1) o a un consenso adaptativo por contexto (Inv. 3).
5. **Parámetros explícitamente pendientes de calibración experimental (D1–D3):** Requieren pruebas controladas futuras: $\delta_{\text{lw}}$, $\sigma_{\min}^2$, $w_{\min}$, $\gamma_{\text{prior}}$, $\sigma_0^2(b)$, $\nu_0$, $\eta_{\text{floor}}$, $G_{\min}$, $\gamma_w$, $E_{\text{floor}}$, $\tau_{\text{unc}}$, $T_{\text{win\_sec}}$ y `max_cov_cond`.

---

## 9. Bibliografía y fuentes consultadas

1. **Bates, J. M., & Granger, C. W. J. (1969).** *The Combination of Forecasts.* Operational Research Quarterly, 20(4), 451–468.
2. **Dawid, A. P., & Skene, A. M. (1979).** *Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm.* Journal of the Royal Statistical Society: Series C (Applied Statistics), 28(1), 20–28.
3. **Granger, C. W. J., & Ramanathan, R. (1984).** *Improved Methods of Combining Forecasts.* Journal of Forecasting, 3(2), 197–204.
4. **Gray, J. E., & Allan, D. W. (1974).** *A Method for Estimating the Frequency Stability of an Individual Oscillator.* Proceedings of the 28th Annual Symposium on Frequency Control, pp. 243–246.
5. **Grubbs, F. E. (1948).** *On Estimating Precision of Measuring Instruments and Product Variability.* Journal of the American Statistical Association, 43(242), 243–264.
6. **Hoeting, J. A., Madigan, D., Raftery, A. E., & Volinsky, C. T. (1999).** *Bayesian Model Averaging: A Tutorial.* Statistical Science, 14(4), 382–417.
7. **Kendall, A., & Gal, Y. (2017).** *What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?* Advances in Neural Information Processing Systems (NeurIPS 2017), 30.
8. **Ledoit, O., & Wolf, M. (2004).** *A well-conditioned estimator for large-dimensional covariance matrices.* Journal of Multivariate Analysis, 88(2), 365–411.
9. **Li, Q., Li, Y., Gao, J., Zhao, B., Fan, W., & Han, J. (2014).** *Resolving Conflicts in Heterogeneous Data by Truth Discovery and Source Reliability Estimation.* Proceedings of the 2014 ACM SIGMOD International Conference on Management of Data, pp. 1187–1198.
10. **Nugraha, A. A., Liutkus, A., & Vincent, E. (2016).** *Multichannel Audio Source Separation with Deep Neural Networks.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(10), 1652–1664.
11. **Parisi, F., Strino, F., Nadler, B., & Kluger, Y. (2014).** *Ranking and combining multiple predictors without labeled data.* Proceedings of the National Academy of Sciences (PNAS), 111(4), 1253–1258 (https://doi.org/10.1073/pnas.1219097111).
12. **Raykar, V. C., Yu, S., Zhao, L. H., Hermosillo Valadez, G., Florin, C., Bogoni, L., & Moy, L. (2010).** *Learning From Crowds.* Journal of Machine Learning Research (JMLR), 11, 1297–1322.
13. **Timmermann, A. (2006).** *Forecast Combinations.* En G. Elliott, C. W. J. Granger, & A. Timmermann (Eds.), *Handbook of Economic Forecasting*, Vol. 1, pp. 135–196. Elsevier.
14. **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 29, 1530–1541.
15. **Uhlich, S., Porcu, M., Giron, F., Enenkl, M., Kemp, T., Takahashi, N., & Mitsufuji, Y. (2017).** *Improving Music Source Separation Based on Deep Neural Networks Through Data Augmentation and Network Blending.* IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2017), pp. 261–265.
16. **Vincent, E., Virtanen, T., & Gannot, S. (Eds.) (2018).** *Audio Source Separation and Speech Enhancement.* John Wiley & Sons.
17. **Yao, Y., Vehtari, A., Simpson, D., & Gelman, A. (2018).** *Using Stacking to Average Bayesian Predictive Distributions.* Bayesian Analysis, 13(3), 917–1007.

---
*Documento inicial de Investigación 4 (`en investigación`; no aprobada documentalmente, no ejecutado, no evaluado auditivamente, no implementado) conforme a la Opción C del Plan Maestro.*

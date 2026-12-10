# Investigación 5 — Fusiones específicas para audio

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 5 — Fusiones específicas para audio  
**Estado:** **`aprobado documentalmente`** *(cierre documental aprobado tras auditoría técnica independiente `READY_FOR_DOCUMENTARY_APPROVAL` y confirmación formal del usuario; hallazgos **H5-01 a H5-08** resueltos; **no ejecutado**, **no evaluado** auditivamente, **no implementado**)*  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, principios invariables y límites de esta etapa

De acuerdo con la **Estrategia Opción C** (Sección 3), el **Principio arquitectónico invariable** (Sección 2) y los **Límites y controles** (Sección 10) del Plan maestro:

1. **Principios invariables del proyecto SDV-SDI:**
   - **Derivación directa desde el Mix Original:**
     $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
   - **Independencia de ramas:** el consenso instrumental (`branch_sdv`) y el consenso vocal (`branch_sdi`) pueden emplear conjuntos de modelos, cardinalidades ($K_{inst}, K_{voc}$), representaciones y operadores de fusión distintos.
   - **No complementariedad forzada:** no se exige $M_{inst} + M_{voc} = 1$ ni reconstrucción exacta $SDV + SDI = Mix$.
   - **Procesamiento estéreo independiente L/R:** toda operación temporal, espectral, de máscara o de ratio se calcula por separado para el canal izquierdo ($L$) y el derecho ($R$); se prohíbe el *downmix* mono o el intercambio destructivo entre canales.
   - **Protección de detalles musicales minoritarios legítimos:** la fusión no debe destruir automáticamente respiraciones, consonantes/sibilantes, colas de reverberación, transitorios ni texturas suaves que solo un subconjunto minoritario (o un único modelo diverso) haya preservado.
2. **Límites estrictos respetados:**
   - Trabajo **exclusivamente documental**: **no** se implementan motores, **no** se ejecutan separaciones, **no** se procesa ni modifica audio real, **no** se alteran motores archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2) y **no** se declara ningún método o representación ganadora.
   - Toda afirmación procedente de literatura externa se separa explícitamente de las derivaciones matemáticas, deducciones técnicas, hipótesis experimentales y aspectos aún no determinables.

---

## 1. Etapa 1 — Investigación documental, fundamentos matemáticos y familias de fusión

### 1.1 Revisión crítica de la bibliografía científica verificada

A continuación se revisan las publicaciones fundamentales que sustentan el análisis de fusiones específicas para audio, distinguiendo lo demostrado en su dominio original de sus limitaciones al trasladarlas a **SDV-SDI_SGM**:

1. **Fusión de estimaciones heterogéneas en separación de audio y música:**
   - **Jaureguiberry, X., Vincent, E., & Richard, G. (2016).** *Fusion Methods for Speech Enhancement and Audio Source Separation.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(7), 1266–1279. DOI: [10.1109/TASLP.2016.2553441](https://doi.org/10.1109/TASLP.2016.2553441).
     - *Demostrado en la fuente:* Compara combinación lineal estática, promediado Bayesiano de modelos y pesos variantes en el tiempo estimados mediante DNN en tareas de extracción de voz cantada y mejora de habla, mostrando mejoras de SDR frente al mejor modelo individual en sus condiciones experimentales.
     - *Limitación para SDV-SDI:* Los pesos dinámicos supervisados requieren entrenamiento con fuentes limpias de referencia y no evalúan la sustracción independiente $Mix - \widehat{S}$ ni la preservación de reverberación estéreo L/R.
   - **Grais, E. M., Roma, G., Simpson, A. J. R., & Plumbley, M. D. (2016).** *Combining Mask Estimates for Single Channel Audio Source Separation Using Deep Neural Networks.* Interspeech 2016. DOI: [10.21437/Interspeech.2016-216](https://doi.org/10.21437/Interspeech.2016-216).
     - *Demostrado en la fuente:* Contrasta máscaras binarias (menor interferencia residual a costa de mayor distorsión musical) frente a máscaras suaves (mayor naturalidad, menor distorsión, mayor residuo), combinando estimaciones en escenario monoaural mediante DNN.
     - *Limitación para SDV-SDI:* Monoaural y dependiente de red entrenada de fusión; no resuelve la coherencia estéreo L/R ni el enmascaramiento no supervisado sin referencias limpias.
   - **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR Workshop on Music Demixing (MDX 2021). URL: [https://arxiv.org/abs/2112.03752](https://arxiv.org/abs/2112.03752); **Mitsufuji, Y., Fabbro, G., Uhlich, S., Stöter, F.-R., Défossez, A., Kim, M., Choi, W., Yu, C.-Y., & Cheuk, K.-W. (2021).** *Music Demixing Challenge 2021.* Frontiers in Signal Processing. DOI: [10.3389/frsip.2021.808395](https://doi.org/10.3389/frsip.2021.808395); y **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).** *Benchmarks and Leaderboards for Sound Demixing Tasks.* DOI: [10.48550/arXiv.2305.07489](https://doi.org/10.48550/arXiv.2305.07489).
     - *Evidencia experimental publicada (bajo su configuración concreta):* En sus conjuntos experimentales específicos (*benchmarks* MUSDB18 / MDX21 / SDX23, con arquitecturas concretas y métrica SDR), estos trabajos reportan casos en los que combinar un modelo en dominio temporal con modelos espectrales supera en SDR medio a los modelos individuales evaluados en dicho entorno.
     - *Distinción entre posibilidad teórica, evidencia particular e hipótesis:* Que en *Danna-Sep* u otros ensambles publicados una combinación concreta haya mejorado el SDR **no** implica una garantía universal de que cualquier combinación de estimaciones *waveform* y espectrales supere automáticamente a cada componente individual. La complementariedad temporal/espectral es una **posibilidad teórica**, los resultados de *Danna-Sep* constituyen **evidencia experimental particular** bajo sus condiciones de ensayo, y que dicha combinación beneficie a **SDV-SDI** bajo sustracción al Mix Original sigue siendo una **hipótesis pendiente de verificación** en audio real.

2. **Representaciones de enmascaramiento (IBM, IRM, PSM, CRM) y filtrado de Wiener:**
   - **Wang, Y., Narayanan, A., & Wang, D. L. (2014).** *On Training Targets for Supervised Speech Separation.* IEEE/ACM TASLP, 22(12), 1849–1858. DOI: [10.1109/TASLP.2014.2352935](https://doi.org/10.1109/TASLP.2014.2352935); y **Wang, D. L., & Chen, J. (2018).** *Supervised Speech Separation Based on Deep Learning: An Overview.* IEEE/ACM TASLP, 26(10), 1702–1726. DOI: [10.1109/TASLP.2018.2842159](https://doi.org/10.1109/TASLP.2018.2842159).
     - *Demostrado en las fuentes:* Formalizan las propiedades de la Máscara Binaria Ideal (IBM), la Máscara de Razón Ideal (IRM) y el filtrado espectral real en habla, estableciendo que IRM preserva mejor la calidad perceptual y reduce el ruido musical respecto a IBM, pero no corrige errores cuando la fase de la fuente difiere sustancialmente de la fase de la mezcla.
   - **Erdogan, H., Hershey, J. R., Watanabe, S., & Le Roux, J. (2015).** *Phase-Sensitive and Recognition-Boosted Speech Separation Using Deep Recurrent Neural Networks.* IEEE ICASSP 2015, pp. 708–712. DOI: [10.1109/ICASSP.2015.7178061](https://doi.org/10.1109/ICASSP.2015.7178061).
     - *Demostrado en la fuente:* Introduce la Máscara Sensible a la Fase (*Phase-Sensitive Mask*, PSM $= \operatorname{Re}(S X^*)/|X|^2 = (|S|/|X|)\cos(\theta_S - \theta_X)$), demostrando que minimizar el error complejo con fase del Mix produce un factor óptimo proporcional a $\cos\Delta\theta$, truncado típicamente al intervalo real positivo (o $[0, 1]$) cuando no se modela la componente en cuadratura.
     - *Limitación para SDV-SDI:* Al proyectar solo sobre la dirección de $X_c(t,f)$, descarta la componente ortogonal en cuadratura $\operatorname{Im}(\widehat{S}\cdot X^*)$, lo que atenúa reconstrucciones legítimas cuando voz e instrumento presentan desfase significativo en la mezcla.
   - **Williamson, D. S., Wang, Y., & Wang, D. L. (2016).** *Complex Ratio Masking for Monaural Speech Separation.* IEEE/ACM TASLP, 24(3), 483–492. DOI: [10.1109/TASLP.2015.2512042](https://doi.org/10.1109/TASLP.2015.2512042).
     - *Demostrado en la fuente:* Define la Máscara de Razón Compleja (*Complex Ideal Ratio Mask*, cIRM = $\widehat{S}/X$ en $\mathbb{C}$), permitiendo reconstruir simultáneamente magnitud y rotación de fase respecto a la mezcla (incluyendo ratios reales $>1$ y parte imaginaria en cuadratura) mediante compresión acotada (p. ej. $\tanh$).
     - *Limitación para SDV-SDI:* Si los modelos externos entregan PCM/WAV en lugar de máscaras nativas, estimar un ratio complejo estable $\widehat{S}_k / X$ se vuelve numéricamente inestable cuando $|X_c(t,f)| \to 0$.
   - **Liutkus, A., FitzGerald, D., Rafii, Z., Pardo, B., & Daudet, L. (2014).** *Kernel Additive Models for Source Separation.* IEEE TSP, 62(16), 4298–4310. DOI: [10.1109/TSP.2014.2332434](https://doi.org/10.1109/TSP.2014.2332434); **Stöter, F.-R., Liutkus, A., & Ito, N. (2018).** *The 2018 Signal Separation Evaluation Campaign.* LVA/ICA 2018. DOI: [10.1007/978-3-319-93764-9_28](https://doi.org/10.1007/978-3-319-93764-9_28); y **Stöter, F.-R., Uhlich, S., Liutkus, A., & Mitsufuji, Y. (2019).** *Open-Unmix – A Reference Implementation for Music Source Separation.* JOSS, 4(41), 1667. DOI: [10.21105/joss.01667](https://doi.org/10.21105/joss.01667).
     - *Demostrado en las fuentes:* Sistematizan el filtrado $\alpha$-Wiener ($M_j = |\widehat{S}_j|^\alpha / \sum_m |\widehat{S}_m|^\alpha$) como mecanismo de generación de máscaras entre **fuentes competidoras** de una misma mezcla.
     - *Diferenciación y limitación para SDV-SDI:* Debe distinguirse la **generación de máscaras entre fuentes competidoras** (voz vs. acompañamiento, cuyo denominador acoplaría `branch_sdv` y `branch_sdi` forzando $M_{voc} + M_{inst} = 1$ en violación de la Regla Invariable 4) de la **fusión de múltiples modelos que estiman una misma fuente objetivo** dentro de una sola rama. Aunque guardan relación conceptual mediante cocientes normalizados de potencia, no son automáticamente el mismo problema y el consenso de modelos dentro de una rama tampoco resuelve por sí solo los desacuerdos de fase entre modelos.

3. **Consistencia STFT, reconstrucción de fase desde magnitud y arquitecturas multi-dominio:**
   - **Griffin, D. W., & Lim, J. S. (1984).** *Signal estimation from modified short-time Fourier transform.* IEEE TASSP, 32(2), 236–243. DOI: [10.1109/TASSP.1984.1164317](https://doi.org/10.1109/TASSP.1984.1164317); **Le Roux, J., Ono, N., & Sagayama, S. (2008).** *Explicit consistency constraints for STFT spectrograms and their application to phase reconstruction.* SAPA@INTERSPEECH 2008; **Le Roux, J., Kameoka, H., Ono, N., & Sagayama, S. (2010).** *Fast signal reconstruction from magnitude STFT spectrogram based on spectrogram consistency.* DAFx 2010; **Sturmel, N., & Daudet, L. (2011).** *Signal Reconstruction from STFT Magnitude: A State of the Art.* DAFx-11; **Gerkmann, T., Krawczyk-Becker, M., & Le Roux, J. (2015).** *Phase Processing for Single-Channel Speech Enhancement: History and Recent Advances.* IEEE SPM, 32(2), 55–66. DOI: [10.1109/MSP.2014.2369251](https://doi.org/10.1109/MSP.2014.2369251); y **Průša, Z., Balazs, P., & Søndergaard, P. L. (2017).** *A Noniterative Method for Reconstruction of Phase From STFT Magnitude.* IEEE/ACM TASLP, 25(5), 1154–1164. DOI: [10.1109/TASLP.2017.2678166](https://doi.org/10.1109/TASLP.2017.2678166).
     - *Demostrado en las fuentes:* Demuestran que no toda matriz compleja $Z \in \mathbb{C}^{T\times F}$ es la STFT válida de una señal temporal (solo el subespacio consistente $\mathcal{S}(\mathcal{S}^\dagger(Z)) = Z$ lo es), analizan las modificaciones de magnitud que produce iSTFT sobre espectros inconsistentes y formulan métodos de recuperación de fase (Griffin-Lim, LWS, PGHI).
     - *Implicación crítica para SDV-SDI:* Como se detalla en la Sección 1.2.3 y 3.2, reconstruir una fase sintética ciega desde $|\widehat{S}_c|$ mediante Griffin-Lim/PGHI sin referencia respecto a $X_c$ solo optimiza la consistencia interna de la estimación aislada, pero **no conserva el marco de referencia de fase compartido con $Mix_c$** ni garantiza aproximar la fase real $\angle S_c$, degradando gravemente la sustracción $SDV_c = Mix_c - \widehat{S}_{inst,c}$ o $SDI_c = Mix_c - \widehat{S}_{voc,c}$.
   - **Défossez, A. (2021).** *Hybrid Spectrogram and Waveform Source Separation.* ISMIR MDX 2021 Workshop. DOI: [10.48550/arXiv.2111.03600](https://doi.org/10.48550/arXiv.2111.03600); y **Rouard, S., Massa, F., & Défossez, A. (2023).** *Hybrid Transformers for Music Source Separation.* IEEE ICASSP 2023. DOI: [10.1109/ICASSP49357.2023.10096956](https://doi.org/10.1109/ICASSP49357.2023.10096956).
     - *Demostrado en las fuentes:* Prueban el beneficio arquitectónico de procesar en paralelo dominio temporal y espectral dentro de un mismo modelo híbrido (*Hybrid Demucs* / *HT Demucs*), combinando preservación de fase transitoria (onda) con selectividad frecuencial (STFT).
     - *Limitación para SDV-SDI:* En nuestro proyecto los modelos externos se combinan *post-hoc* a partir de sus salidas reconstruidas, no dentro de un entrenamiento conjunto extremo a extremo.
   - **Vincent, E., Gribonval, R., & Févotte, C. (2006).** *Performance measurement in blind audio source separation.* IEEE TASLP, 14(4), 1462–1469. DOI: [10.1109/TSA.2005.858005](https://doi.org/10.1109/TSA.2005.858005); y **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM TASLP, 29, 1530–1541.
     - *Demostrado en las fuentes:* Formalizan las métricas BSSEval (SDR/SIR/SAR) y evidencian que ninguna métrica energética objetiva equivale universalmente a la calidad perceptual percibida por oyentes humanos.

---

### 1.2 Análisis matemático de las 7 familias de fusión y sus relaciones reales

Sean $c \in \{L, R\}$ un canal estéreo independiente, $x_c(n) \in \mathbb{R}^N$ el canal del Mix Original con STFT común $X_c(t,f) = \mathcal{S}\{x_c\}(t,f) \in \mathbb{C}$, y $\{\hat{s}_{k,c}(n)\}_{k=1}^K$ las $K$ estimaciones acreditadas (todas correspondientes a la misma rama objetivo: instrumental para `branch_sdv` o vocal para `branch_sdi`), con sus respectivas STFT sobre una rejilla común $\widehat{S}_{k,c}(t,f) = \mathcal{S}\{\hat{s}_{k,c}\}(t,f) = A_{k,c}(t,f) e^{j\phi_{k,c}(t,f)}$.

> **Distinción conceptual obligatoria sobre tiempo y fase:**  
> - **Alineación temporal:** la estimación $\hat{s}_{k,c}(n)$ corresponde a las mismas muestras $n$ y al mismo origen temporal que el Mix Original $x_c(n)$ (sin desplazamiento ni truncamiento).  
> - **Referencia de fase:** las fases $\angle \widehat{S}_{k,c}(t,f)$ y $\angle X_c(t,f)$ están expresadas sobre el mismo sistema temporal y la misma rejilla STFT (idénticos $n_{\text{fft}}$, *hop*, ventana y origen).  
> - **Exactitud de fase:** la fase estimada $\angle \widehat{S}_c(t,f)$ representa correctamente la fase verdadera de la fuente original aislada $\angle S_c(t,f)$.  
> Cumplir alineación temporal y compartir marco de referencia de fase **no equivale** a que $\angle \widehat{S}_c$ coincida con $\angle X_c$, ni garantiza que la fase estimada sea exacta respecto a $\angle S_c$.

#### 1. Fusión de señales en el dominio temporal (*Waveform Fusion*)
- **Definición matemática:**
  $$\hat{s}_c^{\text{wave}}(n) = \sum_{k=1}^K w_{k,c}(n)\,\hat{s}_{k,c}(n), \qquad w_{k,c}(n) \ge 0,\quad \sum_{k=1}^K w_{k,c}(n) = 1$$
  (típicamente con pesos globales constantes $w_{k,c}$ o suaves por bloques macro $T_{\text{block}}$).
- **Propiedad de linealidad y equivalencia restringida con STFT complejo:**
  Por linealidad de la transformada de Fourier de tiempo corto $\mathcal{S}\{\cdot\}$, **únicamente cuando los pesos son constantes en tiempo** ($w_{k,c}(n) = w_{k,c}$):
  $$\mathcal{S}\!\left\{\sum_{k=1}^K w_{k,c}\,\hat{s}_{k,c}\right\}(t,f) = \sum_{k=1}^K w_{k,c}\,\widehat{S}_{k,c}(t,f)$$
  En ese caso estricto, fusionar en onda y fusionar en STFT complejo son matemáticamente equivalentes y producen un espectro **100% consistente** sin pérdida de reconstrucción. En cambio, si los pesos varían muestra a muestra ($w_{k,c}(n)$) o por frecuencia ($w_{k,c}(t,f)$), **la equivalencia desaparece**.
- **Cancelación constructiva/destructiva y efecto peine:**
  Si una entrada $\hat{s}_{2,c}(n)$ presenta un desplazamiento $\Delta n$ muestras respecto a $\hat{s}_{1,c}(n)$ (o desfase espectral local $\Delta\phi(f)$), la magnitud resultante en frecuencia $\omega$ verifica:
  $$\big|w_1 \widehat{S}_1(\omega) + w_2 \widehat{S}_2(\omega)\big|^2 = w_1^2 A_1^2 + w_2^2 A_2^2 + 2 w_1 w_2 A_1 A_2 \cos(\Delta\phi(\omega))$$
  Cuando $\Delta\phi(\omega) = -\omega\Delta n$ alcanza $(2m+1)\pi$, se produce una muesca de cancelación destructiva (*comb filtering*). Por ejemplo, a $f_s = 44\,100\text{ Hz}$, un desajuste de apenas $\Delta n = 2$ muestras genera su primera cancelación severa a $f = \frac{f_s}{2\Delta n} = 11\,025\text{ Hz}$, erosionando brillo, consonantes sibilantes y aire vocal.
- **Limitación para detalles minoritarios:** Si $w_k$ es global y uniforme, un detalle presente en $1$ de $K$ modelos queda atenuado a $1/K$ de su amplitud ($\approx -6\text{ dB}$ si $K=2$, $-12\text{ dB}$ si $K=4$) sin poder reforzarlo selectivamente en su subbanda.

#### 2. Fusión de espectros complejos (*Complex STFT Fusion*)
- **Definición matemática:**
  $$\widehat{S}_c^{\text{cpx}}(t,f) = \sum_{k=1}^K w_{k,c}(t,f)\,\widehat{S}_{k,c}(t,f), \qquad \hat{s}_c^{\text{cpx}} = \mathcal{S}^\dagger\!\big\{\widehat{S}_c^{\text{cpx}}\big\}$$
  con $w_{k,c}(t,f) \ge 0$ y $\sum_{k=1}^K w_{k,c}(t,f) = 1$ (pesos reales convexos para evitar rotaciones arbitrarias de fase).
- **Cancelación y comportamiento de fase por celda $(t,f)$:**
  La magnitud compleja resultante cumple la identidad geométrica:
  $$\big|\widehat{S}_c^{\text{cpx}}(t,f)\big| = \sqrt{\sum_{k=1}^K w_{k,c}^2 A_{k,c}^2 + 2\sum_{1\le k<j\le K} w_{k,c} w_{j,c} A_{k,c} A_{j,c} \cos\big(\phi_{k,c} - \phi_{j,c}\big)} \le \sum_{k=1}^K w_{k,c} A_{k,c}$$
  - *Ventaja potencial:* Si $K-1$ modelos estiman un artefacto incoherente en fase aleatoria y preservan fase coherente en la señal útil, la componente incoherente se atenúa mientras la útil suma constructivamente.
  - *Riesgo:* En altas frecuencias, armónicos inestables o colas de reverberación difusa donde distintos modelos (especialmente arquitecturas *waveform* vs. espectrales) reconstruyen fases con $|\phi_{k,c} - \phi_{j,c}| > \pi/2$, la suma compleja atenúa contenido musical legítimo por debajo de la media de sus magnitudes, produciendo timbre apagado o pérdida de aire/ambiente.
- **Inconsistencia STFT tras ponderación tiempo-frecuencia (Le Roux et al., 2008/2010):**
  El operador de análisis $\mathcal{S}: \mathbb{R}^N \to \mathbb{C}^{T\times F}$ es redundante (para solapamientos típicos $\ge 50\%$). Solo un subespacio estricto $\operatorname{Im}(\mathcal{S}) \subset \mathbb{C}^{T\times F}$ corresponde a STFTs realizables por una señal temporal real. Mientras una STFT **sin modificar** es exactamente invertible ($\mathcal{S}^\dagger(\mathcal{S}(x_c)) = x_c$) bajo condición NOLA, cobertura completa y parámetros compatibles, al multiplicar cada modelo por pesos dependientes de $(t,f)$ el espectrograma fusionado $\widehat{S}_c^{\text{cpx}}$ **abandona en general $\operatorname{Im}(\mathcal{S})$**; al aplicar la iSTFT ($\mathcal{S}^\dagger$), la proyección ortogonal $\mathcal{P}_{\text{STFT}} = \mathcal{S}\circ\mathcal{S}^\dagger$ redistribuye energía entre tramas vecinas y modifica las amplitudes reconstruidas ($|\mathcal{S}(\hat{s}_c^{\text{cpx}})| \neq |\widehat{S}_c^{\text{cpx}}|$), pudiendo introducir suavizado de ataques o pre-eco, especialmente si $w_{k,c}(t,f)$ varía bruscamente.

#### 3. Fusión de magnitudes espectrales (*Magnitude Fusion*)
- **Definición matemática:**
  Combina únicamente los módulos $A_{k,c}(t,f) = |\widehat{S}_{k,c}(t,f)|$ mediante media aritmética ($p=1$), media de potencia ($p=2$, equivalente a promediar espectros de potencia / PSD $A_{k,c}^2$), norma $L_p$ generalizada o media geométrica:
  $$\widehat{A}_c^{(p)}(t,f) = \left(\sum_{k=1}^K w_{k,c}(t,f)\,A_{k,c}(t,f)^p\right)^{1/p} \quad (p > 0), \qquad \widehat{A}_c^{\text{geom}}(t,f) = \prod_{k=1}^K \big(A_{k,c}(t,f) + \varepsilon\big)^{w_{k,c}(t,f)}$$
- **Diferencia física respecto a la fusión compleja:**
  Por la desigualdad triangular, $\widehat{A}_c^{(1)}(t,f) \ge \big|\widehat{S}_c^{\text{cpx}}(t,f)\big|$ siempre. La fusión de magnitudes **evita la cancelación destructiva entre modelos con desfases locales**, conservando la envolvente energética cuando dos arquitecturas difieren en fase. Sin embargo, **requiere asignar explícitamente una fase $\hat{\phi}_c(t,f)$** para sintetizar audio temporal $\widehat{S}_c = \widehat{A}_c e^{j\hat{\phi}_c}$, abriendo tres alternativas con limitaciones muy distintas para SDV-SDI:
  1. **Usar la fase del Mix Original ($\hat{\phi}_c = \angle X_c$):** Adopta una **referencia de fase** común y estable respecto a $Mix_c$ sin costes iterativos, pero **no garantiza exactitud de fase** ($\angle X_c \neq \angle S_c$ cuando la fuente competidora tiene energía y fase distinta en ese bin), lo que introduce distorsión de fase o *roughness* en $\widehat{S}_c$ y error residual en la resta cuando hay solapamiento intenso.
  2. **Usar la fase de la suma compleja ponderada ($\hat{\phi}_c = \angle \sum_{k=1}^K w_k \widehat{S}_{k,c}$):** Conserva la fase propia resultante de las estimaciones complejas en el mismo sistema temporal/rejilla que la mezcla (sin imponer igualdad con $\angle X_c$, aunque sin garantizar por ello exactitud respecto a $\angle S_c$); además, en celdas donde los fasores se cancelan ($|\sum w_k \widehat{S}_{k,c}| \to 0$), el ángulo queda mal condicionado y sufre saltos abruptos de fase (*phase clicks*).
  3. **Reconstrucción de fase desde magnitud (Griffin-Lim 1984 / LWS 2010 / PGHI 2017):** Restaura consistencia interna entre $\widehat{A}_c$ y las derivadas de fase de $\hat{\phi}_c$ para escucha aislada de $\widehat{S}_c$, pero al no imponer un marco de referencia de fase respecto a $X_c$ puede introducir derivas locales o globales de fase respecto a $Mix_c$ y $S_c$. Al calcular $SDV_c = Mix_c - \widehat{S}_{inst,c}$, esa pérdida de referencia común impide cancelar correctamente los armónicos en el Mix, produciendo residuos o refuerzos espurios; por ello resulta **inadecuada sin restricción de coherencia temporal/referencia con $X_c$** para sustracción directa.

#### 4. Fusión de máscaras binarias (*Binary Mask Fusion*)
- **Definición matemática:**
  Partiendo de máscaras binarias $M_{k,c}^{\text{bin}}(t,f) \in \{0, 1\}$ (nativas o umbralizadas desde $M_{k,c}^{(mag)} \ge \theta_k$ o $M_{k,c}^{(proj)} \ge \theta_k$):
  - *Votación ponderada con umbral $\tau \in (0, 1]$:*
    $$M_c^{\text{bin}}(t,f) = \mathbb{I}\!\left[\sum_{k=1}^K w_{k,c}(t,f)\,M_{k,c}^{\text{bin}}(t,f) \ge \tau\right]$$
  - Casos extremos: **intersección (AND)** si $\tau = 1$ ($\min_k M_{k,c}^{\text{bin}}$) y **unión (OR)** si $\tau \le \min_k w_{k,c}$ ($\max_k M_{k,c}^{\text{bin}}$).
- **Consecuencias acústicas en música:**
  - En habla limpia con bajo solapamiento espectral, IBM reduce la interferencia residual (Wang et al., 2014; Grais et al., 2016). En música polifónica densa, donde voz e instrumentos comparten continuamente celdas $(t,f)$, la binarización introduce escalones de $0 \leftrightarrow 1$ entre celdas vecinas cuya respuesta al impulso en iSTFT genera artefactos tonales tipo burbujeo (*musical noise*), bordes ásperos y pérdida severa de colas de reverberación (cuya razón local cae por debajo de $0.5$).
  - En votación mayoritaria ($\tau = 0.5$), cualquier detalle musical minoritario preservado por $1$ solo modelo queda borrado sistemáticamente a $0$. Por el contrario, una unión (OR) sobre estimaciones ruidosas deja pasar todo falso positivo de cualquier modelo.

#### 5. Fusión de máscaras suaves (*Soft Mask Fusion*)
- **Definición matemática:**
  $$M_c^{\text{soft}}(t,f) = \sum_{k=1}^K w_{k,c}(t,f)\,M_{k,c}(t,f) \in [0, 1], \qquad \widehat{S}_c^{\text{mask}}(t,f) = M_c^{\text{soft}}(t,f)\cdot X_c(t,f)$$
  donde $M_{k,c}(t,f) \in [0, 1]$ puede provenir de máscaras nativas o de máscaras implícitas extraídas desde WAV respecto al Mix Original: $M_{k,c}^{(mag)}$ (razón de magnitudes acotada) o $M_{k,c}^{(proj)}$ (proyección en fase sobre $X_c$), documentadas en Investigación 1.
- **Diferencia real entre fusionar señales y fusionar máscaras:**
  1. Por distributividad, $\big(\sum w_k M_{k,c}\big) X_c = \sum w_k (M_{k,c} X_c)$. Esto **no equivale** a fusionar estimaciones complejas $\sum w_k \widehat{S}_{k,c}$, porque $M_{k,c} \in [0, 1]$ obliga a que todas las contribuciones adopten **la fase de $X_c$ como aproximación** ($\angle \widehat{S}_c = \angle X_c$) y tengan magnitud $\le |X_c|$, sin modelar rotaciones de fase propias de la fuente.
  2. *Ventaja:* Al fijar una referencia de fase común en $\angle X_c$, elimina cancelaciones destructivas por discrepancias de fase inter-modelo ($\Delta\phi_{kj} = 0$) y mantiene acotada la energía respecto al Mix en cada celda.
  3. *Limitaciones:* Usar $\angle X_c$ **no recupera exactamente $\angle S_c$** cuando las fuentes interfieren con desfase en el Mix (ni $M^{(mag)}$ ni $M^{(proj)}$ pueden generar ganancias $>1$ o componente en cuadratura). Además, cualquier máscara tiempo-frecuencia variable $M_c^{\text{soft}}(t,f)$ aplicada sobre $X_c$ puede producir un espectrograma $M_c^{\text{soft}} \cdot X_c \notin \operatorname{Im}(\mathcal{S})$ inconsistente con una señal temporal realizable —incluso cuando $M_c^{\text{soft}}(t,f)$ varía suavemente—, dependiendo la magnitud de la discrepancia de la máscara, la ventana, el *hop* y la señal.

#### 6. Fusión mediante ratios y log-ratios (*Ratio & Log-Ratio Fusion*)
Aunque a menudo se confunden con las máscaras suaves $[0,1]$, los ratios no acotados y los log-ratios constituyen familias matemáticas distintas:
- **6a. Ratios reales/complejos respecto al Mix sin recorte previo a $[0,1]$:**
  - *Ratio de magnitud no acotado:* $r_{k,c}^{(mag)}(t,f) = \frac{|\widehat{S}_{k,c}(t,f)|}{|X_c(t,f)| + \varepsilon_{\text{den}}}$. Permite capturar casos legítimos donde una fuente supera la magnitud de la mezcla por cancelación previa con otro stem ($r > 1$), antes de aplicar un techo acotado final $r_{\max} \ge 1$ tras la combinación.
  - *Ratio complejo (cIRM implícito) / proyección no acotada:* $R_{k,c}(t,f) = \frac{\widehat{S}_{k,c}(t,f) X_c^*(t,f)}{|X_c(t,f)|^2 + \varepsilon_{\text{den}}} \in \mathbb{C}$, equivalente a $\widehat{S}_{k,c}/X_c$ estabilizado (Williamson et al., 2016). Su parte real proyecta y admite valores $< 0$ o $> 1$; su parte imaginaria representa la componente en cuadratura. Si $\varepsilon_{\text{den}}$ es pequeño y $|X_c| \to 0$, $R_{k,c}$ sufre explosión numérica; por ello suele combinarse con compresión acotada (p. ej. $\tanh(\kappa R)$) o compuerta de energía $|X_c|^2 > E_{\text{floor}}$.
  - *Ratio relativo entre stems (tipo $\alpha$-Wiener interno):* $r_{k,c}^{(\alpha)} = \frac{|\widehat{S}_{\text{obj},k,c}|^\alpha}{|\widehat{S}_{\text{obj},k,c}|^\alpha + |\widehat{S}_{\text{comp},k,c}|^\alpha + \varepsilon}$. Corresponde conceptualmente al reparto de energía entre **fuentes competidoras** dentro de un mismo modelo $k$ (problema distinto a la fusión de $K$ modelos que estiman una **misma** fuente objetivo, aunque ambos utilicen razones normalizadas). Requiere que cada modelo entregue ambos stems y, si se acoplara un denominador común entre `branch_sdv` y `branch_sdi`, introduciría complementariedad forzada; por ello no debe acoplar ambas ramas.
- **6b. Fusión en dominio logarítmico (*Log-Ratio* y *Logit-Mask*):**
  - *Log-ratio de magnitudes/razones:*
    $$\ell_{k,c}(t,f) = \log\!\left(\frac{\max(|\widehat{S}_{k,c}(t,f)|,\ \varepsilon_{\text{num}})}{\max(|X_c(t,f)|,\ \varepsilon_{\text{den}})}\right), \qquad \bar{\ell}_c(t,f) = \sum_{k=1}^K w_{k,c}(t,f)\,\ell_{k,c}(t,f)$$
    $$M_c^{\text{geom}}(t,f) = \operatorname{clip}\!\big(\exp(\bar{\ell}_c(t,f)),\ 0,\ M_{\max}\big) = \operatorname{clip}\!\left(\prod_{k=1}^K r_{k,c}(t,f)^{w_{k,c}(t,f)},\ 0,\ M_{\max}\right)$$
  - *Logit / Log-odds de máscaras suaves acotadas ($M_{k,c}^{\text{clamp}} = \operatorname{clip}(M_{k,c}, \varepsilon_{\text{floor}}, 1-\varepsilon_{\text{floor}})$):*
    $$\eta_{k,c}(t,f) = \log\!\left(\frac{M_{k,c}^{\text{clamp}}}{1 - M_{k,c}^{\text{clamp}}}\right), \qquad M_c^{\text{logit}}(t,f) = \sigma\!\left(\sum_{k=1}^K w_{k,c}(t,f)\,\eta_{k,c}(t,f)\right)$$
- **Por qué *ratio lineal* y *log-ratio* NO son equivalentes (propiedad AM–GM y riesgo de veto silencioso):**
  - Por la desigualdad aritmético-geométrica, para $r_k \ge 0$ y $\sum w_k = 1$, $\prod_k r_k^{w_k} \le \sum_k w_k r_k$ (igualdad solo si todos los $r_k$ son iguales).
  - En log-ratio (media geométrica), si **un único modelo** estima $r_k \to 0$ en una consonante débil, respiración o cola de reverberación mientras los otros $K-1$ la preservan ($r_j \approx 0.7$), $\exp(\bar{\ell}_c) \to 0$ (**veto multiplicativo** del modelo más agresivo sobre todos los demás) salvo que $\varepsilon_{\text{num}} / \varepsilon_{\text{floor}}$ sea suficientemente alto.
  - En `logit`, ocurre doble saturación simétrica: tanto $M_k \to 0$ como $M_k \to 1$ ejercen peso extremo hacia los extremos ($\eta_k \to \pm\infty$), por lo que su comportamiento depende fuertemente del piso $\varepsilon_{\text{floor}}$ elegido.
  - En regiones de baja energía ($|X_c(t,f)|^2 \le E_{\text{floor}}$), los cocientes sin compuerta amplifican ruido numérico de los modelos WAV; se requiere tratamiento determinista seguro específico de la representación (asignando máscara/ratio $0$ o conmutando directamente a la combinación compleja/temporal $\sum w_k \widehat{S}_{k,c}$ en esa celda sin dividir por $X_c$, evitando inyectar señal de mezcla).

#### 7. Combinación de estimaciones de diferentes dominios o arquitecturas (*Multi-Domain Fusion*)
En SDV-SDI coexisten entradas procedentes de arquitecturas en **dominio temporal puro / híbrido** (p. ej. Demucs / HTDemucs) y en **dominio espectral de una o múltiples bandas** (p. ej. BS-RoFormer, Mel-Band RoFormer, SCNet, MDX23C), todas entregadas como PCM/WAV temporal $\hat{s}_{k,c}(n)$:
- **Asimetría física entre arquitecturas:**
  - *Modelos de onda:* suelen conservar mejor la microestructura temporal de transitorios, bombos, bajos y ataque de consonantes (sin cuantización STFT fija en el modelo), pero pueden arrastrar más ruido espectral de banda ancha o *bleed* armónico sutil.
  - *Modelos espectrales (especialmente por subbandas/Mel):* suelen lograr mayor limpieza armónica vocal y menor *bleed* en medios-agudos, pero heredan suavizado temporal o pre-eco ligado a su ventana STFT de análisis/síntesis interna.
- **Efectos críticos de la transformación STFT común al fusionar dominios distintos:**
  - Para fusionar en el dominio STFT ($w_k(t,f)$, máscaras o ratios), es obligatorio transformar tanto las salidas de modelos *waveform* como las de modelos espectrales bajo una **STFT común de análisis**.
  - *Compromiso tiempo-frecuencia de la ventana STFT de consenso:*
    - Ventana larga ($N_{\text{fft}} \in \{4096, 8192\}$): alta resolución $\Delta f = f_s / N_{\text{fft}}$ útil para separar armónicos graves y formantes vocales, pero baja resolución temporal $\Delta t$, difuminando transitorios agudos recuperados por modelos de onda (*temporal smearing*).
    - Ventana corta ($N_{\text{fft}} \in \{512, 1024\}$): preserva ataques percusivos pero mezcla armónicos adyacentes en bajas frecuencias ($< 300\text{ Hz}$).
  - *Alternativa de descomposición por subbandas / STFT multi-resolución:* aplicar fusión en onda (o ventana STFT corta) sobre transitorios/graves o bandas altas transitorias y STFT larga en banda media armónica, garantizando reconstrucción exacta de la señal base por subbanda bajo condiciones compatibles (NOLA y cobertura completa en síntesis normalizada, o COLA en esquemas sin normalización) sin introducir retardos diferenciales entre subbandas.
  - **Restricción absoluta de alineación:** Nunca aplicar desplazamientos temporales automáticos ni inversiones de polaridad para "corregir" arquitecturas; toda discrepancia de latencia debe acreditarse previamente en la procedencia (véase Sección 2.3).

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Compatibilidad por cardinalidad variable ($K_{inst}, K_{voc}$) y ramas independientes
- **$K = 1$:** No existe fusión; equivale a passthrough del modelo único.
- **$K \ge 2$:** Suficiente para todas las familias lineales (onda, STFT complejo, magnitudes con fase de Mix/compleja, máscaras suaves, ratios y log-ratios). Para votación binaria por mayoría estricta sin empates se requiere $K \ge 3$ impar (o regla explícita de desempate en $K$ par).
- **Independencia total entre `branch_sdv` y `branch_sdi`:** La rama instrumental (para SDV) puede, por ejemplo, estudiarse con fusión en dominio temporal o STFT complejo para preservar transitorios de batería y bajo, mientras la rama vocal (para SDI) se estudia con máscara suave proyectada o multi-resolución para minimizar *bleed* vocal sin dañar *room tone* instrumental — o viceversa, sin restricción de simetría.

### 2.2 Compatibilidad entre representaciones y condiciones de equivalencia
| Par de representaciones | ¿Son equivalentes? | Condición exacta en que coinciden (caso límite) | Por qué divergen en música real |
| :--- | :---: | :--- | :--- |
| **Onda vs. STFT complejo** | **Solo si $w_k$ constante** | $w_{k,c}(t,f) = w_{k,c}$ invariante en $(t,f)$ y STFT con reconstrucción exacta | Pesos $w_k(t,f)$ en STFT generan inconsistencia en $\operatorname{Im}(\mathcal{S})$; en onda no hay selectividad frecuencial |
| **STFT complejo vs. Máscara suave ($M \cdot X$)** | **No** | Cada $\widehat{S}_k = M_k \cdot X$ con $M_k \in [0,1]$ real y fase idéntica a $X$ | Los modelos complejos modifican la fase respecto a $X$ y pueden tener $|\widehat{S}_k| > |X|$ |
| **$M^{(mag)}$ vs. $M^{(proj)}$** | **No** | $\angle \widehat{S}_k = \angle X$ exacta y $|\widehat{S}_k| \le |X|$ en todo $(t,f)$ | $M^{(mag)}$ ignora contrafase; $M^{(proj)}$ atenúa contrafase pero descarta componente en cuadratura |
| **Máscara lineal vs. Log-ratio / Geométrica** | **No** | Todas las entradas idénticas ($r_k = r\ \forall k$) | AM–GM ($\prod r_k^{w_k} \le \sum w_k r_k$): log-ratio ejerce veto multiplicativo si un $r_k \to 0$ |
| **Máscara binaria vs. Máscara suave** | **No** | Únicamente cuando ambas producen exactamente la misma salida en cada celda relevante (p. ej. acuerdo unánime $\{0,1\}$ entre todos los modelos con $w_k > 0$, o $K=1$ binario) | Aunque las entradas sean binarias, una media ponderada $\sum w_k M_k$ produce valores intermedios en $(0,1)$ si los modelos discrepan, mientras el voto binario decide $\{0,1\}$ |

### 2.3 Precondiciones físicas de entrada (sin alteración automática)
Todas las entradas $\hat{s}_{k,c}(n)$ deben verificar de manera estricta antes de cualquier fusión:
1. **Frecuencia de muestreo ($f_s$) idéntica** a la del Mix Original (prohibido remuestreo automático en el consenso).
2. **Longitud exacta ($N$ muestras)** coincidente con el Mix Original.
3. **Estéreo real ($2$ canales $L, R$)** sin colapso mono ni intercambio de canales.
4. **Finitud e integridad numérica** (ausencia de `NaN`/`Inf` y trazabilidad `source_mix_sha256`).
5. **Acreditación de alineación temporal y polaridad:** Hereda íntegramente el protocolo basado en procedencia de Investigación 3 (`declared_offset_samples == 0`, `declared_trim_samples == 0`, `known_residual_lag_samples == 0`, prohibición de desplazamientos temporales o inversiones automáticas de polaridad; NCC únicamente como diagnóstico auxiliar informativo sin rechazo automático por baja correlación).

---

## 3. Etapa 3 — Diseño conceptual para SDV-SDI

### 3.1 Arquitectura dual desacoplada y preservación de coherencia con el Mix Original

    MIX ORIGINAL x_L(n), x_R(n)  ──► STFT común (opcional según vía): X_L(t,f), X_R(t,f)
           │                                                │
           ▼                                                ▼
    ┌─────────────────────────────────┐      ┌─────────────────────────────────┐
    │ RAMA INSTRUMENTAL (branch_sdv)  │      │    RAMA VOCAL (branch_sdi)      │
    │ Canales L y R independientes    │      │ Canales L y R independientes    │
    │ Entradas: S_inst_1 .. K_inst    │      │ Entradas: S_voc_1 .. K_voc      │
    │ Dominio / operador propio       │      │ Dominio / operador propio       │
    └──────────────┬──────────────────┘      └──────────────┬──────────────────┘
                   │ S_inst_hat_c                           │ S_voc_hat_c
                   ▼                                        ▼
        SDV_c = Mix_c - S_inst_hat_c             SDI_c = Mix_c - S_voc_hat_c
      (c in {L, R}, sin acoplar a SDI)         (c in {L, R}, sin acoplar a SDV)

### 3.2 Consecuencia matemática específica de la sustracción directa $Mix_c - \widehat{S}_c$
En métodos de fusión directa de stems aislados, suele bastar que $\widehat{S}_c$ suene bien por sí solo. En **SDV-SDI**, como la salida final es **el residuo de sustracción respecto al Mix Original** ($SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$), el error en el residuo depende directamente de la diferencia vectorial compleja entre $\widehat{S}_c$ y la fuente verdadera $S_c$:
$$\widehat{S}_{\text{residual},c}(t,f) = X_c(t,f) - \widehat{S}_c(t,f) = \big(X_c(t,f) - S_c(t,f)\big) + \big(S_c(t,f) - \widehat{S}_c(t,f)\big)$$
Si $\widehat{S}_c$ tiene la magnitud exacta $|S_c|$ pero un error de fase $\Delta\phi = \angle \widehat{S}_c - \angle S_c$ respecto a la fuente verdadera, el módulo del error complejo introducido en el residuo es:
$$\big|S_c - |S_c|e^{j(\angle S_c + \Delta\phi)}\big| = 2|S_c|\sin\!\left(\frac{|\Delta\phi|}{2}\right)$$
Con $|\Delta\phi| = 60^\circ$, ya queda sin cancelar el $100\%$ de la amplitud del stem ($2\sin 30^\circ = 1$), y con $|\Delta\phi| = 180^\circ$ el stem no se resta sino que **se duplica en el residuo**. Aplicando la distinción entre **alineación temporal**, **referencia de fase** y **exactitud de fase**, se deduce:
1. **Requisito mínimo de alineación temporal y referencia de fase:** Es indispensable que $\widehat{S}_c$ esté alineada temporalmente con $Mix_c$ (mismas muestras y origen) y que su representación compleja esté expresada sobre un **marco de referencia compartido** con $X_c$. Una reconstrucción ciega de fase desde magnitud (Griffin-Lim o PGHI estándar sin anclaje) carece de dicha referencia común respecto a $X_c$, pudiendo introducir derivas arbitrarias de $\Delta\phi$ incompatibles con la sustracción $Mix - \widehat{S}$.
2. **Distinción frente a igualdad o exactitud de fase:** Exigir coherencia temporal y una estimación compleja técnicamente válida **no implica imponer igualdad de fase con la mezcla ($\angle \widehat{S}_c = \angle X_c$)**. Las máscaras reales aplicadas a $X_c$ ($M^{(mag)}, M^{(proj)}$) conservan $\angle X_c$ como aproximación práctica dentro del marco común, pero **no garantizan recuperar la fase exacta $\angle S_c$** en celdas con solapamiento desfasado. Por su parte, la fusión en *waveform* alineada o en STFT complejo conserva una fase estimada propia en el mismo sistema temporal/rejilla que la mezcla (permitiendo representar $\angle \widehat{S}_c \neq \angle X_c$ cuando es legítimo), aunque la **exactitud de fase** respecto a $S_c$ depende enteramente de las estimaciones de los modelos de entrada.

### 3.3 Salvaguardas para detalles musicales minoritarios y separación estéreo
- **No veto multiplicativo:** En fusiones log-ratio o geométricas, imponer pisos explícitos $\varepsilon_{\text{num}}, \varepsilon_{\text{floor}} > 0$ o evitar el operador multiplicativo en subbandas de consonantes/reverberación cuando uno de los modelos tiende a sobre-suprimir.
- **No umbralización binaria dura:** Evitar máscaras binarias en `branch_sdv` (donde cortan aire/reverberación vocal) y en `branch_sdi` (donde generan *musical noise* en el instrumental).
- **L/R estrictamente separados:** En pasajes panoramizados (guitarras $L$, coros $R$, reverberación estéreo decorrelacionada), una máscara o suma compleja calculada sobre $L+R$ destruiría la espacialidad y provocaría cancelación diferencial; cada canal $c \in \{L, R\}$ ejecuta su operador de fusión de forma autónoma.

---

## 4. Etapa 4 — Análisis de riesgos y comparación técnica transversal

### 4.1 Tabla comparativa técnica de las 7 familias estudiadas (sin declarar ganador)

| Familia de fusión | Preservación de fase | Riesgo de cancelación destructiva | Consistencia STFT/iSTFT | Protección de detalle minoritario | Sensibilidad a $|X_c| \to 0$ / latencia | Artefactos principales esperados |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Onda (*Waveform*)** | Conserva fase estimada propia en el mismo origen temporal (sin garantizar exactitud) | **Alto** ante micro-desfases (*comb filtering* en agudos) | Exacta (no pasa por iSTFT si pesos constantes) | **Media** (atenúa a $w_k$, no veta ni borra) | Muy sensible a latencia ($\ge 1$ muestra); inmune a $|X_c|\to 0$ | Peine espectral si hay desalineamiento; imposibilidad de filtrar por frecuencia |
| **2. STFT Complejo** | Conserva fase compleja ponderada propia sobre rejilla común (sin garantizar exactitud) | **Medio-Alto** si modelos difieren en fase $>90^\circ$ en agudos/reverb | **Inconsistente en general** si $w_k(t,f)$ varía en $(t,f)$ | **Media** (riesgo de pérdida si el modelo minoritario está desfasado) | Sensible a latencia y tamaño de ventana $N_{\text{fft}}$ | Suavizado de fase/timbre apagado si hay dispersión de fase; pre-eco si $w_k(t,f)$ salta |
| **3. Magnitudes + fase externa/Mix** | Depende de la fase elegida (referencia $\angle X_c$, suma compleja, o sintética sin referencia) | **Nulo** entre magnitudes; **crítico** al restar del Mix si pierde referencia o exactitud de fase | **Inconsistente** al recomponer $|\widehat{A}|e^{j\hat{\phi}}$ | **Alta** en energía (no cancela magnitudes desfasadas) | Inmune a $|X_c|\to 0$ si no divide por $|X_c|$; crítico en fase $\to 0$ | *Phasiness*, *roughness*, o fallo grave de sustracción si se usa fase ciega (GL/PGHI) |
| **4. Máscara Binaria** | Aproxima fase mediante $\angle X_c$ (marco común, no exacta) | **Nulo** entre modelos al combinar | **Muy inconsistente** por discontinuidades $0 \leftrightarrow 1$ | **Muy Baja** en votación mayoritaria (borra minorías) | Sensible a $|X_c| \to 0$ según cómo se obtenga $M_k^{\text{bin}}$ | *Musical noise* severo, bordes metálicos, corte de colas de reverberación |
| **5. Máscara Suave ($M^{(mag)}/M^{(proj)}$)** | Aproxima fase mediante $\angle X_c$ (marco común, no exacta) | **Nulo** al sumar máscaras reales entre modelos | **Inconsistente en general** cuando $M_c(t,f)$ varía en $(t,f)$ (incluso suavemente; las transiciones bruscas la agravan) | **Media-Alta** (conserva proporción $w_k M_k$; no puede recuperar $>1$ ni cuadratura) | Sensible a $\varepsilon$ cuando $|X_c|\to 0$; dependiente de $N_{\text{fft}}$ | Pérdida de componente en cuadratura ($M^{(proj)}$) o paso de contrafase ($M^{(mag)}$) |
| **6. Ratios / Log-ratios** | Depende (aprox. $\angle X_c$ en reales; propia en $\mathbb{C}$ para CRM implícito) | **Medio-Alto** en CRM complejo si fases divergen; **nulo** en log-magnitudes | Inconsistente tras modificaciones locales no lineales en $(t,f)$ | **Baja en log-ratio sin piso** (veto multiplicativo de un modelo $\to 0$) | **Crítica** sin compuerta $E_{\text{floor}}$ y $\varepsilon_{\text{den}} > 0$ | Explosión numérica en silencios; borrado agresivo de detalles débiles en log-ratio |
| **7. Multi-dominio / Multi-resolución** | Permite conservar fase propia en bajas/transitorios y espectral en armónicos | **Medio** en bandas de transición si se mezclan STFTs distintas | Requiere reconstrucción válida por subbanda; las modificaciones TF siguen sujetas a proyección iSTFT | **Alta** (combina fortalezas de onda y espectrograma) | Sensible a sincronización de subbandas y compromiso $\Delta t / \Delta f$ | Discontinuidad tímbrica en frecuencias de cruce (*crossover*); *smearing* en ventana larga |

### 4.2 Riesgos transversales específicos
1. **Falsa equivalencia entre operadores:** Sustituir un promedio lineal por un log-ratio o una proyección real asumiendo resultados similares puede invertir drásticamente el equilibrio entre *bleed* y preservación de detalles débiles.
2. **Inestabilidad numérica en valles espectrales ($|X_c| \to 0$):** Cualquier operador basado en cocientes respecto a $X_c$ ($M^{(mag)}, M^{(proj)}, R_{k,c}, \ell_{k,c}$) requiere compuerta de energía mínima $E_{\text{floor}}$ y $\varepsilon_{\text{den}} > 0$. En celdas con $|X_c(t,f)|^2 \le E_{\text{floor}}$ **no** debe aplicarse un *passthrough* o peso $1$ del Mix Original (que inyectaría mezcla residual no deseada en la fuente estimada): según la representación, debe fijarse la máscara/ratio en $0$ ($\widehat{S}_c(t,f)=0$ en silencio) o conmutar directamente en esa celda a la combinación lineal $\sum w_k \widehat{S}_{k,c}(t,f)$ sin dividir por $X_c$. (En fusión en onda o STFT complejo no existe división por $X_c$).
3. **Complejidad computacional y memoria:** La fusión directa en onda es $O(K\cdot N)$; las fusiones en STFT simple son $O(K\cdot T\cdot F)$ más una FFT/iFFT por canal; la fusión multi-resolución multiplica el coste por el número de bancos STFT $B_{\text{stft}}$ (sin poder anticipar tiempos reales hasta pruebas de ejecución).

---

## 5. Etapa 5 — Criterios de evaluación y alternativas candidatas para experimentación futura

### 5.1 Criterios objetivos (diagnósticos, no concluyentes)
- Medición diagnóstica de inconsistencia STFT tras modificación TF (cuyo valor depende de la máscara/pesos, la ventana, el *hop* y la señal), protegida frente a norma global nula mediante el umbral global independiente $\varepsilon_{\text{global}} \in \mathbb{R}_{>0}$ (`stft_global_norm_floor`, expresado en unidades de norma de Frobenius de la matriz STFT completa del canal):
  $$\delta_{\text{STFT}}(c) = \begin{cases} \dfrac{\big\|\mathcal{S}(\mathcal{S}^\dagger(\widehat{S}_c)) - \widehat{S}_c\big\|_F}{\|\widehat{S}_c\|_F}, & \text{si } \|\widehat{S}_c\|_F > \varepsilon_{\text{global}} \\ \texttt{null} \quad (\text{no evaluable; estado }\texttt{below\_norm\_floor}), & \text{si } \|\widehat{S}_c\|_F \le \varepsilon_{\text{global}} \end{cases}$$
  Cuando la norma global no supera $\varepsilon_{\text{global}}$, la métrica **no** se registra como $0$ (evitando confundir falta de señal con consistencia perfecta $\delta_{\text{STFT}} = 0$).
- Índice local de cancelación inter-modelo, protegido frente a denominadores locales nulos mediante el umbral local independiente $\varepsilon_{\text{cancel}} \in \mathbb{R}_{>0}$ (`cancel_denom_floor`, expresado en unidades de magnitud espectral local por celda/banda $(t,b)$):
  $$\rho_{\text{cancel}}(t,b) = \begin{cases} \dfrac{\big|\sum_k w_{k,c}(t,b)\,\widehat{S}_{k,c}(t,b)\big|}{\sum_k w_{k,c}(t,b)\,|\widehat{S}_{k,c}(t,b)|}, & \text{si } \sum_k w_{k,c}(t,b)\,|\widehat{S}_{k,c}(t,b)| > \varepsilon_{\text{cancel}} \\ \texttt{null} \quad (\text{celda excluida; motivo }\texttt{silent\_bin}), & \text{si } \sum_k w_{k,c}(t,b)\,|\widehat{S}_{k,c}(t,b)| \le \varepsilon_{\text{cancel}} \end{cases}$$
  El promedio $\bar{\rho}_{\text{cancel}}$ se calcula únicamente sobre celdas evaluables; si ninguna celda supera $\varepsilon_{\text{cancel}}$, $\bar{\rho}_{\text{cancel}} = \texttt{null}$ con motivo `all_bins_silent`. Debe distinguirse estrictamente: (i) una celda sin energía suficiente (`silent_bin`, no evaluable `null`), (ii) una celda evaluable con cancelación inter-modelo real ($\sum w_k |\widehat{S}_k| > \varepsilon_{\text{cancel}}$ y $\rho_{\text{cancel}} \to 0$ por oposición de fase), y (iii) una métrica global no evaluable (`below_norm_floor`, $\delta_{\text{STFT}} = \texttt{null}$).
- Tasa de activación de recorte ($[0,1]$ o $[0, M_{\max}]$) y frecuencia de celdas bajo piso de energía $|X_c|^2 \le E_{\text{floor}}$.
- Métricas de referencia en datasets con stems limpios (SDR/SIR/SAR de BSSEval sobre $SDV$ y $SDI$, documentadas por separado sin equipararlas con calidad perceptual).

### 5.2 Criterios de evaluación auditiva (prioritarios y eliminatorios)
1. **Pruebas de sustracción en SDV:** Naturalidad vocal, conservación de aire, vibrato, consonantes y reverberación vocal frente a *bleed* instrumental remanente (detectar si los errores de fase del modelo instrumental producen residuos o *comb filtering* en SDV).
2. **Pruebas de limpieza en SDI:** Ausencia de residuos vocales fantasma (*bleed* vocal) sin *hollowing* ni pérdida de brillo/ataque percusivo en el acompañamiento.
3. **Detección de artefactos de dominio:** Escucha crítica en auriculares buscando *comb filtering* en agudos (onda), timbre apagado por desfase (STFT complejo), *musical noise* (máscaras binarias/saltos abruptos), borrado de respiraciones/colas (log-ratios) y discontinuidades de cruce (multi-resolución).
4. **Integridad estéreo L/R:** Conservación de imagen estéreo, amplitud y reverberación lateral sin *stereo jitter*.

### 5.3 Alternativas que merecen pasar a futura etapa experimental (sin declarar ganador)
Las siguientes alternativas justifican comparación controlada en laboratorio manteniendo fijo el conjunto de modelos (Plan Maestro, Sección 5), sin seleccionar arquitectura definitiva por adelantado:
1. **Comparativa base de dominio único:** Onda directa (`waveform`) vs. STFT complejo con pesos suaves (`complex_stft`) vs. Máscara suave proyectada (`mask_proj`) vs. Máscara de razón de magnitud (`mask_mag`).
2. **Exploración acotada de ratios / log-ratios con piso en `branch_sdi` vs. `branch_sdv`:** Evaluar si el comportamiento conservador/multiplicativo del log-ratio estabilizado aporta limpieza de *bleed* en SDI sin destruir aire o reverberación en SDV frente a la fusión lineal.
3. **Fusión multi-resolución STFT / híbrida por subbandas (para arquitecturas mixtas *waveform* + espectrograma):** Evaluar si separar la resolución temporal en bajas/transitorios y frecuencial en medios-agudos mejora la compatibilidad entre Demucs/HTDemucs y RoFormer/SCNet frente a una STFT única.
*(Quedan conceptualmente desaconsejadas como ruta principal: máscaras binarias duras por generación de musical noise y pérdida de detalles, y reconstrucción ciega de fase tipo Griffin-Lim/PGHI para sustracción directa del Mix Original).*

---

## 6. Etapa 6 — Especificación técnica conceptual (Sin implementación)

### 6.1 Contrato común y validaciones previas
Reutiliza la infraestructura común especificada en Investigación 1–4: validación de `sample_rate`, 2 canales L/R exactos, longitud $N$, finitud (`NaN`/`Inf`), trazabilidad SHA-256, `target_scope`, y acreditación de alineación temporal y polaridad por procedencia (sin correcciones automáticas).

### 6.2 Parámetros configurables específicos de fusión de audio (independientes por rama)
*(Nota de fase documental: ningún parámetro numérico debe fijarse como calibrado definitivo hasta la fase experimental).*
- `fusion_representation`: `"waveform"` | `"complex_stft"` | `"magnitude_with_mix_phase"` | `"magnitude_with_cpx_phase"` | `"soft_mask_proj"` | `"soft_mask_mag"` | `"unbounded_ratio_clipped"` | `"log_ratio_geom"` | `"logit_mask"` | `"binary_vote"` (solo referencia diagnóstica) | `"multi_res_subband"`.
- `stft_params` (si aplica STFT): `n_fft`, `hop_length`, `window_type`, parámetros duales de análisis/síntesis y frecuencia de cruce en `"multi_res_subband"`. Debe separarse estrictamente:
  1. **Reconstrucción de la STFT original sin modificar ($X_c = \mathcal{S}(x_c)$):** Se exige validez del esquema de análisis/síntesis —en síntesis normalizada por solapamiento-suma (WOLA / mínimos cuadrados), basta cumplir la condición **NOLA** (denominador estrictamente positivo en todo el soporte), cobertura completa de tramas y parámetros compatibles (`istft_unmodified_roundtrip_check == true`); **COLA** (suma constante de ventanas) solo es exigible en síntesis lineal directa sin normalización y no debe imponerse universalmente como condición necesaria.
  2. **Reconstrucción tras modificar la representación TF ($\widehat{S}_c = M_c \cdot X_c$ o $\sum w_k \widehat{S}_k$):** Una STFT modificada en $(t,f)$ **no tiene por qué ser consistente** ni corresponder exactamente a la STFT de ninguna señal temporal ($\widehat{S}_c \notin \operatorname{Im}(\mathcal{S})$), por lo que aunque la iSTFT esté bien definida bajo NOLA, el error $\delta_{\text{STFT}}(c)$ se registra únicamente como diagnóstico dependiente de la máscara, la ventana, el *hop* y la señal.
- `ratio_safety_params`: `den_eps` ($\varepsilon_{\text{den}} > 0$, unidades de amplitud espectral local), `num_eps` ($\varepsilon_{\text{num}} > 0$, unidades de amplitud espectral local), `mask_floor_eps` ($\varepsilon_{\text{floor}} > 0$, adimensional en $[0,1)$), `mix_energy_floor` ($E_{\text{floor}} > 0$, unidades de potencia espectral local $|X_c(t,f)|^2$), `max_ratio_clip` ($M_{\max} \ge 1$, adimensional).
- `diagnostic_floor_params` (umbrales independientes por escala):
  - `stft_global_norm_floor` ($\varepsilon_{\text{global}} \in \mathbb{R}_{>0}$, unidades de norma global de Frobenius $\|\widehat{S}_c\|_F$ de la matriz STFT completa del canal).
  - `cancel_denom_floor` ($\varepsilon_{\text{cancel}} \in \mathbb{R}_{>0}$, unidades de magnitud espectral local por celda/banda $\sum_k w_k |\widehat{S}_k(t,b)|$).
- `mask_and_phase_params`: `mask_clip_min` ($0$), `mask_clip_max` ($1$), `phase_cancel_eps` ($\in \mathbb{R}_{>0}$, unidades de magnitud espectral local de $|\sum w_k \widehat{S}_{k,c}(t,f)|$ para `"magnitude_with_cpx_phase"`).
- `low_energy_fallback_mode`: comportamiento determinista por representación cuando $|X_c(t,f)|^2 \le E_{\text{floor}}$ (en modos de máscara/ratio respecto a $X_c$: `"zero_output"` [$M=0 \Rightarrow \widehat{S}_c=0$] o `"direct_complex_blend"` [$\sum w_k \widehat{S}_{k,c}$ sin dividir por $X_c$]; nunca *passthrough* del Mix Original).
- `unreliable_phase_fallback_mode`: comportamiento determinista para `"magnitude_with_cpx_phase"` cuando ni la suma compleja ponderada ni $X_c(t,f)$ disponen de referencia de fase fiable (`"zero_output"` [$\widehat{S}_c(t,f)=0$] o `"direct_complex_blend"` [conservar el fasor $\sum w_{k,c}\widehat{S}_{k,c}(t,f)$ directamente sin extraer ángulo ni recurrir a $\angle X_c$]; coherente con `low_energy_fallback_mode`, sin inventar fase sintética).
- `stereo_mode`: `"strict_independent_lr"` (obligatorio e invariable).

### 6.3 Secuencia operativa conceptual y salvaguardas deterministas
1. **Validación y acreditación de entradas** (suspender si $K = 0$ o si hay incompatibilidad de formato/alineación acreditada).
2. **Procesamiento autónomo por canal $c \in \{L, R\}$:**
   - Si `"waveform"`, combinar directamente en dominio temporal con pesos normalizados ($\sum w_k = 1$).
   - Si representación STFT/máscara/ratio, aplicar STFT común verificando reconstrucción exacta de la **STFT sin modificar** $X_c$ bajo NOLA y parámetros compatibles antes de cualquier modificación.
   - En todo cociente por $X_c$, en celdas donde $|X_c(t,f)|^2 \le E_{\text{floor}}$ aplicar exactamente el modo configurado en `low_energy_fallback_mode` (`"zero_output"` o `"direct_complex_blend"` sobre $\{\widehat{S}_{k,c}\}$), sin dividir por cero ni inyectar señal de mezcla, y registrar `low_energy_fallback_bins`.
   - En `"magnitude_with_cpx_phase"`, aplicar la cascada determinista de referencia de fase en tres pasos:
     1. Comprobar si la suma compleja ponderada está suficientemente condicionada ($\big|\sum_{k=1}^K w_{k,c}(t,f)\,\widehat{S}_{k,c}(t,f)\big| > \text{phase\_cancel\_eps}$); en caso afirmativo, emplear $\hat{\phi}_c = \angle \sum_k w_{k,c}\widehat{S}_{k,c}$.
     2. Si no está condicionada, comprobar si el Mix Original dispone de energía fiable ($|X_c(t,f)|^2 > E_{\text{floor}}$); únicamente en ese caso adoptar $\hat{\phi}_c = \angle X_c(t,f)$ como **referencia de fase común aproximada** (sin confundirla con exactitud respecto a $\angle S_c$), registrando `cpx_phase_mix_fallback_bins`.
     3. Si **tampoco** $|X_c(t,f)|^2 > E_{\text{floor}}$ (ninguna de ambas referencias es fiable), **no** recurrir a $\angle X_c$ ni inventar una fase sintética: ejecutar `unreliable_phase_fallback_mode` (`"zero_output"` o `"direct_complex_blend"`) y registrar `cpx_phase_unreliable_fallback_bins`.
   - En fusión multi-resolución, verificar continuidad de ganancia en bandas de cruce y reconstrucción sin desfase residual entre subbandas.
3. **Derivación independiente y trazabilidad (`report.json`):**
   - Calcular $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ por canal, sin postprocesado oculto (sin EQ, limitación, normalización ni *downmix*).
   - Registrar en `report.json` por rama y canal: `fusion_representation`, parámetros STFT y verificación NOLA / *roundtrip* de $X_c$, umbrales aplicados (`stft_global_norm_floor`, `cancel_denom_floor`, `mix_energy_floor`, `phase_cancel_eps`), métricas y estados de omisión (`delta_stft`: `float | null`, `delta_stft_status`: `"evaluated"` | `"below_norm_floor"`; `rho_cancel_mean`: `float | null`, `rho_cancel_status`: `"evaluated"` | `"all_bins_silent"`; `silent_bin_count`), contadores y motivos de fallback (`low_energy_fallback_bins`, `cpx_phase_mix_fallback_bins`, `cpx_phase_unreliable_fallback_bins`), y diagnóstico del residuo $R_c = Mix_c - (SDV_c + SDI_c)$.

---

## 7. Etapa 7 — Síntesis de evidencia vs. hipótesis y auditoría de consistencia

### 7.1 Separación estricta: Publicado vs. Derivación Matemática vs. Hipótesis vs. No Determinable aún

| Aspecto técnico | Evidencia publicada en literatura externa | Derivación matemática directa (sin prueba auditiva) | Deducción / Hipótesis para SDV-SDI (no probada aún) | Aspecto aún no determinable sin audio real |
| :--- | :--- | :--- | :--- | :--- |
| **Onda vs. STFT complejo** | *Danna-Sep* (2021) y Solovyev et al. (2023) reportan mejoras de SDR en sus configuraciones experimentales concretas combinando modelos temporales y espectrales (sin generalización universal) | Linealidad exacta solo si $w_k$ es constante; un retardo $\Delta n$ produce $\cos(\omega\Delta n)$ de efecto peine | Posibilidad teórica complementaria; para modelos híbridos + espectrales en SDV-SDI, es **hipótesis** si la fusión en onda o multi-resolución mejora transitorios al sustraer del Mix | Si la combinación concreta de arquitecturas MVSEP actuales mejora perceptualmente en SDV-SDI frente a modelos individuales |
| **Consistencia STFT y reconstrucción de fase** | Griffin & Lim (1984), Le Roux et al. (2008/2010), Gerkmann et al. (2015), Průša et al. (2017) | Toda modificación TF ($w_k(t,f)$ o $M_c(t,f)$ variable, incluso suave) saca en general a $\widehat{S}_c$ de $\operatorname{Im}(\mathcal{S})$; error de sustracción escala como $2|S|\sin(|\Delta\phi|/2)$ | La reconstrucción ciega de fase (GL/PGHI) pierde el marco de referencia compartido con $Mix_c$ en $SDV = Mix - \widehat{S}_{inst}$ | Magnitud real de la degradación perceptual por inconsistencia STFT o por usar referencia $\angle X_c$ vs. fase compleja estimada |
| **Máscaras binarias vs. suaves ($M^{(mag)}, M^{(proj)}$)** | Wang et al. (2014), Erdogan et al. (2015), Williamson et al. (2016), Grais et al. (2016) | $M^{(proj)}$ anula contrafase pero pierde cuadratura; $M^{(mag)}$ retiene energía en contrafase; binarias cuantizan a $\{0,1\}$ | Máscaras binarias degradarán reverberación y crearán *musical noise*; $M^{(proj)}$ y $M^{(mag)}$ ofrecerán perfiles distintos de *bleed* vs. *fullness* | Qué variante ($M^{(proj)}$, $M^{(mag)}$, `complex_stft` o `waveform`) suena más natural en escucha ciega A/B |
| **Ratios y log-ratios** | Williamson et al. (2016) en cIRM; Stöter et al. (2018) en $\alpha$-Wiener | AM–GM ($\prod r_k^{w_k} \le \sum w_k r_k$): log-ratio veta si un $r_k \to 0$; $|X_c|\to 0$ hace diverger cocientes | Log-ratio sin piso alto arriesga borrar consonantes/colas en SDV, aunque **podría** ayudar a suprimir residuos vocales en SDI | Umbrales óptimos $\varepsilon_{\text{num}}, \varepsilon_{\text{floor}}, E_{\text{floor}}$ que equilibren limpieza y naturalidad |

### 7.2 Auditoría de cumplimiento con el Plan Maestro

| Regla / Control del Plan Maestro | Cumplimiento en Investigación 5 | Estado |
| :--- | :--- | :--- |
| Derivación directa desde el Mix Original (Regla 1) | Cumplido: $SDV_c = Mix_c - \widehat{S}_{inst,c}$ y $SDI_c = Mix_c - \widehat{S}_{voc,c}$ | Conforme |
| Independencia entre consenso vocal e instrumental (Regla 2) | Cumplido: ramas independientes pueden usar representaciones distintas | Conforme |
| Cardinalidad variable de modelos y stems (Regla 3) | Cumplido: admite $K_{inst}, K_{voc} \ge 2$ variables | Conforme |
| Sin complementariedad ni suma exacta forzada (Reglas 4–5) | Cumplido: sin acoplamiento entre ramas ni $M_{inst}+M_{voc}=1$ | Conforme |
| Procesamiento estéreo L/R independiente (Regla 6) | Cumplido: toda operación definida por separado en $c \in \{L, R\}$ | Conforme |
| Límites de Sección 10 (documental, sin audio ni ganador) | Cumplido: sin código, sin audio, sin tocar motores archivados ni ganador | Conforme |

---

## 8. Etapa 8 — Conclusiones, limitaciones, cuestiones abiertas y estado documental

### 8.1 Conclusiones técnicas preliminares (documentales)
1. **No equivalencia real entre operadores de fusión:** Promediar señales temporales, espectros complejos, magnitudes, máscaras binarias, máscaras suaves ($M^{(mag)}$ vs. $M^{(proj)}$), ratios sin cota o log-ratios **no** son operaciones intercambiables; difieren en manejo de fase, consistencia STFT, sensibilidad a cancelaciones destructivas y comportamiento ante estimaciones minoritarias.
2. **Impacto decisivo de la resta al Mix Original:** En **SDV-SDI**, es un requisito estructural mantener **coherencia temporal (alineación exacta)** y una **estimación compleja técnicamente válida expresada en el mismo marco de referencia que $Mix_c$**, sin imponer igualdad teórica de fase con $\angle X_c$ ni confundir referencia común con exactitud de fase respecto a $\angle S_c$. Por ello, métodos de magnitud con fase reconstruida ciega (como Griffin-Lim o PGHI estándar sin anclaje) resultan desaconsejables al carecer de referencia común con la mezcla.
3. **Necesidad de experimentación comparativa sin ganador anticipado:** Las vías principales que preservan alineación temporal y marco de referencia compartido (`waveform` alineado, `complex_stft`, `soft_mask_proj`/`soft_mask_mag`, junto con la exploración acotada de `log_ratio` con piso y `multi_res_subband`) presentan compromisos teóricos complementarios que solo pueden dirimirse mediante escucha auditiva controlada sobre canciones reales.

### 8.2 Limitaciones y cuestiones abiertas
1. **Parámetros STFT y pisos numéricos sin calibrar:** La ventana óptima ($N_{\text{fft}}$, *hop*), $\varepsilon_{\text{den}}$, $\varepsilon_{\text{num}}$, $\varepsilon_{\text{floor}}$, $E_{\text{floor}}$, $\varepsilon_{\text{global}}$, $\varepsilon_{\text{cancel}}$, `phase_cancel_eps`, $M_{\max}$ y frecuencias de cruce multi-resolución no pueden determinarse analíticamente sin pruebas reales.
2. **Dependencia del comportamiento interno de modelos MVSEP externos:** No conocemos *a priori* el grado exacto de dispersión de fase en altas frecuencias entre salidas WAV de arquitecturas específicas (e.g. HTDemucs vs. BS-RoFormer vs. SCNet), lo que determinará la severidad real de la cancelación en `waveform`/`complex_stft`.
3. **Brecha entre métricas de consistencia/SDR y calidad perceptual:** Ninguna métrica matemática definida en la Sección 5.1 sustituye la evaluación auditiva humana en auriculares y monitores.

### 8.3 Estado administrativo y experimental actual
- **Estado documental:** **`aprobado documentalmente`** *(cierre documental aprobado tras dictamen favorable de auditoría técnica independiente `READY_FOR_DOCUMENTARY_APPROVAL` y confirmación formal del usuario; hallazgos **H5-01 a H5-08** resueltos conforme a la Opción C; no implica validación experimental ni implementación)*.
- **Estado experimental y de código:** **`no ejecutado`** / **`no evaluado`** auditivamente / **`no implementado`**.

---

## 9. Bibliografía y fuentes consultadas

1. **Défossez, A. (2021).** *Hybrid Spectrogram and Waveform Source Separation.* ISMIR Workshop on Music Demixing (MDX 2021). DOI: [10.48550/arXiv.2111.03600](https://doi.org/10.48550/arXiv.2111.03600).
2. **Erdogan, H., Hershey, J. R., Watanabe, S., & Le Roux, J. (2015).** *Phase-Sensitive and Recognition-Boosted Speech Separation Using Deep Recurrent Neural Networks.* IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2015), pp. 708–712. DOI: [10.1109/ICASSP.2015.7178061](https://doi.org/10.1109/ICASSP.2015.7178061).
3. **Gerkmann, T., Krawczyk-Becker, M., & Le Roux, J. (2015).** *Phase Processing for Single-Channel Speech Enhancement: History and Recent Advances.* IEEE Signal Processing Magazine, 32(2), 55–66. DOI: [10.1109/MSP.2014.2369251](https://doi.org/10.1109/MSP.2014.2369251).
4. **Grais, E. M., Roma, G., Simpson, A. J. R., & Plumbley, M. D. (2016).** *Combining Mask Estimates for Single Channel Audio Source Separation Using Deep Neural Networks.* Interspeech 2016. DOI: [10.21437/Interspeech.2016-216](https://doi.org/10.21437/Interspeech.2016-216).
5. **Griffin, D. W., & Lim, J. S. (1984).** *Signal estimation from modified short-time Fourier transform.* IEEE Transactions on Acoustics, Speech, and Signal Processing, 32(2), 236–243. DOI: [10.1109/TASSP.1984.1164317](https://doi.org/10.1109/TASSP.1984.1164317).
6. **Jaureguiberry, X., Vincent, E., & Richard, G. (2016).** *Fusion Methods for Speech Enhancement and Audio Source Separation.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(7), 1266–1279. DOI: [10.1109/TASLP.2016.2553441](https://doi.org/10.1109/TASLP.2016.2553441).
7. **Le Roux, J., Ono, N., & Sagayama, S. (2008).** *Explicit consistency constraints for STFT spectrograms and their application to phase reconstruction.* Proceedings of SAPA@INTERSPEECH 2008.
8. **Le Roux, J., Kameoka, H., Ono, N., & Sagayama, S. (2010).** *Fast signal reconstruction from magnitude STFT spectrogram based on spectrogram consistency.* Proceedings of the 13th International Conference on Digital Audio Effects (DAFx-10).
9. **Liutkus, A., FitzGerald, D., Rafii, Z., Pardo, B., & Daudet, L. (2014).** *Kernel Additive Models for Source Separation.* IEEE Transactions on Signal Processing, 62(16), 4298–4310. DOI: [10.1109/TSP.2014.2332434](https://doi.org/10.1109/TSP.2014.2332434).
10. **Mitsufuji, Y., Fabbro, G., Uhlich, S., Stöter, F.-R., Défossez, A., Kim, M., Choi, W., Yu, C.-Y., & Cheuk, K.-W. (2021).** *Music Demixing Challenge 2021.* Frontiers in Signal Processing. DOI: [10.3389/frsip.2021.808395](https://doi.org/10.3389/frsip.2021.808395).
11. **Průša, Z., Balazs, P., & Søndergaard, P. L. (2017).** *A Noniterative Method for Reconstruction of Phase From STFT Magnitude.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 25(5), 1154–1164. DOI: [10.1109/TASLP.2017.2678166](https://doi.org/10.1109/TASLP.2017.2678166).
12. **Rouard, S., Massa, F., & Défossez, A. (2023).** *Hybrid Transformers for Music Source Separation.* IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2023). DOI: [10.1109/ICASSP49357.2023.10096956](https://doi.org/10.1109/ICASSP49357.2023.10096956).
13. **Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).** *Benchmarks and Leaderboards for Sound Demixing Tasks.* DOI: [10.48550/arXiv.2305.07489](https://doi.org/10.48550/arXiv.2305.07489).
14. **Stöter, F.-R., Liutkus, A., & Ito, N. (2018).** *The 2018 Signal Separation Evaluation Campaign.* Latent Variable Analysis and Signal Separation (LVA/ICA 2018). DOI: [10.1007/978-3-319-93764-9_28](https://doi.org/10.1007/978-3-319-93764-9_28).
15. **Stöter, F.-R., Uhlich, S., Liutkus, A., & Mitsufuji, Y. (2019).** *Open-Unmix – A Reference Implementation for Music Source Separation.* Journal of Open Source Software, 4(41), 1667. DOI: [10.21105/joss.01667](https://doi.org/10.21105/joss.01667).
16. **Sturmel, N., & Daudet, L. (2011).** *Signal Reconstruction from STFT Magnitude: A State of the Art.* Proceedings of the 14th International Conference on Digital Audio Effects (DAFx-11), Paris, France.
17. **Torcoli, M., Kastner, T., & Herre, J. (2021).** *Objective Measures of Perceptual Audio Quality Reviewed: An Evaluation of Their Application Domain Dependence.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 29, 1530–1541.
18. **Vincent, E., Gribonval, R., & Févotte, C. (2006).** *Performance measurement in blind audio source separation.* IEEE Transactions on Audio, Speech, and Language Processing, 14(4), 1462–1469. DOI: [10.1109/TSA.2005.858005](https://doi.org/10.1109/TSA.2005.858005).
19. **Wang, D. L., & Chen, J. (2018).** *Supervised Speech Separation Based on Deep Learning: An Overview.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 26(10), 1702–1726. DOI: [10.1109/TASLP.2018.2842159](https://doi.org/10.1109/TASLP.2018.2842159).
20. **Wang, Y., Narayanan, A., & Wang, D. L. (2014).** *On Training Targets for Supervised Speech Separation.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 22(12), 1849–1858. DOI: [10.1109/TASLP.2014.2352935](https://doi.org/10.1109/TASLP.2014.2352935).
21. **Williamson, D. S., Wang, Y., & Wang, D. L. (2016).** *Complex Ratio Masking for Monaural Speech Separation.* IEEE/ACM Transactions on Audio, Speech, and Language Processing, 24(3), 483–492. DOI: [10.1109/TASLP.2015.2512042](https://doi.org/10.1109/TASLP.2015.2512042).
22. **Yu, C.-Y., & Cheuk, K.-W. (2021).** *Danna-Sep: Unite to separate them all.* ISMIR Workshop on Music Demixing (MDX 2021). URL: [https://arxiv.org/abs/2112.03752](https://arxiv.org/abs/2112.03752).

---
*Cierre documental aprobado de Investigación 5 (`aprobado documentalmente`, dictamen `READY_FOR_DOCUMENTARY_APPROVAL`, hallazgos H5-01 a H5-08 resueltos; no ejecutado, no evaluado auditivamente, no implementado) conforme al Plan Maestro SDV-SDI.*

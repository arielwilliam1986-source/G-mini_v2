# Investigación 2 — Consensos robustos

**Proyecto:** SDV-SDI_SGM  
**Plan de referencia:** Plan maestro de investigación — Nuevas arquitecturas de consenso para SDV-SDI (v1.0)  
**Línea:** Investigación 2 — Consensos robustos  
**Predecesora cerrada:** Investigación 1 — Promedios y ponderaciones (`aprobado documentalmente`)  
**Estado:** **`en investigación`** — versión revisada tras auditoría técnica (cierre documental **pendiente de aprobación** conforme a la secuencia Opción C; **no ejecutado**, **no probado auditivamente**, **sin implementación de motor**)  
**Fecha:** 9 de diciembre de 2026  

---

## 0. Alcance, estado y respeto a los límites del proyecto

De acuerdo con la **Estrategia Opción C** (Sección 3) y los **Límites y controles** (Sección 10) del Plan maestro:

- Este documento desarrolla las etapas 1 a 8 de la **Investigación 2 (Consensos robustos)**, tomando como punto de comparación obligatorio las dos líneas base establecidas en la Investigación 1 (`Media aritmética Vía B` con máscaras proyectadas $M^{(proj)}$ y `Media aritmética Vía A` con `avg_wave`).
- **No** se ha implementado código de motor, **no** se han modificado motores archivados (`motor_sinfonico.py`, Motor Propio Dual v2, Motor Fusión Dual v2), **no** se han ejecutado separaciones ni procesamientos de audio, y **no** se declara ningún método ganador.
- Toda referencia externa (estadística robusta clásica y prácticas documentadas de *ensembling* en separación de fuentes) se reporta como **evidencia documental externa**, no como prueba auditiva real sobre SDV-SDI.

---

## 1. Etapa 1 — Investigación documental

### 1.1 Motivación desde la Investigación 1 y fundamentos de estadística robusta

En la Investigación 1 se identificó la limitación estructural de la media aritmética y de las medias ponderadas estáticas: tienen **punto de ruptura igual a $0$** (*breakdown point* $\varepsilon^* = 0$). Basta que 1 de los $K$ modelos produzca un error extremo en un bin $(t,f)$ o muestra $n$ —por ejemplo, un estallido de artefacto digital, una ráfaga de *bleed* vocal en un modelo instrumental, o un fallo de seguimiento en un pasaje denso— para arrastrar el consenso lineal proporcionalmente a $1/K$.

La **estadística robusta** (Huber, 1964; Tukey, 1960; Hampel et al., 1986) aborda este problema sustituyendo el estimador de mínimos cuadrados ($\min_\theta \sum_k (y_k - \theta)^2$) por estimadores con punto de ruptura positivo ($\varepsilon^* > 0$) o función de influencia acotada (*bounded influence function*):

1. **Mediana muestral (L1):** Minimiza la suma de desviaciones absolutas $\min_\theta \sum_{k=1}^K |y_k - \theta|$. Posee el máximo punto de ruptura posible ($\varepsilon^* \approx 50\%$): un único modelo atípico no puede desplazar el resultado arbitrariamente cuando $K \ge 3$.
2. **Media recortada (*Trimmed Mean*) y Winsorizada:** Ordena las $K$ estimaciones $y_{(1)} \le y_{(2)} \le \dots \le y_{(K)}$ en cada punto y descarta (recorta) o satura (winsoriza) una fracción $\alpha$ de los extremos inferior y superior antes de promediar el núcleo central. Ofrece un compromiso continuo entre la eficiencia de la media ($\alpha = 0$) y la resistencia de la mediana ($\alpha \to 0.5$).
3. **Estimadores M (*Maximum-likelihood type*):** Generalizan los mínimos cuadrados minimizando $\min_\theta \sum_{k=1}^K \rho\left(\frac{y_k - \theta}{\hat{\sigma}}\right)$, donde $\rho(\cdot)$ crece más lento que $r^2$ para residuos grandes y $\hat{\sigma}$ es una escala robusta como la **MAD** (*Median Absolute Deviation*: $\hat{\sigma} = 1.4826 \cdot \operatorname{median}_k |y_k - \operatorname{median}_j(y_j)|$). Mediante **IRLS** (*Iteratively Reweighted Least Squares*), el estimador M equivale a una media ponderada iterativa donde los pesos dependen de la distancia al consenso central: $w_k^{(t+1)} = \psi(r_k)/r_k$.

#### Robustez estadística vs. calidad perceptual (distinción fundamental)
Un estimador estadísticamente robusto (alto punto de ruptura $\varepsilon^*$, función de influencia acotada respecto a la distribución de las $K$ estimaciones) **no garantiza por sí mismo mejor calidad perceptual**:
- La **robustez estadística** mide únicamente qué tan resistente es el agregador frente a valores extremos dentro del conjunto de modelos de entrada.
- La **calidad perceptual** en SDV-SDI depende de la naturalidad del timbre, la integridad de las colas de reverberación, la limpieza real de *bleed* y la ausencia de artefactos temporales o espaciales.
- Si un detalle musical legítimo (por ejemplo, una sibilancia fina o una cola de reverberación vocal) es capturado solo por una minoría de modelos, un estimador de máxima robustez estadística lo tratará como *outlier* y lo eliminará, empeorando el resultado auditivo respecto a un promedio lineal.

### 1.2 Antecedentes documentados en separación de fuentes de audio

1. **Prácticas en MSST / MVSEP (`median_wave` y `median_fft`):**
   - *Aporte:* En conjuntos de 3 o más modelos (BS-RoFormer, Mel-Band RoFormer, SCNet, HTDemucs), la mediana en dominio temporal (`median_wave`) y en espectrograma (`median_fft`) se utilizan para suprimir artefactos aislados de un modelo débil y producir aislamientos más limpios frente a `bleed` ocasional.
   - *Limitaciones documentadas:*
     - `median_wave` muestra por muestra puede achatar transitorios rápidos (ataques de caja/hi-hat o consonantes vocales) cuando los modelos difieren ligeramente en fase o micro-alineación temporal.
     - `median_fft` aplicada de forma ingenua sobre valores complejos o magnitudes sin coherencia puede introducir discontinuidades (*musical noise*, textura hueca o *phasiness*) cuando los modelos discrepan en armónicos débiles o colas de reverberación.
2. **Mediana geométrica / espacial en coeficientes complejos STFT:**
   - *Aporte:* Para vectores bidimensionales o complejos $z_k \in \mathbb{C}$ (parte real e imaginaria de un bin STFT), la mediana escalar marginal no está bien definida respecto a rotaciones de fase. La **mediana geométrica** (o de Weiszfeld) $\hat{z} = \arg\min_z \sum_{k=1}^K \|z - z_k\|_2$ es invariante a rotación en el plano complejo y evita operar parte real e imaginaria por separado con distinta selección de modelo.
3. **Estimadores M (Huber, Tukey *biweight*) y medias recortadas en fusión de audio:**
   - *Aporte:* En fusión de hipótesis de separación y mejora de voz, la función de pérdida de **Huber** conserva comportamiento cuadrático (eficiencia de promedio suave) cuando los modelos están de acuerdo ($|r_k| \le \delta$) y transiciona a crecimiento lineal (peso decreciente $w_k \propto \delta / |r_k|$) cuando un modelo se desvía bruscamente. Los estimadores **redescendentes** como **Tukey *biweight*** asignan peso exactamente $0$ si $|r_k| > c\hat{\sigma}$, eliminando por completo al modelo discrepante en ese bin $(t,f)$.

### 1.3 Catálogo de variantes estudiadas en Investigación 2

| Variante | Función objetivo / Regla | Punto de ruptura | Requisitos en $K$ | Naturaleza |
| :--- | :--- | :--- | :--- | :--- |
| **1. Mediana estándar** | $\operatorname{median}_k(y_k)$ | $\lfloor (K-1)/2 \rfloor / K$ ($\approx 50\%$) | $K \ge 3$ (impar recomendado) | No lineal, rechazo máximo de *outliers* |
| **2. Mediana geométrica (Vía A compleja)** | $\arg\min_z \sum_{k=1}^K \|z - z_k\|_2$ | $\approx 50\%$ en $\mathbb{C}$ | $K \ge 3$ | No lineal, coherente en plano complejo |
| **3. Media recortada simétrica** | Promedio de $y_{(p+1)} \dots y_{(K-p)}$ | $p / K$ | $K \ge 4$ (para $p=1$ y al menos 2 en núcleo) | Híbrido orden–promedio |
| **4. Media recortada asimétrica** | Recorte distinto en cola inferior vs. superior | Configurable por cola | $K \ge 3$ o $4$ | Sesgo intencional (conservador vs. agresivo) |
| **5. Media winsorizada** | Clampa extremos al umbral $y_{(p+1)}, y_{(K-p)}$ y promedia | $p / K$ | $K \ge 4$ | Más suave que el recorte duro |
| **6. Estimador M de Huber (IRLS)** | $\rho_H(r) = \frac{1}{2}r^2$ si $|r|\le \delta$; $\delta(|r|-\frac{\delta}{2})$ si $|r|>\delta$ | Limitado en influencia ($\psi$ acotada) | $K \ge 3$ | Transición continua media $\leftrightarrow$ mediana |
| **7. Estimador M redescendente (Tukey *biweight* / Cauchy)** | Peso nulo o $\to 0$ para $|r| > c\hat{\sigma}$ | Alto (rechazo total de extremos) | $K \ge 4$ recomendado | Muy selectivo; mayor riesgo de saltos |

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Compatibilidad por cardinalidad ($K_{inst}, K_{voc}$)

A diferencia de la Investigación 1 (donde $K=2$ ya permite un promedio útil), los consensos robustos presentan restricciones estrictas sobre la cantidad de entradas:

- **Con $K = 2$:** **No viable para consensos robustos.** La mediana de 2 valores coincide exactamente con la media aritmética $\frac{y_1+y_2}{2}$; la media recortada y los estimadores M con MAD degeneran porque con dos puntos simétricos respecto a la mediana no existe mayoría que permita distinguir cuál es el *outlier*.
- **Con $K = 3$:** Mínimo operativo para **mediana** (elige 1 de 3 modelos) y para **Huber / Cauchy** (con precaución sobre la estimación de escala MAD cuando 2 de 3 modelos casi coinciden y el tercero difiere). Insuficiente para media recortada simétrica no degenerada (recortar 1 arriba y 1 abajo colapsa en la mediana).
- **Con $K \ge 4$:** Viable para **media recortada asimétrica**, **media winsorizada** y **estimadores M** con mayor estabilidad de escala; si $K$ es par en mediana simple, se promedian los 2 valores centrales $\frac{y_{(K/2)} + y_{(K/2+1)}}{2}$, lo cual suaviza transiciones pero reduce ligeramente el rechazo si hay 2 modelos erráticos en la misma dirección.
- **Con $K \ge 5$ (impar):** Rango óptimo teórico para mediana, media recortada simétrica ($p=1$, promediando los 3 centrales) y estimadores M con MAD estable.

### 2.2 Compatibilidad entre dominios (Vía A vs. Vía B) y condiciones de aplicación

Ambas vías se mantienen como **alternativas comparables**, condicionadas a sus supuestos de validez:

- **Vía B — Consenso robusto de máscaras sobre STFT común ($M_{k,c}^{(proj)}$ o $M_{k,c}^{(mag)} \in [0,1]$):**
  - Las máscaras reales viven en $[0, 1]$, por lo que el ordenamiento $M_{(1)} \le \dots \le M_{(K)}$ está bien definido en todo bin $(t,f)$ y canal $c \in \{L, R\}$.
  - Reutiliza la fase del Mix Original $X_c(t,f)$, evitando que el cambio de modelo elegido de un bin a otro introduzca saltos de fase arbitrarios entre modelos; sin embargo, hereda las limitaciones de $M^{(proj)}/M^{(mag)}$ (pérdida de componente en cuadratura, truncamiento en $[0,1]$ y fase propia del Mix en bins solapados) y la posible inconsistencia STFT al variar la máscara bin a bin.
- **Vía A — Consenso robusto directo en señal (`median_wave` o STFT complejo):**
  - `median_wave` solo es aplicable cuando todas las entradas WAV comparten alineamiento temporal y polaridad/fase coherentes respecto al Mix Original; de lo contrario, la selección muestra a muestra produce distorsión armónica no lineal y atenuación de transitorios.
  - En STFT complejo, no debe aplicarse mediana escalar independiente a $\operatorname{Re}(Z_k)$ e $\operatorname{Im}(Z_k)$; requiere **mediana geométrica en $\mathbb{C}$** o **Huber/Tukey IRLS sobre norma euclídea compleja** $\|Z_{k,c} - \theta\|_2$ (peso real compartido para parte real e imaginaria).

### 2.3 Condiciones de no-aplicabilidad y compatibilidad de modelos

Los consensos robustos **no deben aplicarse** cuando no se cumplen estas condiciones:
- **Cardinalidad insuficiente:** Con $K=2$ son inválidos (degeneran en media o no distinguen *outliers*).
- **Un único modelo claramente superior en detalle fino:** Si en un conjunto de $K$ entradas solo 1 modelo conserva correctamente reverberación vocal, aire o transitorios mientras los otros $K-1$ los mutilan, un consenso robusto estadístico descartará sistemáticamente el detalle legítimo del modelo superior. En ese escenario, la solución no es un agregador robusto sino depurar las entradas o recurrir a criterios de confianza/selección (Investigación 3).
- **Redundancia mayoritaria:** Si la mayoría de los $K$ modelos pertenece a una misma familia con el mismo modo de fallo, la mediana impondrá por mayoría el defecto de esa familia.
- **Incompatibilidad de objetivo acústico (*Karaoke / De-Reverb*):** No mezclar en una misma votación robusta stems de voz completa (Lead + Backing + Reverb) con modelos *Karaoke* (solo Lead) o *De-Reverb* (solo Dry); el estimador interpretará los coros o la reverberación legítima como valores atípicos.

---

## 3. Etapa 3 — Diseño conceptual

### 3.1 Principio invariable y arquitectura dual

Se mantiene intacto el principio rector:
- Rama instrumental ($\widehat{S}_{inst}$ o $M_{inst}$) y rama vocal ($\widehat{S}_{voc}$ o $M_{voc}$) operan de forma **independiente**, con conjuntos $K_{inst}, K_{voc}$ y parámetros robustos que pueden ser distintos.
- Derivación directa desde el Mix Original en estéreo L/R independiente:
  $$SDV_c = Mix_c - \widehat{S}_{inst,c}, \qquad SDI_c = Mix_c - \widehat{S}_{voc,c}, \qquad c \in \{L, R\}$$
- No se impone complementariedad ($M_{inst} + M_{voc} \neq 1$ permitido) ni reconstrucción exacta ($R_c = Mix_c - (SDV_c + SDI_c)$ solo como diagnóstico).

### 3.2 Formulación conceptual de las variantes en Vía B (Máscaras proyectadas)

Sea $m = (M_{1,c}(t,f), \dots, M_{K,c}(t,f)) \in [0,1]^K$ el vector de máscaras en un bin $(t,f)$ y canal $c$:

1. **Mediana:**
   $$M_c^{\text{med}}(t,f) = \operatorname{median}_{k=1..K}\big(M_{k,c}(t,f)\big)$$
   *Variante conservadora vs. agresiva:* Aunque la mediana estándar ocupa el percentil 50, el plan permite estudiar cuantiles ligeramente desplazados (o medias recortadas asimétricas) cuando el criterio musical de SDV difiere del de SDI.

2. **Media recortada (*Trimmed Mean*) simétrica y asimétrica:**
   Ordenando $M_{(1),c}(t,f) \le \dots \le M_{(K),c}(t,f)$:
   $$M_c^{\text{trim}}(t,f) = \frac{1}{K - p_{\text{low}} - p_{\text{high}}} \sum_{i = p_{\text{low}} + 1}^{K - p_{\text{high}}} M_{(i),c}(t,f)$$
   - **Simétrica ($p_{\text{low}} = p_{\text{high}} = p$):** Elimina los $p$ valores más bajos y los $p$ más altos (rechaza tanto falsos negativos extremos como falsos positivos extremos), promediando el resto para conservar suavidad.
   - **Asimétrica (aplicación específica a SDV vs. SDI):**
     - En **SDV** (proteger naturalidad y reverberación vocal frente a sobre-sustracción instrumental): un falso positivo en $M_{inst}$ borra voz de SDV, mientras que un valor ligeramente bajo deja algo de residuo. Recortar la cola superior ($p_{\text{high}} \ge p_{\text{low}}$) protege a la voz contra modelos instrumentales demasiado agresivos.
     - En **SDI** (eliminar toda presencia vocal y sus colas): un falso negativo en $M_{voc}$ deja voz residual (*bleed* vocal en SDI). Recortar la cola inferior ($p_{\text{low}} \ge p_{\text{high}}$) impide que un modelo poco sensible deje pasar la voz al instrumental.
     - *Advertencia:* La asimetría introduce un sesgo sistemático que debe evaluarse contra el riesgo de *bleed* (en SDV) o huecos espectrales (*hollowing* en SDI).

3. **Media winsorizada:**
   En lugar de descartar los extremos $M_{(1)..(p_{\text{low}})}$ y $M_{(K-p_{\text{high}}+1)..(K)}$, se reemplazan por $M_{(p_{\text{low}}+1)}$ y $M_{(K-p_{\text{high}})}$ respectivamente y se promedian los $K$ términos. Conserva peso parcial de los extremos acotando su magnitud.

4. **Estimadores M (Huber y Tukey *biweight*) mediante IRLS:**
   - Se inicializa $\theta^{(0)} = \operatorname{median}_k(M_{k,c}(t,f))$ y la escala robusta local $\hat{\sigma} = \max\big(1.4826 \cdot \operatorname{median}_k |M_{k,c} - \theta^{(0)}|,\ \sigma_{\min}\big)$ (con $\sigma_{\min}$ piso numérico para evitar división por cero cuando todos los modelos coinciden exactamente).
   - Para cada modelo $k$, el residuo normalizado es $u_k = \frac{M_{k,c} - \theta^{(r)}}{\hat{\sigma}}$.
   - **Pesos de Huber** (umbral $\delta$, p. ej. $\delta = 1.345$ estándar para 95% de eficiencia gaussiana):
     $$w_k^{(H)} = \begin{cases} 1, & |u_k| \le \delta \\ \dfrac{\delta}{|u_k|}, & |u_k| > \delta \end{cases}$$
   - **Pesos de Tukey *biweight*** (umbral $c_T$, p. ej. $c_T = 4.685$):
     $$w_k^{(T)} = \begin{cases} \left(1 - \left(\frac{u_k}{c_T}\right)^2\right)^2, & |u_k| < c_T \\ 0, & |u_k| \ge c_T \end{cases}$$
   - Actualización normalizada (3–5 iteraciones IRLS):
     $$\theta^{(r+1)} = \frac{\sum_{k=1}^K \pi_k \, w_k(u_k) \, M_{k,c}}{\sum_{k=1}^K \pi_k \, w_k(u_k)}$$
     donde $\pi_k$ puede ser uniforme ($1/K$) o un peso a priori heredado de Investigación 1.
   - **Ventaja conceptual frente a la mediana pura:** Cuando los $K$ modelos están razonablemente cerca ($|u_k| \le \delta$), **Huber se comporta como el promedio suave de Investigación 1**, preservando micro-dinámica y gradientes sin saltos; solo atenúa un modelo cuando este se comporta como auténtico *outlier* en ese bin $(t,f)$.

### 3.3 Extensión en Vía A (Dominio temporal y STFT complejo)

- En **dominio temporal (`median_wave`)**: $\widehat{S}_c(n) = \operatorname{median}_k(\hat{s}_{k,c}(n))$. No recomendable para estimadores M muestra-a-muestra por costo computacional y falta de sentido perceptual por cruce por cero.
- En **STFT complejo**: Usar **mediana geométrica** o **Huber/Tukey IRLS sobre distancia euclídea compleja** $\|Z_{k,c}(t,f) - \theta(t,f)\|_2$ con peso real compartido para $\operatorname{Re}$ e $\operatorname{Im}$, preservando así la orientación de fase en $\mathbb{C}$.

---

## 4. Etapa 4 — Análisis de riesgos (Énfasis en pérdida de detalles musicales legítimos)

### 4.1 Análisis profundo del dilema central: "Detalle legítimo minoritario vs. Outlier estadístico"

La Sección 4.2 del Plan Maestro exige analizar este riesgo de forma explícita. En separación de fuentes musicales reales, los modelos de IA no cometen errores distribuidos de forma simétrica e independiente alrededor de la verdad ideal:

1. **Pérdida de colas de reverberación vocal y aire en SDV:**
   - *Escenario:* Supóngase $K=3$ modelos instrumentales donde 1 modelo de última generación (e.g., entrenado con alta sensibilidad a la reverberación vocal) logra mantener intacta la cola de reverb y el aire vocal fuera del stem instrumental ($M_{inst, 1} \approx 0.05$), mientras que los otros 2 modelos confunden esa reverberación con un pad ambiental instrumental ($M_{inst, 2} \approx 0.70, M_{inst, 3} \approx 0.65$).
   - *Efecto de la mediana / Tukey biweight:* Estadísticamente, el modelo 1 parece un *outlier*. La mediana elige $0.65$, restando la reverberación vocal del Mix Original y dejando un **SDV seco, antinatural y con colas cortadas**.
2. **Pérdida de consonantes, respiraciones y sibilancias finas en SDI (y preservación en SDV):**
   - *Escenario inverso en SDI:* En una sibilancia breve ("s", "t", "sh") de alta frecuencia (7–11 kHz) mezclada con platillos, solo 1 de 3 modelos vocales detecta con precisión la consonante ($M_{voc,1} \approx 0.85$), mientras otros 2 la confunden con *hi-hat* ($M_{voc,2} \approx 0.15, M_{voc,3} \approx 0.20$).
   - *Efecto robusto:* La mediana escoge $0.20$, dejando escapar la consonante hacia `SDI` como un chasquido vocal fantasma (*bleed*).
3. **Aplastamiento de transitorios en `median_wave`:**
   - Si 3 modelos tienen micro-variaciones de fase de 1–2 muestras en un ataque percusivo, seleccionar la muestra mediana en cada instante $n$ recorta las crestas y genera distorsión armónica impar (*clipping* estadístico local).

**Conclusión de riesgo y salvaguardas operativas:** Los consensos robustos puros **no distinguen por sí solos entre un artefacto atípico de un modelo defectuoso y un detalle musical legítimo captado por una minoría de modelos**. Para evitar eliminar detalles reales:
1. Priorizar en las pruebas comparativas métodos de **influencia acotada suave** (como Huber con $\delta$ moderado y media winsorizada/recortada con piso de retención) frente a rechazos duros (`median` / `tukey_biweight` con peso cero), sin descartar ninguno antes de evaluar auditivamente.
2. Exigir **homogeneidad de entradas** (todos los $K$ modelos de calidad comparable y mismo alcance acústico; no incluir modelos inferiores que mutilen reverb en votación contra un único modelo bueno).
3. Incluir **diagnóstico de desacuerdo minoritario** en zonas de transitorios y decaimientos (colas de reverberación) y someter todo método robusto a **prueba auditiva eliminatoria** sobre esos pasajes frente a la línea base aritmética de Investigación 1.

### 4.2 Otros riesgos técnicos críticos

1. **Riesgo de discontinuidad estéreo L/R (Conmutación asimétrica):**
   - *Mecanismo:* En un mismo bin $(t,f)$, la mediana en el canal $L$ puede seleccionar al Modelo A y en el canal $R$ al Modelo B. Si A y B tienen distinta curva espectral o distinta densidad de máscara en esa banda, el panorama estéreo percibido puede "temblar" o ensancharse artificialmente (*stereo jitter*).
   - *Mitigación conceptual:* Evaluar dos modos en futuras pruebas: (a) selección marginal L/R independiente (estricta por canal), vs. (b) **pesos IRLS conjuntos L/R** calculados sobre la distancia conjunta $\sqrt{|u_{k,L}|^2 + |u_{k,R}|^2}$ para el algoritmo de ponderación robusta, manteniendo máscaras e iSTFT independientes por canal L y R.

2. **Riesgo de inestabilidad de escala MAD cuando modelos coinciden ($\hat{\sigma} \to 0$):**
   - *Mecanismo:* Si en una banda silenciosa o estable 2 de 3 modelos entregan exactamente $0.000$ y el tercero entrega $0.008$, $\text{MAD} = 0$. Sin un piso $\sigma_{\min}$ calibrado en unidades de máscara (p. ej. $\sigma_{\min} \in [0.02, 0.05]$), un residuo minúsculo e inaudible dispara peso $0$ en Tukey o discontinuidad extrema en Huber.

3. **Riesgo de *musical noise* por conmutación bin-a-bin:**
   - *Mecanismo:* En `median_fft` o estimadores redescendentes sin suavizado, saltar discretamente entre modelos de un bin $(t,f)$ al adyacente crea islas espectrales aisladas audibles como burbujeo metálico.
   - *Mitigación documental:* Analizar en futuras comparaciones si el suavizado previo ligero de los pesos robustos $w_k(t,f)$ en tiempo/frecuencia reduce el burbujeo sin invadir el territorio adaptativo de la Investigación 3.

4. **Costo computacional (IRLS vs. ordenamiento):**
   - La mediana y la media recortada requieren solo ordenamiento de tamaño $K$ (muy rápido para $K \le 10$); los estimadores M mediante IRLS multiplican el coste por el número de iteraciones (3–5x), aunque sigue siendo vectorizable sin uso de redes neuronales.

---

## 5. Etapa 5 — Criterios de evaluación

Las evaluaciones objetivas y auditivas se documentan por separado, tomando como **referencia obligatoria de comparación** la **Media aritmética** de Investigación 1 (Vía B y Vía A).

### 5.1 Métricas objetivas específicas para Investigación 2

Las métricas de robustez estadística (dispersión, tasa de recorte, distancia L1/Huber) y las métricas de calidad de audio/perceptuales se reportan **por separado**, porque mayor robustez estadística no implica mayor calidad perceptual. Además de las métricas de la Investigación 1:

- **Tasa de desacuerdo y dispersión inter-modelo:** Medición de $\text{MAD}(t,f)$ e $\text{IQR}(t,f)$ promedio por banda de frecuencia para localizar dónde difieren los $K$ modelos respecto al promedio aritmético.
- **Tasa de atenuación/descarte de minoría:** Porcentaje de bins $(t,f)$ donde un modelo recibe peso reducido (Huber) o nulo (Tukey/Trimmed), desglosado por segmentos de ataque transitorio y colas de baja energía (reverb), para auditar posibles pérdidas de detalle musical legítimo.
- **Flujo espectral (*Spectral Flux*) diferencial:** Comparación del flujo espectral frente a la línea base aritmética para detectar si la conmutación no lineal de mediana/Tukey introduce rugosidad temporal o *musical noise*.
- **Estabilidad de diferencia intercanal ($\Delta \text{ILD}(t,f)$ y correlación L/R):** Verificar que la selección robusta independiente por canal no degrade la imagen estéreo frente al Mix Original ni frente al promedio aritmético.

### 5.2 Criterios de evaluación auditiva específicos

Para decidir si un consenso robusto supera realmente a la media aritmética (Investigación 1):
1. **Prueba de rechazo de *outliers*:** En pasajes donde uno de los $K$ modelos introduce un error obvio (artefacto digital, burbujeo severo o ráfaga de bleed), verificar si el consenso robusto lo limpia de forma audible frente a la media aritmética.
2. **Prueba de preservación de detalles minoritarios (criterio eliminatorio):** Verificar específicamente en:
   - colas largas de reverberación vocal en **SDV** (finales de frase),
   - respiraciones y sibilancias suaves en **SDV** y su ausencia limpia en **SDI**,
   - ataques de caja/platillos/guitarras acústicas en **SDI** (*fullness* y transitorios sin achatamiento).
3. **Ausencia de textura artificial:** Comprobar que no aparece sonido "hueco", metálico o granuloso (*musical noise* / *stereo jitter*) ausente en la media aritmética.

### 5.3 Diseño de comparaciones controladas (Sección 5 del Plan)

1. **Experimento C1 (Efecto del agregador robusto a entradas fijas):** Fijar un mismo conjunto de $K \ge 4$ entradas diversas (idealmente incluyendo 3 modelos fuertes diversos y 1 caso controlado con bleed o fallo parcial) y comparar sobre Vía B ($M^{(proj)}$):
   - Referencia: Media aritmética (Inv. 1)
   - Mediana
   - Media recortada simétrica ($p=1$) y asimétrica (conservadora SDV / agresiva SDI)
   - Estimador M de Huber (IRLS, $\delta=1.345$, piso $\sigma_{\min}$)
   - Estimador M de Tukey *biweight* ($c_T=4.685$)
2. **Experimento C2 (Vía A `median_wave` vs. Vía B Mediana de máscaras):** Fijar las mismas entradas y comparar `median_wave` (y mediana geométrica STFT) frente a mediana de máscaras proyectadas $M^{(proj)}$, evaluando pérdida de transitorios y agudos.

---

## 6. Etapa 6 — Especificación técnica (Conceptual, sin implementación)

### 6.1 Contrato de entradas y validaciones heredadas (Infraestructura común, Sec. 6)

Reutiliza íntegramente el contrato variable y las 5 validaciones previas sin alterar audio definidas en la Investigación 1 (`sample_rate` idéntico al Mix, estéreo 2 canales L/R exactos, longitud exacta en muestras sin desplazamientos ocultos, finitud sin `NaN`/`Inf` y hashes SHA-256), añadiendo una **regla de cardinalidad mínima**:

- Para `median`, `huber`, `tukey_biweight`: exigir $K \ge 3$ en la rama correspondiente (rechazar o emitir error de configuración si $K < 3$).
- Para `trimmed_mean` y `winsorized_mean`: exigir $K - p_{\text{low}} - p_{\text{high}} \ge 2$ (típicamente $K \ge 4$ para recorte simétrico $p=1$; si $K=3$, no permitir recorte bilateral que colapsa en mediana silenciosamente sin declararlo).
- Declarar metadato `target_scope` homogéneo por rama (`full_vocal_with_reverb` vs. `instrumental_full`) para impedir mezclar stems incompatibles (p. ej. Karaoke *dry-only* con vocal completo) dentro de la misma votación robusta.

### 6.2 Parámetros específicos de Investigación 2

Configurables independientemente para `branch_sdv` (instrumental) y `branch_sdi` (vocal):

- `fusion_domain`: `"mask_stft"` (Vía B) | `"waveform"` (Vía A temporal, solo `"median"`) | `"complex_stft"` (Vía A espectral complejo, `"geometric_median"` o `"huber_complex"`).
- `mask_extraction_mode` (si `"mask_stft"`): `"projected_real"` ($M^{(proj)} \in [0, 1]$) | `"magnitude_ratio"` ($M^{(mag)} \in [0, 1]$).
- `stft_params` (si `"mask_stft"` o `"complex_stft"`): idénticas condiciones COLA/NOLA y manejo simétrico de bordes especificadas en Investigación 1.
- `robust_method`: `"median"` | `"geometric_median"` | `"trimmed_mean"` | `"winsorized_mean"` | `"huber_irls"` | `"tukey_biweight_irls"` | `"huber_complex"`.
- `trim_params` (si trimmed/winsorized): `p_low` (entero $\ge 0$), `p_high` (entero $\ge 0$).
- `m_estimator_params` (si Huber/Tukey):
  - `threshold`: $\delta$ (Huber, valor inicial de estudio `1.345`) o $c_T$ (Tukey, valor inicial de estudio `4.685`).
  - `scale_floor`: $\sigma_{\min}$ (piso de escala para evitar colapso cuando $\text{MAD}=0$; requiere calibración experimental en rango de máscara o magnitud compleja).
  - `max_iters`: `5` (con criterio de convergencia por tolerancia).
  - `prior_weights` ($\pi_k$): uniforme $1/K$ por defecto (o pesos previos normalizados).
- `stereo_weight_coupling` (para IRLS): `"independent_lr"` | `"joint_lr_distance"` (mantiene procesamiento de señales $L$ y $R$ independiente, acoplando únicamente el factor de atenuación de *outliers* si se evalúa reducir *stereo jitter*).

### 6.3 Secuencia operativa por canal $c \in \{L, R\}$

Para **Vía B (`mask_stft`)** en rama instrumental (y análoga e independiente en rama vocal):
1. Calcular $X_c(t,f)$ y $\widehat{S}_{inst,k,c}(t,f)$ sobre la STFT común (COLA/NOLA).
2. Extraer $M_{inst,k,c}(t,f) \in [0, 1]$ para $k = 1 \dots K_{inst}$.
3. Aplicar el operador robusto configurado sobre la dimensión $k$ en cada $(t,f)$ para obtener $M_{inst,c}(t,f) \in [0, 1]$.
4. Derivar desde el Mix Original:
   $$SDV_c(n) = \operatorname{iSTFT}\Big(\big(1 - M_{inst,c}(t,f)\big) \cdot X_c(t,f)\Big)$$

Para **Vía A (`waveform` / `median_wave`)**:
$$\widehat{S}_{inst,c}(n) = \operatorname{median}_{k=1..K_{inst}}\big(\hat{s}_{inst,k,c}(n)\big), \qquad SDV_c(n) = x_c(n) - \widehat{S}_{inst,c}(n)$$

Para **Vía A (`complex_stft` con `geometric_median` o `huber_complex`)**:
1. Calcular $\widehat{S}_{inst,k,c}(t,f) = \operatorname{STFT}\{\hat{s}_{inst,k,c}\}$ sobre la STFT común (COLA/NOLA).
2. En cada $(t,f)$, estimar $\widehat{S}_{inst,c}(t,f) \in \mathbb{C}$ minimizando la distancia euclídea compleja $\sum_k \| \widehat{S}_{inst,k,c} - \theta \|_2$ (algoritmo iterativo de Weiszfeld con estabilización $\varepsilon$ para `geometric_median`) o mediante IRLS sobre norma compleja $\| \widehat{S}_{inst,k,c} - \theta \|_2 / \hat{\sigma}$ (`huber_complex`).
3. Reconstruir al dominio temporal y derivar desde el Mix Original:
   $$SDV_c(n) = x_c(n) - \operatorname{iSTFT}\big(\widehat{S}_{inst,c}(t,f)\big)$$

### 6.4 Salidas y trazabilidad adicional

Además de `SDV.wav`, `SDI.wav` y `report.json` estándar:
- Registrar en `report.json` métricas diagnósticas de comportamiento robusto: porcentaje de bins donde al menos un modelo recibió peso reducido o nulo (desglosado por bandas y segmentos de ataque/decaimiento cuando aplique), MAD promedio y distribución del residuo $R_c = Mix_c - (SDV_c + SDI_c)$. No se incluyen registros masivos por bin ni telemetría en interfaz.

---

## 7. Etapa 7 — Auditoría documental

### 7.1 Consistencia con las Reglas Invariables y Sección 10

| Criterio del Plan Maestro | Verificación en Investigación 2 | Estado |
| :--- | :--- | :--- |
| SDV y SDI derivados siempre del Mix Original (Regla 1) | Cumplido: $SDV = Mix - \widehat{S}_{inst}$ y $SDI = Mix - \widehat{S}_{voc}$ | Conforme |
| Consensos vocal e instrumental independientes (Regla 2) | Cumplido: métodos robustos, umbrales y $K$ independientes | Conforme |
| Modelos, servicios, stems y $K$ variables (Regla 3) | Cumplido: cardinalidad variable con mínimos claros ($K\ge 3$ o $K\ge 4$) | Conforme |
| Sin complementariedad forzada ni suma exacta al Mix (Reglas 4–5) | Cumplido: sin restricción $M_{inst}+M_{voc}=1$; residuo $R_c$ diagnóstico | Conforme |
| Procesamiento estéreo L/R sin downmix mono (Regla 6) | Cumplido: evaluación por canal L y R; opción documentada de distancia conjunta solo para peso IRLS sin mezclar señales | Conforme |
| Análisis del riesgo de eliminar detalles musicales minoritarios (Sec. 4.2) | Cumplido: analizado detalladamente en Etapa 4.1 (reverb, sibilantes, transitorios) | Conforme |
| Sin normalización, EQ, limitación, dither, remuestreo ni cambio de fase (Sec. 10) | Cumplido: prohibiciones respetadas en contrato y especificación | Conforme |
| Sin implementación ni declaración de ganador sin prueba real (Sec. 10) | Cumplido: estado estrictamente documental | Conforme |

### 7.2 Viabilidad técnica e interacción con otras investigaciones

- **Viabilidad:** Todas las variantes descritas (mediana, media recortada, winsorizada, Huber IRLS y Tukey *biweight* IRLS) son matemáticamente cerradas, deterministas, no requieren entrenamiento supervisado ni *ground truth*, y son 100% compatibles con la infraestructura común de entradas variables especificada en la Investigación 1.
- **Frontera con Investigación 3 (Consensos adaptativos) e Investigación 4 (Estadísticos):**
  - Los estimadores M (IRLS) ajustan pesos por bin $(t,f)$ en función del acuerdo estadístico entre modelos, lo cual los sitúa cerca de la frontera con las Investigaciones 3 y 4; sin embargo, en Investigación 2 siguen un criterio puramente **robusto de rechazo de valores atípicos respecto a la tendencia central**, sin selección de modelo por características locales de la mezcla (Inv. 3) ni modelado probabilístico/covarianza de fuentes (Inv. 4).

### 7.3 Robustez estadística vs. calidad perceptual (verificación documental)

La auditoría confirma explícitamente la separación entre ambos conceptos:
- Un estimador con mayor punto de ruptura (p. ej. `median` o `tukey_biweight` frente a `huber_irls` o media aritmética) solo garantiza mayor insensibilidad matemática a valores extremos entre modelos, **no mejor sonido**.
- Ningún método robusto de Investigación 2 ha sido ejecutado ni evaluado auditivamente sobre música real; su utilidad real frente a la línea base aritmética de Investigación 1 queda condicionada a pruebas controladas futuras donde se verifique tanto la supresión de *outliers* como la conservación íntegra de detalles musicales minoritarios.

---

## 8. Etapa 8 — Cierre documental (Pendiente de aprobación)

### 8.1 Posición exacta en la secuencia del Plan Maestro (Opción C)

- **Investigación 1:** Cerrada (`aprobado documentalmente`; ejecución y pruebas **`no ejecutado`** / **`no evaluado`**).
- **Investigación 2 (este documento):** **`en investigación`** — propuesta de cierre documental revisada tras auditoría técnica; **requiere aprobación explícita antes de iniciar formalmente la Investigación 3**.
- **Investigación 3:** **`pendiente`** (bloqueada hasta cierre formal de Investigación 2).
- **Evaluación objetiva y prueba auditiva real de Investigación 2:** **`no ejecutado` / `no evaluado`** (bloqueado por Sección 10).
- **Implementación de motor:** **`no implementado`**.

### 8.2 Decisiones propuestas para registro

1. **Inviabilidad de consensos robustos con $K = 2$:** Todo consenso robusto requiere $K \ge 3$ (para mediana y Huber/Tukey con precaución) y $K \ge 4$ para medias recortadas/winsorizadas no degeneradas.
2. **Homogeneidad de definición acústica dentro de la votación:** No mezclar en una misma votación robusta stems de definición incompatible (p. ej. Karaoke *Lead-only* o *De-Reverb* junto a stems de voz completa), ni aplicar agregación robusta dura cuando un único modelo bueno difiere sistemáticamente en detalle fino respecto a modelos inferiores.
3. **Evaluación paralela de variantes suaves y estrictas sin declarar ganador:** Contrastar experimentalmente variantes suaves (`huber_irls`, `trimmed_mean`, `winsorized_mean`) frente a variantes estrictas (`median`, `tukey_biweight_irls`) y frente a las líneas base aritméticas de Investigación 1, verificando como criterio eliminatorio que no se eliminen colas de reverberación, sibilancias ni transitorios legítimos.
4. **Comparabilidad entre Vía A y Vía B:** Mantener `median_wave`, `complex_stft` robusto y consenso robusto sobre máscaras proyectadas/magnitud como alternativas comparables, sin declarar ganador previo a las pruebas.

### 8.3 Cuestiones abiertas y limitaciones heredadas

- **Imposibilidad intrínseca de distinguir "mejor modelo minoritario" de "modelo con error":** Un estimador robusto puramente basado en consenso central penaliza al único modelo que acierte cuando la mayoría falle. Resolver ese caso específico exige criterios de confianza o selección dependientes de la mezcla, lo cual motiva la **Investigación 3 — Consensos adaptativos y selección**.
- **Calibración empírica pendiente:** Los umbrales $\delta$ (Huber), $c_T$ (Tukey), el piso $\sigma_{\min}$ y la asimetría $(p_{\text{low}}, p_{\text{high}})$ en media recortada no pueden fijarse por teoría; requieren experimentos controlados sobre música real cuando se autorice la fase experimental.
- **Impacto real en imagen estéreo L/R:** Falta verificar auditivamente en qué casos la selección marginal independiente por canal L/R introduce *stereo jitter* y si el acoplamiento de pesos de atenuación (`joint_lr_distance`) lo mitiga sin alterar la espacialidad natural.

---
*Documento actualizado tras auditoría técnica independiente. Pendiente de revisión y aprobación de cierre formal de la Investigación 2 antes de comenzar la Investigación 3.*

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

La **estadística robusta** (Huber, 1964; Donoho & Huber, 1983; Hampel et al., 1986) aborda este problema sustituyendo la pérdida cuadrática ($\min_\theta \sum_k (y_k - \theta)^2$) por estimadores caracterizados por **tres propiedades distintas** que no deben confundirse entre sí:

- **Punto de ruptura finito ($\varepsilon^*$):** Fracción mínima de observaciones contaminadas (Donoho & Huber, 1983) que puede desplazar el estimador sin cota (o hasta el extremo opuesto de un intervalo acotado $[0,1]$). Se expresa mediante $m_{\text{break}}$ (mínimo de entradas contaminadas que rompen el estimador, $\varepsilon^*_{\text{break}} = m_{\text{break}}/K$) y su complemento $m_{\max} = m_{\text{break}} - 1$ (máximo de contaminaciones toleradas sin ruptura).
- **Función de influencia acotada ($\operatorname{IF}$):** Propiedad por la cual $\psi(r)$ está acotada ($\sup_r |\psi(r)| < \infty$), limitando el efecto de un residuo aislado cuando la escala $\hat{\sigma}$ es fija.
- **Función redescendente:** Caso particular de $\operatorname{IF}$ acotada donde $\psi(r) \to 0$ para $|r| \to \infty$ (en Tukey *biweight*, $\psi(r)=0$ para $|r|\ge c_T$). Permite anular el peso de valores muy alejados, pero vuelve **no convexa** la función objetivo $\sum \rho(r_k)$, haciendo que la solución dependa de la inicialización $\theta^{(0)}$, de $\hat{\sigma}$ y de posibles mínimos locales.

Bajo estas definiciones, las familias estudiadas son:

1. **Mediana muestral (L1):** Minimiza $\sum_{k=1}^K |y_k - \theta|$. Convención usada: para $K$ impar, $y_{((K+1)/2)}$; para $K$ par, el promedio central $\frac{y_{(K/2)} + y_{(K/2+1)}}{2}$. Tolera $m_{\max} = \lfloor (K-1)/2 \rfloor$ valores atípicos y rompe con $m_{\text{break}} = \lfloor (K+1)/2 \rfloor$ ($\varepsilon^*_{\text{break}} = \frac{\lfloor (K+1)/2 \rfloor}{K}$). En particular, para $K$ par solo tolera $\frac{K}{2} - 1$ contaminaciones (p. ej. con $K=4$ tolera $1/4 = 25\%$ y rompe con $2/4 = 50\%$).
2. **Media recortada (*Trimmed Mean*) y Winsorizada:** Ordena $y_{(1)} \le \dots \le y_{(K)}$ y descarta (recorta) o satura al valor umbral (winsoriza) $p_{\text{low}}$ extremos inferiores y $p_{\text{high}}$ extremos superiores. Su punto de ruptura depende directamente de $p_{\text{low}}, p_{\text{high}}$ (véase Etapa 3.2).
3. **Estimadores M (*Maximum-likelihood type*):** Minimizan $\sum_{k=1}^K \rho\left(\frac{y_k - \theta}{\hat{\sigma}}\right)$ usando una escala robusta como la **MAD** ($\hat{\sigma}_0 = 1.4826 \cdot \operatorname{median}_k |y_k - \operatorname{median}_j(y_j)|$) acotada inferiormente por $\sigma_{\min} > 0$, resueltos mediante **IRLS** (*Iteratively Reweighted Least Squares*).
   - **Huber** ($\rho_H$ convexa, $\psi$ acotada pero no redescendente): no asigna peso nulo ($w_k^{(H)} > 0$ siempre). Con $\hat{\sigma}>0$ fijo y $\pi_k>0$, la **función objetivo** $J_H(\theta)=\sum_k \pi_k \rho_H(\|y_k-\theta\|/\hat{\sigma})$ es **convexa**; sin embargo, conviene distinguir tres aspectos: (a) la *convexidad* del objetivo no garantiza por sí sola **unicidad estricta del minimizador** ($\rho_H$ es cuadrática únicamente en $|u|\le\delta$ y lineal en $|u|>\delta$, por lo que un mínimo único requiere condiciones adicionales como contar con observaciones activas en la zona cuadrática y evitar mesetas de mediana plana), y (b) tampoco garantiza la **convergencia efectiva del procedimiento IRLS** en un presupuesto finito `max_iters` bajo tolerancia `tol` sin protección ante estancamiento o invalidez numérica (por lo que se aplica el fallback por objetivo de la Etapa 6.3). Además, en $K$ pequeño ($K=3$) con MAD inestable o escala mínima $\sigma_{\min}$, su resistencia efectiva depende de $\delta \hat{\sigma}$ y no posee una garantía universal de punto de ruptura independiente de la escala.
   - **Tukey *biweight*** ($\rho_T$ no convexa, $\psi$ acotada y redescendente): anula pesos para $|u_k| \ge c_T$, pero **no garantiza un punto de ruptura superior al de Huber o la mediana** porque la no convexidad puede atrapar a IRLS en mínimos locales, colapsar a todos los pesos nulos si $\hat{\sigma}$ es subestimado, o retener *outliers* agrupados si $\hat{\sigma}$ queda sobreestimado.

#### Robustez estadística vs. calidad perceptual (distinción fundamental)
Un estimador estadísticamente robusto (alto punto de ruptura $\varepsilon^*$ o función de influencia acotada respecto a la distribución de las $K$ estimaciones) **no garantiza por sí mismo mejor calidad perceptual**:
- La **robustez estadística** mide únicamente qué tan resistente es el agregador frente a discrepancias numéricas dentro del conjunto de modelos de entrada.
- La **calidad perceptual** en SDV-SDI depende de la naturalidad vocal, la espacialidad estéreo, la integridad de las colas de reverberación, la limpieza instrumental y la ausencia de artefactos temporales o espectrales.
- Un modelo atenuado o descartado por un agregador robusto representa únicamente un **desacuerdo estadístico respecto a la tendencia central del conjunto**, **no necesariamente un error acústico**. Si un modelo minoritario conserva consonantes, respiraciones, transitorios, colas de reverberación o detalles instrumentales legítimos que los demás modelos suprimieron, un estimador con alta robustez estadística los descartará y degradará la calidad auditiva.

### 1.2 Antecedentes documentados en separación de fuentes de audio

1. **Prácticas en MSST / MVSEP (`median_wave` y `median_fft`):**
   - *Aporte:* En conjuntos de 3 o más modelos (BS-RoFormer, Mel-Band RoFormer, SCNet, HTDemucs), la mediana en dominio temporal (`median_wave`) y en espectrograma (`median_fft`) se utilizan para suprimir artefactos aislados de un modelo débil y producir aislamientos más limpios frente a `bleed` ocasional.
   - *Limitaciones documentadas:*
     - `median_wave` muestra por muestra puede achatar transitorios rápidos (ataques de caja/hi-hat o consonantes vocales) cuando los modelos difieren ligeramente en fase o micro-alineación temporal.
     - `median_fft` aplicada de forma ingenua sobre valores complejos o magnitudes sin coherencia puede introducir discontinuidades (*musical noise*, textura hueca o *phasiness*) cuando los modelos discrepan en armónicos débiles o colas de reverberación.
2. **Mediana geométrica / espacial en coeficientes complejos STFT:**
   - *Aporte:* Para vectores bidimensionales o complejos $z_k \in \mathbb{C}$ (parte real e imaginaria de un bin STFT), la mediana escalar marginal no está bien definida respecto a rotaciones de fase. La **mediana geométrica** (o de Weiszfeld) $\hat{z} = \arg\min_z \sum_{k=1}^K \|z - z_k\|_2$ es invariante a rotación en el plano complejo y evita operar parte real e imaginaria por separado con distinta selección de modelo.
3. **Estimadores M (Huber, Tukey *biweight*) y medias recortadas en fusión de audio:**
   - *Aporte:* En fusión de hipótesis de separación y mejora de voz, la función de pérdida de **Huber** conserva comportamiento cuadrático cuando los modelos están de acuerdo ($|u_k| \le \delta$) y transiciona a peso decreciente $w_k = \delta / |u_k|$ cuando discrepan. Los estimadores **redescendentes** como **Tukey *biweight*** asignan peso $0$ cuando $|u_k| \ge c_T$, lo que exige inicialización robusta y manejo determinista de casos degenerados.

### 1.3 Catálogo de variantes estudiadas en Investigación 2

| Variante | Función objetivo / Regla | Tolerancia ($m_{\max}$) y ruptura ($\varepsilon^*_{\text{break}}$) | Requisitos en $K$ | Propiedades de influencia / convexidad |
| :--- | :--- | :--- | :--- | :--- |
| **1. Mediana estándar** | Impar: $y_{((K+1)/2)}$; Par: $\frac{y_{(K/2)}+y_{(K/2+1)}}{2}$ | $m_{\max}=\lfloor\frac{K-1}{2}\rfloor$; $\varepsilon^*_{\text{break}}=\frac{\lfloor(K+1)/2\rfloor}{K}$ | $K \ge 3$ ($K=4$ solo tolera 1 = 25%) | $\operatorname{IF}$ acotada (escalón), convexa (L1) |
| **2. Mediana geométrica (Vía A compleja)** | $\arg\min_{z\in\mathbb{C}} \sum_{k=1}^K \|z - z_k\|_2$ | $m_{\max}=\lfloor\frac{K-1}{2}\rfloor$; $\varepsilon^*_{\text{break}}=\frac{\lfloor(K+1)/2\rfloor}{K}$ | $K \ge 3$ | $\operatorname{IF}$ acotada en $\mathbb{C}$, convexa |
| **3. Media recortada simétrica** | Promedio de $y_{(p+1)} \dots y_{(K-p)}$ | $m_{\max}=p$; $\varepsilon^*_{\text{break}}=\frac{p+1}{K}$ | $K \ge 4$ ($K-2p \ge 2$) | $\operatorname{IF}$ acotada (no redescendente suave) |
| **4. Media recortada asimétrica** | Promedio de $y_{(p_{\text{low}}+1)} \dots y_{(K-p_{\text{high}})}$ | Por cola: $\frac{p_{\text{low}}+1}{K}$ / $\frac{p_{\text{high}}+1}{K}$; Global: $\frac{\min(p_{\text{low}},p_{\text{high}})+1}{K}$ | $K \ge 3$ o $4$ ($K-p_{\text{low}}-p_{\text{high}} \ge 2$) | Sesgo direccional; sin protección si una cola tiene $p=0$ |
| **5. Media winsorizada** | Clampa $p_{\text{low}}$ inf. a $y_{(p_{\text{low}}+1)}$ y $p_{\text{high}}$ sup. a $y_{(K-p_{\text{high}})}$ | Idéntica a recortada: $\varepsilon^*_{\text{break, global}}=\frac{\min(p_{\text{low}},p_{\text{high}})+1}{K}$ | $K \ge 4$ (simétrica) | $\operatorname{IF}$ acotada; mayor peso en bordes |
| **6. Estimador M de Huber (IRLS)** | $\rho_H(u) = \frac{1}{2}u^2$ ($|u|\le\delta$), $\delta(|u|-\frac{\delta}{2})$ ($|u|>\delta$) | Depende de $\hat{\sigma}$ y $\theta^{(0)}$ (sin peso nulo; con $K=3$ sensible a $\sigma_{\min}$) | $K \ge 3$ | $\operatorname{IF}$ acotada, no redescendente, convexa dado $\hat{\sigma}$ |
| **7. Estimador M redescendente (Tukey *biweight*)** | $w^{(T)}=0$ para $|u|\ge c_T$ | Depende de $\theta^{(0)}$, $\hat{\sigma}$ y mínimos locales (sin garantía superior incondicional) | $K \ge 4$ recomendado | $\operatorname{IF}$ acotada y **redescendente**, **no convexa** |

---

## 2. Etapa 2 — Análisis de compatibilidad

### 2.1 Compatibilidad por cardinalidad ($K_{inst}, K_{voc}$)

A diferencia de la Investigación 1 (donde $K=2$ ya permite un promedio útil), los consensos robustos presentan restricciones estrictas sobre la cantidad de entradas:

- **Con $K = 2$:** **No viable para consensos robustos.** La mediana de 2 valores coincide con la media aritmética $\frac{y_1+y_2}{2}$ ($m_{\max}=0$, $\varepsilon^*_{\text{break}}=1/2$); la media recortada y los estimadores M con MAD degeneran porque con dos puntos equidistantes de la mediana no existe mayoría que permita distinguir un desacuerdo.
- **Con $K = 3$:** Mínimo operativo para **mediana** ($m_{\max}=1$, $\varepsilon^*_{\text{break}}=2/3$) y para **Huber** con escala acotada $\sigma_{\min}$. **Caso crítico de $\text{MAD}=0$:** si 2 de 3 modelos coinciden exactamente en un valor (frecuente en máscaras saturadas en $0$ o $1$), $\text{MAD}=0$ sin importar la distancia al tercer modelo, por lo que $\hat{\sigma}$ colapsa al piso $\sigma_{\min}$ y la sensibilidad de IRLS queda gobernada enteramente por $\sigma_{\min}$. No recomendable para Tukey *biweight* ni para media recortada simétrica (que colapsa en mediana).
- **Con $K = 4$ (par):** Viable para **media recortada simétrica** ($p=1$, tolera $1/4=25\%$ y rompe con $2/4=50\%$), **media winsorizada**, **mediana** (bajo convención $\frac{y_{(2)}+y_{(3)}}{2}$, que también tolera solo $m_{\max}=1$ y rompe con $2/4=50\%$, no $50\%$ tolerado) y estimadores M con menor fragilidad de escala que $K=3$.
- **Con $K \ge 5$ (impar):** Rango más estable para mediana ($m_{\max}=2$, $\varepsilon^*_{\text{break}}=3/5$), media recortada simétrica ($p=1$, promediando los 3 centrales) y estimadores M con MAD menos degenerada.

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

1. **Mediana (con convención explícita para $K$ par e impar):**
   $$M_c^{\text{med}}(t,f) = \begin{cases} M_{((K+1)/2), c}(t,f), & K \text{ impar} \\ \dfrac{M_{(K/2), c}(t,f) + M_{(K/2 + 1), c}(t,f)}{2}, & K \text{ par} \end{cases}$$
   *Justificación de ruptura finita:* Con $K$ impar, contaminar $\frac{K-1}{2}$ entradas deja intacto el rango $(K+1)/2$. Con $K$ par y promedio central, contaminar $\frac{K}{2}$ entradas hacia un mismo extremo invade $M_{(K/2)}$ o $M_{(K/2+1)}$, rompiendo la media central; por ello solo tolera $m_{\max} = \frac{K}{2} - 1$ y su umbral de ruptura es $\varepsilon^*_{\text{break}} = \frac{K/2}{K} = 0.5$. En general, $m_{\max} = \lfloor (K-1)/2 \rfloor$ y $\varepsilon^*_{\text{break}} = \frac{\lfloor (K+1)/2 \rfloor}{K}$.

2. **Media recortada (*Trimmed Mean*) simétrica y asimétrica:**
   Ordenando $M_{(1),c}(t,f) \le \dots \le M_{(K),c}(t,f)$, con $p_{\text{low}}, p_{\text{high}} \ge 0$ y $K - p_{\text{low}} - p_{\text{high}} \ge 2$:
   $$M_c^{\text{trim}}(t,f) = \frac{1}{K - p_{\text{low}} - p_{\text{high}}} \sum_{i = p_{\text{low}} + 1}^{K - p_{\text{high}}} M_{(i),c}(t,f)$$
   - **Justificación de ruptura:** Al descartar los $p_{\text{low}}$ menores y los $p_{\text{high}}$ mayores, cualquier corrupción de hasta $p_{\text{low}}$ valores hacia abajo (o $p_{\text{high}}$ valores hacia arriba) queda expulsada fuera de la suma. En cuanto hay $p_{\text{low}}+1$ valores corruptos por abajo (o $p_{\text{high}}+1$ por arriba), uno entra en el núcleo promediado:
     $$\varepsilon^*_{\text{break, low}} = \frac{p_{\text{low}}+1}{K}, \qquad \varepsilon^*_{\text{break, high}} = \frac{p_{\text{high}}+1}{K}, \qquad \varepsilon^*_{\text{break, global}} = \frac{\min(p_{\text{low}}, p_{\text{high}})+1}{K}$$
   - **Simétrica ($p_{\text{low}} = p_{\text{high}} = p$):** Tolera $m_{\max} = p$ en cualquier dirección ($\varepsilon^*_{\text{break}} = \frac{p+1}{K}$).
   - **Asimétrica (sesgo direccional controlado para SDV vs. SDI):**
     - En **SDV** ($p_{\text{high}} > p_{\text{low}}$): recorta modelos instrumentales con máscaras más altas para proteger voz y reverberación, pero **si $p_{\text{low}} = 0$, el punto de ruptura global cae a $1/K$ ($m_{\max,\text{global}}=0$)**, dejando sin protección la cola inferior.
     - En **SDI** ($p_{\text{low}} > p_{\text{high}}$): recorta modelos vocales poco sensibles para evitar *bleed* vocal, con la misma pérdida de protección global si $p_{\text{high}} = 0$.
     - *Advertencia:* La asimetría introduce un sesgo sistemático que debe evaluarse frente a *bleed* en SDV o huecos espectrales (*hollowing*) en SDI.

3. **Media winsorizada (simétrica y asimétrica):**
   $$M_c^{\text{win}}(t,f) = \frac{1}{K} \left( p_{\text{low}}\,M_{(p_{\text{low}}+1),c} + \sum_{i = p_{\text{low}} + 1}^{K - p_{\text{high}}} M_{(i),c} + p_{\text{high}}\,M_{(K - p_{\text{high}}),c} \right)$$
   - **Justificación de ruptura:** Los valores sustituidos $M_{(p_{\text{low}}+1)}$ y $M_{(K-p_{\text{high}})}$ permanecen libres de contaminación siempre que haya $\le p_{\text{low}}$ extremos bajos o $\le p_{\text{high}}$ extremos altos. Por tanto, su tolerancia y punto de ruptura son **exactamente iguales** a los de la media recortada equivalente ($\varepsilon^*_{\text{break, global}} = \frac{\min(p_{\text{low}}, p_{\text{high}})+1}{K}$), diferenciándose únicamente en la ponderación relativa de las observaciones frontera.

4. **Estimadores M (Huber y Tukey *biweight*) mediante IRLS:**
   - Inicialización determinista: $\theta^{(0)} = M_c^{\text{med}}(t,f)$ y escala $\hat{\sigma} = \max\big(1.4826 \cdot \operatorname{median}_k |M_{k,c} - \theta^{(0)}|,\ \sigma_{\min}\big)$ con $\sigma_{\min} > 0$.
   - Residuo normalizado: $u_k^{(r)} = \frac{M_{k,c} - \theta^{(r)}}{\hat{\sigma}}$.
   - **Pesos de Huber** (umbral $\delta > 0$, valor de estudio `1.345`):
     $$w_k^{(H)}(u) = \begin{cases} 1, & |u| \le \delta \\ \dfrac{\delta}{|u|}, & |u| > \delta \end{cases}$$
   - **Pesos de Tukey *biweight*** (umbral $c_T > 0$, valor de estudio `4.685`):
     $$w_k^{(T)}(u) = \begin{cases} \left(1 - \left(\frac{u}{c_T}\right)^2\right)^2, & |u| < c_T \\ 0, & |u| \ge c_T \end{cases}$$
   - Actualización normalizada (con reglas deterministas de fallback si $\sum \pi_k w_k = 0$ o falta de convergencia, detalladas en Etapa 6.3):
     $$\theta^{(r+1)} = \frac{\sum_{k=1}^K \pi_k \, w_k(u_k^{(r)}) \, M_{k,c}}{\sum_{k=1}^K \pi_k \, w_k(u_k^{(r)})}$$
   - **Comportamiento frente a la mediana:** Cuando $|u_k| \le \delta$, Huber coincide localmente con un promedio ponderado suave (preservando transiciones continuas); cuando un modelo discrepa ampliamente, lo atenúa como desacuerdo estadístico, sujeto a la limitación de escala cuando $K$ es pequeño y sin garantía de que el modelo atenuado sea acústicamente erróneo.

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

**Conclusión de riesgo y salvaguardas operativas (H14):** Un modelo atenuado o descartado por cualquier método robusto indica **exclusivamente desacuerdo estadístico** respecto a la tendencia central de los $K$ modelos, **no un error acústico comprobado**. Un modelo minoritario puede estar aportando consonantes, respiraciones, transitorios, reverberación vocal o detalles instrumentales legítimos que los demás modelos perdieron. Para evitar eliminar detalles musicales reales:
1. Priorizar en las pruebas comparativas métodos de **influencia acotada suave** (como Huber con $\delta$ moderado y media winsorizada/recortada con piso de retención) frente a rechazos duros (`median` / `tukey_biweight` con peso cero), sin declarar ganador antes de evaluar auditivamente.
2. Exigir **homogeneidad de entradas** (todos los $K$ modelos de calidad comparable y mismo alcance acústico; no incluir modelos inferiores que mutilen reverb en votación contra un único modelo bueno).
3. Incluir **diagnóstico de desacuerdo estadístico minoritario** en zonas de transitorios y decaimientos (colas de reverberación) y someter todo método robusto a **prueba auditiva eliminatoria** sobre esos pasajes frente a la línea base aritmética de Investigación 1.

### 4.2 Otros riesgos técnicos críticos

1. **Riesgo de discontinuidad estéreo L/R (Conmutación asimétrica):**
   - *Mecanismo:* En un mismo bin $(t,f)$, la mediana en el canal $L$ puede seleccionar al Modelo A y en el canal $R$ al Modelo B. Si A y B tienen distinta curva espectral o distinta densidad de máscara en esa banda, el panorama estéreo percibido puede "temblar" o ensancharse artificialmente (*stereo jitter*).
   - *Mitigación conceptual:* Evaluar dos modos en futuras pruebas: (a) selección marginal L/R independiente (estricta por canal), vs. (b) **`joint_lr_distance`** (véase formulación completa en Etapa 6.3), que normaliza cada canal por su propia escala $\hat{\sigma}_c$ y usa distancia RMS con protección contra canales silenciosos para acoplar únicamente el peso IRLS, manteniendo las estimaciones e iSTFT independientes por canal L y R.

2. **Riesgo de colapso de escala MAD ($\text{MAD}=0$), pesos nulos y no convergencia en IRLS (especialmente $K=3$):**
   - *Mecanismo:* Con $K=3$, basta que 2 modelos coincidan en $0$ o $1$ para que $\text{MAD}=0$, sin importar cuánto difiera el tercero; además, en distribuciones bimodales o con $\hat{\sigma}$ pequeño, Tukey *biweight* puede anular todos los pesos ($\sum \pi_k w_k = 0$) o IRLS puede oscilar sin converger.
   - *Mitigación:* Reglas deterministas obligatorias especificadas en la Etapa 6.3 (piso $\sigma_{\min} > 0$, fallback a $\theta^{(0)}$ ante denominador nulo y control de objetivo/iteración ante falta de convergencia).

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
- **Tasa de desacuerdo estadístico (atenuación/descarte de minoría):** Porcentaje de bins $(t,f)$ donde al menos un modelo recibe peso reducido (Huber) o nulo (Tukey/Trimmed), desglosado por segmentos de ataque transitorio y colas de baja energía (reverb). *Nota explícita:* esta métrica cuantifica desacuerdo entre modelos, **no** tasa de error acústico; sirve para localizar los pasajes que deben auditarse en busca de pérdida de detalles legítimos.
- **Flujo espectral (*Spectral Flux*) diferencial:** Comparación del flujo espectral frente a la línea base aritmética para detectar si la conmutación no lineal de mediana/Tukey introduce rugosidad temporal o *musical noise*.
- **Estabilidad de diferencia intercanal ($\Delta \text{ILD}(t,f)$ y correlación L/R):** Verificar que la selección robusta independiente por canal no degrade la imagen estéreo frente al Mix Original ni frente al promedio aritmético.

### 5.2 Criterios de evaluación auditiva específicos

La evaluación auditiva prioriza los criterios musicales del proyecto (naturalidad vocal, espacialidad, reverberación, limpieza instrumental y preservación de detalles) por encima de cualquier propiedad estadística del agregador:
1. **Prueba de supresión de artefactos aislados:** En pasajes donde uno de los $K$ modelos introduce un error audible confirmado (artefacto digital, burbujeo severo o ráfaga de bleed), verificar si el consenso robusto lo limpia frente a la media aritmética.
2. **Prueba de preservación de detalles minoritarios (criterio eliminatorio):** Verificar que no se pierdan detalles legítimos aportados por una minoría de modelos, específicamente:
   - colas largas de reverberación vocal y aire en **SDV**,
   - respiraciones, consonantes y sibilancias suaves en **SDV** y su ausencia limpia en **SDI**,
   - ataques de caja/platillos/guitarras acústicas y detalle instrumental fino en **SDI** (*fullness* y transitorios sin achatamiento).
3. **Ausencia de textura artificial y estabilidad espacial:** Comprobar que no aparece sonido "hueco", metálico, granuloso (*musical noise*) ni desplazamiento/temblor estéreo (*stereo jitter*).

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
- `trim_params` (si trimmed/winsorized): `p_low` (entero $\ge 0$), `p_high` (entero $\ge 0$), con restricción $K - p_{\text{low}} - p_{\text{high}} \ge 2$.
- `m_estimator_params` (si Huber/Tukey):
  - `threshold`: $\delta > 0$ (Huber, valor inicial de estudio `1.345`) o $c_T > 0$ (Tukey, valor inicial de estudio `4.685`).
  - `scale_floor`: $\sigma_{\min} > 0$ obligatorio en escala de máscara (o factor relativo $\alpha_{\min} > 0$ respecto a la mediana de energía local en `complex_stft`). Prohibido $\sigma_{\min} = 0$.
  - `max_iters`: entero $\ge 1$ (p. ej. `5`–`10`), `tol`: tolerancia de parada (p. ej. `1e-5`), `den_eps`: umbral mínimo de denominador válido (p. ej. `1e-12`).
  - `prior_weights` ($\pi_k$): $\pi_k > 0$, $\sum \pi_k = 1$ (uniforme $1/K$ por defecto).
- `stereo_weight_coupling` (para IRLS): `"independent_lr"` | `"joint_lr_distance"`.
- `silent_channel_ratio` (si `"joint_lr_distance"`): umbral relativo $\tau_{\text{sil}} \in (0, 1)$ (p. ej. `1e-3` en energía respecto al canal activo) para activar $\gamma_c \in \{0,1\}$ y evitar que un canal prácticamente mudo domine o contamine el peso del canal activo.

### 6.3 Secuencia operativa por canal $c \in \{L, R\}$ y manejo determinista de casos borde

#### A. Reglas deterministas para escala, denominadores, Tukey nulo y no convergencia en IRLS
Para cualquier variante IRLS (`huber_irls`, `tukey_biweight_irls`, `huber_complex`), en cada punto $(t,f)$:
1. **Inicialización y $\text{MAD}=0$ / escala insuficiente:**
   - Calcular $\theta_c^{(0)} = M_c^{\text{med}}(t,f)$ (o mediana geométrica/componente inicial en `complex_stft`).
   - Calcular $\hat{\sigma}_{0,c} = 1.4826 \cdot \operatorname{median}_{k=1..K} \| y_{k,c} - \theta_c^{(0)} \|$ (valor absoluto en Vía B; norma euclídea compleja $\|\cdot\|_2$ en `complex_stft`).
   - Fijar $\hat{\sigma}_c = \max(\hat{\sigma}_{0,c},\ \sigma_{\min, c})$ con $\sigma_{\min, c} > 0$ estricto. Esto resuelve de forma determinista el caso $\text{MAD}=0$ (especialmente frecuente en $K=3$ cuando dos modelos coinciden) y evita división por cero en $u_{k,c} = (y_{k,c} - \theta_c^{(r)})/\hat{\sigma}_c$.
2. **Denominadores nulos y pesos de Tukey completamente nulos:**
   - En cada iteración $r$, evaluar $W_{\text{sum}, c}^{(r)} = \sum_{k=1}^K \pi_k w_{k,c}^{(r)}$.
   - Si $W_{\text{sum}, c}^{(r)} \le \text{den\_eps}$ (incluyendo el caso $w_{k,c}^{(T)} = 0 \ \forall k$ en Tukey *biweight*), **abortar IRLS de forma determinista y retornar $\theta_c^{(0)}$**, incrementando el contador diagnóstico `irls_fallback_zero_weight`.
3. **Falta de convergencia al alcanzar `max_iters`:**
   - Si después de `max_iters` iteraciones persiste $\|\theta_c^{(r_{\max})} - \theta_c^{(r_{\max}-1)}\| \ge \text{tol}$ (o el último iterado resulta numéricamente inválido), **registrar siempre `irls_non_converged`** y aplicar la protección por comparación de objetivo equivalente para Huber y Tukey:
     - **En Huber (`huber_irls`, `huber_complex`):** Si $\theta_c^{(r_{\max})}$ es numéricamente inválido (`NaN`, `Inf` o no finito), **retornar directamente $\theta_c^{(0)}$**. En caso contrario, tomar el candidato $\tilde{\theta}_c$ (acotado a $[0,1]$ en Vía B), evaluar la función objetivo de Huber $J_H(\theta) = \sum_{k=1}^K \pi_k \rho_H\big(\|y_{k,c} - \theta\|/\hat{\sigma}_c\big)$ en $\tilde{\theta}_c$ y en la mediana inicial $\theta_c^{(0)}$, y **seleccionar el candidato con menor $J_H(\theta)$** (retornando $\theta_c^{(0)}$ si no mejora). *Este fallback garantiza un resultado acotado que no empeora a $\theta_c^{(0)}$, pero **no equivale a convergencia del estimador**.*
     - **En Tukey *biweight* (`tukey_biweight_irls`):** Si $\theta_c^{(r_{\max})}$ es numéricamente inválido, **retornar directamente $\theta_c^{(0)}$**. En caso contrario, tomar $\tilde{\theta}_c$ (acotado a $[0,1]$ en Vía B), comparar $J_T(\theta) = \sum_{k=1}^K \pi_k \rho_T\big(\|y_{k,c} - \theta\|/\hat{\sigma}_c\big)$ entre $\tilde{\theta}_c$ y $\theta_c^{(0)}$, y seleccionar el de menor $J_T(\theta)$ (tampoco equivale a convergencia del estimador).
4. **Estabilización en `geometric_median` (`complex_stft`):**
   - Aplicar iteración de Weiszfeld regularizada: $d_k^{(r)} = \sqrt{\|Z_{k,c} - \theta_c^{(r)}\|_2^2 + \varepsilon_w^2}$ con $\varepsilon_w > 0$ fijo para impedir división por cero si $\theta_c^{(r)}$ coincide con alguna entrada $Z_{k,c}$. Si $\sum_k \pi_k / d_k^{(r)} \le \text{den\_eps}$, retornar $\sum_k \pi_k Z_{k,c}$.

#### B. Definición matemática completa de `joint_lr_distance` (H13)
Cuando `stereo_weight_coupling == "joint_lr_distance"`, las señales $L$ y $R$ permanecen independientes y **nunca** se mezclan ni se promedian entre sí; únicamente se acopla el factor de peso estadístico $w_k^{(r)}$ tras normalizar cada canal por separado:
1. **Normalización independiente por canal:** En cada canal $c \in \{L, R\}$ se calcula su propia escala $\hat{\sigma}_c = \max(\hat{\sigma}_{0,c},\ \sigma_{\min, c})$ (en `complex_stft`, $\sigma_{\min, c} = \alpha_{\min} \cdot \max(\operatorname{median}_k \|Z_{k,c}\|_2,\ \varepsilon_{\text{amp}})$, haciendo que diferencias globales de ganancia/nivel entre $L$ y $R$ no inflen un canal sobre el otro). El residuo adimensional por canal es:
   $$u_{k,c}^{(r)} = \frac{y_{k,c} - \theta_c^{(r)}}{\hat{\sigma}_c}$$
2. **Protección contra canal silencioso ($\gamma_c$):** Sea $E_c(t,f)$ la energía local del Mix en el canal $c$ ($|X_c(t,f)|^2$). Se define $\gamma_c \in \{0, 1\}$ tal que si $E_c < \tau_{\text{sil}} \cdot \max(E_L, E_R)$ (y el otro canal está activo), se asigna $\gamma_c = 0$ (y $\gamma_{\text{otro}} = 1$), evitando que un canal prácticamente mudo arrastre la decisión sobre el canal con señal musical real. Si ambos canales están por debajo del piso absoluto de silencio o ambos están activos, $\gamma_L = \gamma_R = 1$.
3. **Distancia conjunta RMS normalizada:**
   $$u_{k,\text{joint}}^{(r)} = \sqrt{\frac{\gamma_L \, |u_{k,L}^{(r)}|^2 + \gamma_R \, |u_{k,R}^{(r)}|^2}{\gamma_L + \gamma_R}}$$
   *(Al dividir por $\gamma_L + \gamma_R$, cuando $u_{k,L} = u_{k,R} = u$, resulta $u_{k,\text{joint}} = |u|$, conservando la misma escala de los umbrales $\delta$ y $c_T$ que en el modo independiente).*
4. **Actualización independiente de cada canal con el peso compartido $w_k^{(r)} = w(u_{k,\text{joint}}^{(r)})$:**
   $$\theta_L^{(r+1)} = \frac{\sum_{k=1}^K \pi_k w_k^{(r)} y_{k,L}}{\sum_{k=1}^K \pi_k w_k^{(r)}}, \qquad \theta_R^{(r+1)} = \frac{\sum_{k=1}^K \pi_k w_k^{(r)} y_{k,R}}{\sum_{k=1}^K \pi_k w_k^{(r)}}$$
   *(Nota: las reglas deterministas de denominador nulo y falta de convergencia del apartado A se aplican igualmente con $W_{\text{sum}}^{(r)} = \sum_k \pi_k w_k^{(r)}$, retornando $(\theta_L^{(0)}, \theta_R^{(0)})$ si algún iterado es inválido o comparando el objetivo acoplado $J(\theta_L, \theta_R) = \sum_{k=1}^K \pi_k \rho(u_{k,\text{joint}})$ entre $(\tilde{\theta}_L, \tilde{\theta}_R)$ y $(\theta_L^{(0)}, \theta_R^{(0)})$, sin equivaler a convergencia).*

#### C. Derivación final de $SDV_c$ y $SDI_c$
- **Vía B (`mask_stft`):**
  1. Calcular $X_c(t,f)$ y $\widehat{S}_{inst,k,c}(t,f)$ sobre la STFT común (COLA/NOLA).
  2. Extraer $M_{inst,k,c}(t,f) \in [0, 1]$ para $k = 1 \dots K_{inst}$.
  3. Aplicar el operador robusto configurado para obtener $M_{inst,c}(t,f) \in [0, 1]$.
  4. Derivar desde el Mix Original: $SDV_c(n) = \operatorname{iSTFT}\big((1 - M_{inst,c}(t,f)) \cdot X_c(t,f)\big)$.
- **Vía A (`waveform` / `median_wave`):**
  $$\widehat{S}_{inst,c}(n) = \operatorname{median}_{k=1..K_{inst}}\big(\hat{s}_{inst,k,c}(n)\big) \text{ (convención par/impar de Etapa 3.2)}, \qquad SDV_c(n) = x_c(n) - \widehat{S}_{inst,c}(n)$$
- **Vía A (`complex_stft`):**
  1. Calcular $\widehat{S}_{inst,k,c}(t,f) = \operatorname{STFT}\{\hat{s}_{inst,k,c}\}$ sobre la STFT común (COLA/NOLA).
  2. Aplicar `geometric_median` o `huber_complex` para obtener $\widehat{S}_{inst,c}(t,f) \in \mathbb{C}$.
  3. Derivar desde el Mix Original: $SDV_c(n) = x_c(n) - \operatorname{iSTFT}\big(\widehat{S}_{inst,c}(t,f)\big)$.

*(Procedimiento análogo e independiente para la rama vocal y la derivación de $SDI_c$).*

### 6.4 Salidas y trazabilidad adicional

Además de `SDV.wav`, `SDI.wav` y `report.json` estándar:
- Registrar en `report.json` métricas diagnósticas de **desacuerdo estadístico** y estabilidad numérica: porcentaje de bins donde al menos un modelo recibió peso reducido o nulo (desglosado por bandas y segmentos de ataque/decaimiento cuando aplique), contadores `irls_fallback_zero_weight` e `irls_non_converged`, MAD promedio y distribución del residuo $R_c = Mix_c - (SDV_c + SDI_c)$. Estos indicadores reflejan desacuerdo entre modelos, no error acústico. No se incluyen registros masivos por bin ni telemetría en interfaz.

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

- **Viabilidad:** Todas las variantes descritas (mediana, media recortada, winsorizada, Huber IRLS y Tukey *biweight* IRLS) tienen ahora reglas deterministas completas ante casos borde ($\text{MAD}=0$, denominadores nulos, pesos nulos en Tukey, falta de convergencia y $K=3$), no requieren entrenamiento supervisado ni *ground truth*, y son compatibles con la infraestructura común de entradas variables.
- **Frontera con Investigación 3 (Consensos adaptativos) e Investigación 4 (Estadísticos):**
  - Los estimadores M (IRLS) ajustan pesos por bin $(t,f)$ en función del desacuerdo estadístico entre modelos, lo cual los sitúa cerca de la frontera con las Investigaciones 3 y 4; sin embargo, en Investigación 2 operan únicamente sobre la dispersión entre estimaciones, sin criterios acústicos locales de confianza sobre la mezcla (Inv. 3) ni modelado probabilístico/covarianza (Inv. 4).

### 7.3 Robustez estadística vs. calidad perceptual (verificación documental)

La auditoría confirma explícitamente la separación entre ambos conceptos:
- Mayor punto de ruptura o función redescendente (p. ej. `median` o `tukey_biweight` frente a `huber_irls` o media aritmética) solo describe comportamiento frente a discrepancias numéricas entre modelos, **no garantiza mejor sonido ni mayor preservación musical**.
- Un modelo atenuado o descartado refleja desacuerdo estadístico, no necesariamente un defecto acústico.
- Ningún método robusto de Investigación 2 ha sido ejecutado ni evaluado auditivamente sobre música real; su utilidad real frente a la línea base aritmética de Investigación 1 queda condicionada a pruebas controladas futuras donde se verifique tanto la supresión de artefactos confirmados como la conservación íntegra de naturalidad vocal, reverberación, espacialidad y detalles instrumentales.

---

## 8. Etapa 8 — Cierre documental (Pendiente de aprobación tras correcciones H9–H14)

### 8.1 Posición exacta en la secuencia del Plan Maestro (Opción C)

- **Investigación 1:** Conserva su aprobación documental (`aprobado documentalmente`; ejecución y pruebas **`no ejecutado`** / **`no evaluado`**). Sus precisiones operativas sobre STFT y exportación PCM quedan registradas como cuestiones para la futura especificación de implementación sin reabrir su aprobación.
- **Investigación 2 (este documento):** **`en investigación`** — correcciones H9–H14 aplicadas; **pendiente de aprobación explícita del usuario/auditoría antes de iniciar formalmente la Investigación 3**.
- **Investigación 3:** **`pendiente`** (no iniciada; bloqueada hasta cierre formal de Investigación 2).
- **Evaluación objetiva y prueba auditiva real de Investigación 2:** **`no ejecutado` / `no evaluado`** (bloqueado por Sección 10).
- **Implementación de motor:** **`no implementado`**.

### 8.2 Decisiones propuestas para registro

1. **Inviabilidad de consensos robustos con $K = 2$ y cautela explícita en $K = 3, 4$:** Todo consenso robusto requiere $K \ge 3$ (con $\sigma_{\min}>0$ obligatorio en IRLS ante $\text{MAD}=0$ en $K=3$), y $K \ge 4$ para medias recortadas/winsorizadas no degeneradas (recordando que en $K=4$ la mediana y el recorte $p=1$ solo toleran 1 entrada atípica $=25\%$).
2. **Homogeneidad de definición acústica y protección de detalles minoritarios:** No mezclar en una misma votación robusta stems de definición incompatible (p. ej. Karaoke *Lead-only* o *De-Reverb* junto a stems de voz completa), ni usar consenso robusto duro cuando un único modelo bueno aporta detalles legítimos (consonantes, respiraciones, transitorios, reverberación) frente a modelos inferiores.
3. **Evaluación paralela de variantes suaves y estrictas sin declarar ganador:** Contrastar experimentalmente variantes suaves (`huber_irls`, `trimmed_mean`, `winsorized_mean`) frente a variantes estrictas (`median`, `tukey_biweight_irls`) y frente a las líneas base aritméticas de Investigación 1 bajo los criterios auditivos de SDV-SDI.
4. **Comparabilidad entre Vía A y Vía B:** Mantener `median_wave`, `complex_stft` robusto y consenso robusto sobre máscaras proyectadas/magnitud como alternativas comparables, sin declarar ganador previo a las pruebas.

### 8.3 Cuestiones abiertas y limitaciones heredadas

- **Imposibilidad intrínseca de distinguir "detalle minoritario legítimo" de "artefacto aislado":** Un estimador robusto basado exclusivamente en dispersión inter-modelo no puede distinguir por sí mismo si una minoría aporta un detalle musical valioso o un error. Resolver ese caso específico exige criterios acústicos o de confianza dependientes de la mezcla, lo cual motiva la futura **Investigación 3 — Consensos adaptativos y selección**.
- **Calibración empírica pendiente:** Los umbrales $\delta$ (Huber), $c_T$ (Tukey), los pisos $\sigma_{\min}$ / $\alpha_{\min}$, el umbral $\tau_{\text{sil}}$ de `joint_lr_distance` y la asimetría $(p_{\text{low}}, p_{\text{high}})$ en media recortada requieren experimentos controlados cuando se autorice la fase experimental.
- **Impacto real en imagen estéreo L/R:** Falta verificar auditivamente si la selección marginal independiente L/R produce *stereo jitter* y si `joint_lr_distance` lo reduce sin introducir efectos colaterales entre canales.

---
*Documento actualizado tras auditoría técnica H9–H14. Pendiente de revisión y aprobación formal de cierre de la Investigación 2 antes de iniciar la Investigación 3.*

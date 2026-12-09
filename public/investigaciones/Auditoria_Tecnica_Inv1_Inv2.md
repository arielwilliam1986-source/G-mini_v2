# Informe de auditoría técnica — Investigaciones 1 y 2

**Proyecto:** SDV-SDI_SGM  
**Documentos auditados:**  
- `Investigacion_1_Promedios_y_Ponderaciones.md`  
- `Investigacion_2_Consensos_Robustos.md`  
- `README.md` (índice maestro)  
**Restricciones respetadas:** Sin implementación de motores, sin ejecución de audio y sin modificación de motores archivados (Sección 10).  
**Fecha:** 9 de diciembre de 2026  

---

## 1. Hallazgos y correcciones aplicadas

### 1.1 Investigación 1 — Promedios y ponderaciones

1. **Limitaciones de $M^{(proj)}$ y $M^{(mag)}$ (Sección 2.2):**
   - *Hallazgo:* La versión inicial destacaba que $M^{(proj)}$ atenúa contrafase frente a $M^{(mag)}$, pero omitía las pérdidas inherentes a ambas máscaras.
   - *Corrección:* Se precisó que $M^{(mag)}$ ignora por completo la fase relativa respecto al Mix Original y que $M^{(proj)}$ descarta la componente en cuadratura ($\operatorname{Im}(\widehat{S}_k X_c^*)$), trunca valores fuera de $[0,1]$ (contrafase o fuentes que localmente superan la magnitud de la mezcla por cancelación previa), es sensible a baja energía ($|X_c| \to 0$) y depende de la rejilla STFT elegida.

2. **Afirmaciones excesivas sobre inmunidad de fase (Sección 3.2, Variante 6):**
   - *Hallazgo:* La tabla comparativa afirmaba que Vía B era *"Inmune a cancelación de fase entre modelos"*.
   - *Corrección:* Se eliminó la idea de inmunidad general. Se aclaró que promediar máscaras reales evita interferencia destructiva directa al sumar espectros complejos, pero **no elimina los problemas de fase**: reutiliza la fase del Mix Original (contaminada en bins donde voz e instrumento se solapan), pierde información en cuadratura y puede generar inconsistencia STFT al variar la máscara en $(t,f)$.

3. **Correlación entre estimaciones vs. correlación entre errores reales (Secciones 1.1, 5.1 y 7.1):**
   - *Hallazgo:* Se mezclaba la similitud entre salidas $(\widehat{S}_i, \widehat{S}_j)$ con la redundancia/correlación de errores.
   - *Corrección:* Se diferenció explícitamente $\operatorname{Corr}(\widehat{S}_i, \widehat{S}_j)$ (acuerdo global observable sin referencia, que es alto incluso entre modelos complementarios porque ambos aproximan la señal real $s$) de $\operatorname{Corr}(e_i, e_j)$ con $e_k = \widehat{S}_k - s$ (correlación de errores reales, medible únicamente en diagnósticos con referencia conocida). Asimismo, se aclaró que $(\widehat{S}_i - \widehat{S}_j)$ detecta desacuerdos, pero no errores compartidos idénticos.

4. **Condiciones STFT/iSTFT y eliminación de garantías numéricas no verificadas (Sección 6.3):**
   - *Hallazgo:* Se afirmaba reconstrucción de identidad de $\approx -140\text{ dB}$ en `float64/float32` sin haber ejecutado código, y se simplificaba la condición de reconstrucción a "ventana Hann con COLA".
   - *Corrección:* Se eliminó la cifra numérica no verificada (`-140 dB`), se especificaron las condiciones conjuntas de reconstrucción exacta (**COLA/NOLA** del par análisis/síntesis, divisor `hop_length` de `n_fft`, manejo simétrico de bordes/padding a longitud exacta $N$) y se exigió verificación numérica explícita cuando se autorice implementar pruebas, señalando además la pérdida de consistencia STFT cuando $M(t,f)$ varía.

5. **Especificación operativa incompleta de `complex_stft` y `time_frequency` (Secciones 3.2, 6.2 y 6.3):**
   - *Hallazgo:* `complex_stft` figuraba en `fusion_domain` sin secuencia operativa en 6.3, y `"time_frequency"` faltaba en `weighting_scheme` de 6.2.
   - *Corrección:* Se añadió `"time_frequency"` en 6.2 (junto con su validación de tensor normalizado y simetría L/R) y se completó en 6.3 la secuencia operativa de `"complex_stft"` (promedio complejo con pesos reales, iSTFT COLA/NOLA y resta al Mix Original, advirtiendo su sensibilidad al desfase entre entradas).

6. **Neutralidad entre waveform y máscaras (Secciones 3.2, 7.1 y 8.2):**
   - *Hallazgo:* Se sugería implícitamente que proyectar a máscaras era la estrategia más consistente antes de probarla.
   - *Corrección:* Se reescribió de forma neutral: Vía A (`waveform` / `complex_stft`) y Vía B (`mask_stft`) quedan como **alternativas comparables**, sin declarar ganador previo a los experimentos controlados.

---

### 1.2 Investigación 2 — Consensos robustos (Ronda inicial)

1. **Protección de detalles musicales legítimos (Secciones 2.3, 4.1, 6.4 y 8.2):**
   - *Hallazgo:* Aunque el riesgo estaba mencionado, faltaban condiciones explícitas de no-aplicabilidad y salvaguardas operativas.
   - *Corrección:* Se incorporó como regla de no-aplicación que un consenso robusto no debe usarse si solo 1 modelo de $K$ conserva detalles legítimos frente a varios modelos inferiores; se añadió diagnóstico de tasa de atenuación/descarte de minoría en ataques y decaimientos (`report.json`) y criterio auditivo eliminatorio sobre colas de reverberación, sibilancias y transitorios.

2. **Limitaciones, condiciones de aplicación y especificación de `complex_stft` (Secciones 2.2, 2.3 y 6.3):**
   - *Hallazgo:* Faltaba explicitar la secuencia operativa de `geometric_median` / `huber_complex` en `complex_stft`, así como neutralidad entre variantes suaves/estrictas y entre Vía A/Vía B.
   - *Corrección:* Se añadió la secuencia de `complex_stft` en 6.3, se detallaron las condiciones de cardinalidad ($K \ge 3$ o $K \ge 4$), homogeneidad de objetivo acústico (*Karaoke/De-Reverb*) y alineamiento en `median_wave`, y se retiró cualquier sesgo que priorizara prematuramente a Huber sobre otras variantes antes de pruebas auditivas.

3. **Diferenciación entre robustez estadística y calidad perceptual (Secciones 1.1, 5.1 y 7.3):**
   - *Corrección:* Se separó formalmente la robustez matemática frente a *outliers* en la distribución de los $K$ modelos (punto de ruptura $\varepsilon^*$, función de influencia) de la calidad perceptual auditiva en SDV-SDI.

---

### 1.3 Investigación 2 — Segunda ronda de auditoría técnica (Hallazgos H9–H14)

Todos los puntos siguientes fueron auditados, corregidos y revisados en `Investigacion_2_Consensos_Robustos.md`, quedando resueltos a nivel documental para el cierre administrativo de la Investigación 2 (sin representar validación experimental ni autorización de implementación):

1. **H9 — Punto de ruptura de la mediana para $K$ par y convención explícita (Etapas 1.1, 1.3, 2.1, 3.2 y 8.2):**
   - *Hallazgo:* Se indicaba de forma imprecisa un punto de ruptura de `≈ 50%` para la mediana sin distinguir $K$ par e impar ni fijar la convención en $K$ par.
   - *Justificación matemática y corrección:* Se explicitó la convención estándar: $y_{((K+1)/2)}$ para $K$ impar y $\frac{y_{(K/2)} + y_{(K/2+1)}}{2}$ para $K$ par. Bajo el punto de ruptura en muestras finitas (Donoho & Huber, 1983), contaminar $K/2$ entradas hacia un extremo invade uno de los dos estadísticos centrales en $K$ par, por lo que el máximo de contaminaciones toleradas sin ruptura es $m_{\max} = \lfloor (K-1)/2 \rfloor$ y el umbral de ruptura es $\varepsilon^*_{\text{break}} = \frac{\lfloor (K+1)/2 \rfloor}{K}$. En particular, para $K=4$ solo se tolera $1/4 = 25\%$ y se rompe con $2/4 = 50\%$ (y con $K=2$, $m_{\max}=0$). Se corrigió la misma fórmula para la mediana geométrica en $\mathbb{C}$.

2. **H10 — Puntos de ruptura de medias recortadas y winsorizadas simétricas y asimétricas (Etapas 1.3, 3.2, 6.1 y 6.2):**
   - *Hallazgo:* Las fórmulas y descripciones de tolerancia en recortes asimétricos y en la media winsorizada carecían de justificación formal y omitían el colapso de la cota global cuando una cola tiene recorte nulo.
   - *Justificación matemática y corrección:* Con $p_{\text{low}}$ y $p_{\text{high}}$ extremos descartados (o sustituidos al valor frontera en winsorizada) y condición $K - p_{\text{low}} - p_{\text{high}} \ge 2$, las entradas frontera $M_{(p_{\text{low}}+1)}$ y $M_{(K-p_{\text{high}})}$ permanecen libres de contaminación mientras existan $\le p_{\text{low}}$ contaminaciones inferiores o $\le p_{\text{high}}$ superiores. Por tanto, los umbrales exactos son $\varepsilon^*_{\text{break, low}} = \frac{p_{\text{low}}+1}{K}$, $\varepsilon^*_{\text{break, high}} = \frac{p_{\text{high}}+1}{K}$ y $\varepsilon^*_{\text{break, global}} = \frac{\min(p_{\text{low}}, p_{\text{high}})+1}{K}$ ($m_{\max,\text{global}} = \min(p_{\text{low}}, p_{\text{high}})$), iguales tanto para media recortada como winsorizada. Se documentó explícitamente que si en recorte asimétrico se fija $p=0$ en una cola, la protección global cae a $1/K$ ($m_{\max,\text{global}}=0$).

3. **H11 — Distinción entre punto de ruptura, función de influencia acotada y función redescendente (Etapas 1.1 y 1.3):**
   - *Hallazgo:* Se mezclaban propiedades de $\operatorname{IF}$ acotada, redescenso y punto de ruptura, con afirmaciones excesivas sobre la robustez y convergencia de Huber y Tukey *biweight*.
   - *Justificación matemática y corrección:* Se separaron formalmente los tres conceptos: $\varepsilon^*$ (tolerancia en muestras finitas), $\operatorname{IF}$ acotada ($\sup_r |\psi(r)| < \infty$) y función redescendente ($\psi(r) \to 0$, que vuelve no convexo el objetivo). Asimismo, para Huber se distinguió explícitamente entre (a) **convexidad** del objetivo $J_H(\theta)$ con $\hat{\sigma}>0$ fijo, (b) **unicidad del minimizador** (solo garantizada bajo condiciones adicionales porque $\rho_H$ es lineal en $|u|>\delta$) y (c) **convergencia efectiva de IRLS** en un número finito `max_iters` (no asumida automáticamente sin verificación ni fallback). En $K$ pequeño ($K=3$), su resistencia sigue dependiendo de $\delta \hat{\sigma}$ y Tukey *biweight* ($\rho_T$ no convexa) tampoco garantiza un punto de ruptura superior al de Huber o la mediana.

4. **H12 — Comportamiento determinista ante casos borde en IRLS y Weiszfeld, especialmente $K=3$ (Etapas 2.1, 4.2, 6.2 y 6.3):**
   - *Hallazgo:* Faltaba especificar qué ocurre cuando $\text{MAD}=0$ (muy frecuente en $K=3$ si dos máscaras coinciden en $0$ o $1$), si $\hat{\sigma}$ resulta insuficiente, si todos los pesos de Tukey se anulan, si un denominador es nulo o si IRLS no converge en `max_iters` (incluyendo la necesidad de proteger también a Huber mediante evaluación de objetivo y retorno seguro a $\theta_c^{(0)}$).
   - *Corrección:* Se añadieron reglas deterministas obligatorias en la Etapa 6.3:
     - Piso estricto $\sigma_{\min} > 0$ (prohibido $\sigma_{\min}=0$; en `complex_stft`, piso relativo $\sigma_{\min,c} = \alpha_{\min}\cdot\max(\operatorname{median}_k \|Z_{k,c}\|_2, \varepsilon_{\text{amp}})$).
     - Si $W_{\text{sum},c}^{(r)} \le \text{den\_eps}$ (incluyendo el caso $w_k^{(T)}=0\ \forall k$ en Tukey), abortar IRLS y retornar $\theta_c^{(0)}$ incrementando `irls_fallback_zero_weight`.
     - Si al alcanzar `max_iters` persiste $\|\theta_c^{(r_{\max})} - \theta_c^{(r_{\max}-1)}\| \ge \text{tol}$ (o el iterado es inválido), tanto en **Huber** ($J_H$) como en **Tukey *biweight*** ($J_T$): si $\theta_c^{(r_{\max})}$ es numéricamente inválido retornar $\theta_c^{(0)}$; en caso contrario evaluar la función objetivo correspondiente en $\tilde{\theta}_c$ (acotado a $[0,1]$ en Vía B) y en $\theta_c^{(0)}$, seleccionar el de menor objetivo, registrar siempre `irls_non_converged` y dejar explícito que el fallback **no equivale a convergencia del estimador**.
     - Regularización de Weiszfeld ($\varepsilon_w > 0$) y fallback lineal para `geometric_median`.

5. **H13 — Definición matemática completa de `joint_lr_distance` (Etapas 4.2, 6.2 y 6.3):**
   - *Hallazgo:* `joint_lr_distance` aparecía solo como nombre de modo sin formulación de normalización independiente L/R ni protección frente a asimetrías de energía estéreo.
   - *Justificación matemática y corrección:* Se especificó el cálculo de escala independiente $\hat{\sigma}_c$ y residuo adimensional $u_{k,c}^{(r)} = (y_{k,c} - \theta_c^{(r)})/\hat{\sigma}_c$ para $c \in \{L, R\}$ (con piso proporcional a energía local en `complex_stft`), compuerta de canal silencioso $\gamma_c \in \{0,1\}$ controlada por `silent_channel_ratio` ($\tau_{\text{sil}}$) para impedir que un canal mudo contamine al canal activo, distancia RMS normalizada $u_{k,\text{joint}}^{(r)} = \sqrt{(\gamma_L |u_{k,L}^{(r)}|^2 + \gamma_R |u_{k,R}^{(r)}|^2)/(\gamma_L + \gamma_R)}$ que conserva invariantes los umbrales $\delta$ y $c_T$, y actualización separada de $\theta_L$ y $\theta_R$ sin mezclar ni promediar jamás las señales L y R.

6. **H14 — Desacuerdo estadístico vs. error acústico y criterio acústico obligatorio (Etapas 1.1, 3.2, 4.1, 5.1, 5.2, 6.4, 7.3 y 8.2):**
   - *Hallazgo:* Se requería reforzar que atenuar o descartar un modelo minoritario no equivale a detectar un defecto musical.
   - *Corrección:* Se dejó explícito en toda la investigación que un modelo atenuado o descartado refleja únicamente desacuerdo estadístico respecto a la tendencia central del conjunto, no un error acústico comprobado; un modelo minoritario puede preservar consonantes, respiraciones, transitorios, reverberación vocal o detalles instrumentales legítimos ausentes en los demás. Se alinearon las métricas de `report.json` y los criterios auditivos (naturalidad vocal, espacialidad, reverberación y limpieza instrumental) sobre las propiedades estadísticas.

---

### 1.4 Coherencia documental y estado de Investigación 1

- **Investigación 1 (aprobación conservada):** Mantiene su estado **`aprobado documentalmente`** sin reabrir su documento (`Investigacion_1_Promedios_y_Ponderaciones.md` no fue modificado).
- **Precisiones de Investigación 1 registradas para la futura especificación de implementación:**
  1. **STFT/iSTFT:** Verificación numérica explícita del error de reconstrucción de identidad ($\operatorname{iSTFT}(\operatorname{STFT}(x)) \approx x$, equivalente a $M \equiv 0$ en $SDV = \operatorname{iSTFT}((1-M)X)$) bajo las condiciones COLA/NOLA del par análisis/síntesis, `hop_length` divisor de `n_fft` y manejo simétrico de bordes/padding a longitud exacta $N$ cuando se autorice código de prueba.
  2. **Exportación PCM:** Especificación exacta de profundidad de bits, formato de muestra y regla de cuantización/recorte determinista al escribir WAV sin aplicar dither, normalización, limitación ni postprocesado prohibido.
- **Secuencia Opción C y `README.md`:** Tras la revisión de H9–H14, `Investigacion_2_Consensos_Robustos.md` recibe cierre administrativo **`aprobado documentalmente`** (manteniéndose **`no ejecutado`**, **`no evaluado`** auditivamente y **`no implementado`**), y la **Investigación 3 (Consensos adaptativos y selección)** queda **`autorizada para iniciar investigación documental`** conforme a la Opción C (sin iniciar aún su redacción). `public/investigaciones/README.md` fue actualizado para reflejar este cambio de estado administrativo.

---

## 2. Lista de cuestiones todavía abiertas

1. **Validación auditiva y cuantitativa en audio real (Inv. 1 y Inv. 2):** Ninguna variante de Investigación 1 ni de Investigación 2 ha sido implementada ni ejecutada sobre audio real; todas las conclusiones siguen siendo estrictamente documentales.
2. **Comparación controlada Vía A vs. Vía B:** Falta comprobar experimentalmente si `avg_wave` / `median_wave` / `complex_stft` o `mask_stft` ($M^{(proj)}$ / $M^{(mag)}$) preserva mejor naturalidad vocal, aire, reverberación y transitorios al derivar SDV y SDI del Mix Original.
3. **Calibración empírica de parámetros en Investigación 2:** Quedan pendientes de determinación experimental los valores óptimos de $\delta$ (Huber), $c_T$ (Tukey), pisos de escala ($\sigma_{\min}$, $\alpha_{\min}$), umbral de canal silencioso $\tau_{\text{sil}}$, `max_iters`/`tol` y asimetría de recorte $(p_{\text{low}}, p_{\text{high}})$.
4. **Impacto estéreo real de `independent_lr` vs. `joint_lr_distance`:** Falta verificar auditivamente si la selección robusta independiente por canal genera *stereo jitter* en pasajes musicales reales y si `joint_lr_distance` lo mitiga sin degradar la espacialidad ni el panorama L/R.
5. **Precisiones de implementación heredadas de Investigación 1:** Permanecen abiertas para la futura fase de implementación (sin reabrir la aprobación documental de Inv. 1) la verificación numérica de reconstrucción STFT/iSTFT (COLA/NOLA y bordes a longitud $N$) y la especificación operativa de exportación PCM (profundidad de bits y redondeo/clipping sin postprocesado).
6. **Imposibilidad intrínseca de resolver detalles legítimos minoritarios mediante dispersión pura:** Cuando solo un modelo minoritario conserva información musical legítima, ningún agregador robusto basado únicamente en desacuerdo inter-modelo puede distinguirla de un artefacto aislado; esta limitación queda documentada como frontera y punto de partida para la futura **Investigación 3 (Consensos adaptativos y selección)** una vez aprobado el cierre de Investigación 2.

---

## 3. Estado documental y dictamen técnico

- **Investigación 1 — Promedios y ponderaciones:** Conserva su estado **`aprobado documentalmente`** *(sin reapertura; pendientes únicamente sus dos precisiones de implementación STFT/PCM para una futura fase de código; **`no ejecutado`** / **`no evaluado`** / **`no implementado`**)*.
- **Investigación 2 — Consensos robustos:** **`aprobado documentalmente`** *(hallazgos H9–H14 corregidos y revisados; cierre documental aprobado conforme a Opción C)*. **Se registra expresamente que esta aprobación documental no representa validación experimental en audio real, ni evaluación auditiva, ni autorización de implementación de motores (`no ejecutado` / `no evaluado` / `no implementado`).**
- **Investigación 3 — Consensos adaptativos y selección:** **`autorizada para iniciar investigación documental`** conforme a la secuencia **Opción C** tras el cierre documental de Investigación 2 *(redacción aún no iniciada; **`no ejecutado`** / **`no evaluado`** / **`no implementado`**)*.
- **Dictamen técnico:** **INVESTIGACIÓN 2 APROBADA DOCUMENTALMENTE TRAS CORRECCIÓN Y REVISIÓN DE HALLAZGOS H9–H14 — HABILITADA LA INVESTIGACIÓN 3 (SOLO INVESTIGACIÓN DOCUMENTAL, OPCIÓN C).** La validez auditiva real, la calibración empírica de hiperparámetros y cualquier implementación o ejecución sobre audio permanecen expresamente pendientes y bloqueadas hasta nueva autorización.


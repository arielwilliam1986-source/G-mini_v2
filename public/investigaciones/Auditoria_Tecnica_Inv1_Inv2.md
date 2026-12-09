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

### 1.2 Investigación 2 — Consensos robustos

1. **Protección de detalles musicales legítimos (Secciones 2.3, 4.1, 6.4 y 8.2):**
   - *Hallazgo:* Aunque el riesgo estaba mencionado, faltaban condiciones explícitas de no-aplicabilidad y salvaguardas operativas.
   - *Corrección:* Se incorporó como regla de no-aplicación que un consenso robusto no debe usarse si solo 1 modelo de $K$ conserva detalles legítimos frente a varios modelos inferiores; se añadió diagnóstico de tasa de atenuación/descarte de minoría en ataques y decaimientos (`report.json`) y criterio auditivo eliminatorio sobre colas de reverberación, sibilancias y transitorios.

2. **Limitaciones, condiciones de aplicación y especificación de `complex_stft` (Secciones 2.2, 2.3 y 6.3):**
   - *Hallazgo:* Faltaba explicitar la secuencia operativa de `geometric_median` / `huber_complex` en `complex_stft`, así como neutralidad entre variantes suaves/estrictas y entre Vía A/Vía B.
   - *Corrección:* Se añadió la secuencia de `complex_stft` en 6.3, se detallaron las condiciones de cardinalidad ($K \ge 3$ o $K \ge 4$), homogeneidad de objetivo acústico (*Karaoke/De-Reverb*) y alineamiento en `median_wave`, y se retiró cualquier sesgo que priorizara prematuramente a Huber sobre otras variantes antes de pruebas auditivas.

3. **Diferenciación entre robustez estadística y calidad perceptual (Secciones 1.1, 5.1 y 7.3):**
   - *Corrección:* Se separó formalmente la robustez matemática frente a *outliers* en la distribución de los $K$ modelos (punto de ruptura $\varepsilon^*$, función de influencia) de la calidad perceptual auditiva en SDV-SDI.

---

### 1.3 Coherencia documental

- **Secuencia Opción C:** Se dejó explícito en `Investigacion_2_Consensos_Robustos.md` y en `README.md` que Investigación 1 está **`aprobado documentalmente`**, Investigación 2 permanece **`en investigación`** (revisada tras auditoría, **pendiente de aprobación de cierre**) e Investigación 3 queda **`pendiente`** y bloqueada hasta cerrar Investigación 2.
- **Estado de ejecución:** Ninguna investigación se presenta como probada auditivamente ni ejecutada (`no ejecutado` / `no evaluado` / `no implementado`).

---

## 2. Lista de cuestiones todavía abiertas

1. **Validación auditiva y cuantitativa sin referencia propia:** Ninguna variante de Investigación 1 ni de Investigación 2 ha sido ejecutada sobre audio real; todas las conclusiones siguen siendo estrictamente documentales.
2. **Comparación controlada Vía A vs. Vía B:** Falta comprobar en escucha real y diagnósticos sintéticos si `avg_wave` / `complex_stft` o `mask_stft` ($M^{(proj)}$ / $M^{(mag)}$) preserva mejor aire vocal, transitorios y reverberación al derivar SDV/SDI del Mix Original.
3. **Calibración de parámetros en Investigación 2:** Quedan abiertos los valores efectivos de umbral $\delta$ (Huber), $c_T$ (Tukey), piso de escala $\sigma_{\min}$ cuando $\text{MAD} \to 0$ y recorte $(p_{\text{low}}, p_{\text{high}})$.
4. **Impacto estéreo de la selección marginal L/R:** Falta verificar experimentalmente si seleccionar modelos independientemente por canal en `median` / `tukey` genera *stereo jitter* y si `joint_lr_distance` lo corrige sin alterar el panorama natural.
5. **Medición de error de reconstrucción STFT/iSTFT ($M \equiv 0$):** Debe verificarse numéricamente sobre la implementación futura antes de evaluar máscaras.
6. **Manejo de modelos que preservan detalles en minoría:** Queda abierto cómo combinar o seleccionar cuando solo 1 modelo aporta un rasgo legítimo, cuestión que heredará la **Investigación 3 (Consensos adaptativos y selección)** una vez cerrada la Investigación 2.

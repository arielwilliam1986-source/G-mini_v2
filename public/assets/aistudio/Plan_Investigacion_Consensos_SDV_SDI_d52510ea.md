# Plan maestro de investigación --- Nuevas arquitecturas de consenso para SDV-SDI

**Proyecto:** SDV-SDI_SGM\
**Documento:** Plan de investigación y desarrollo por consensos\
**Versión:** 1.0\
**Fecha:** 9 de diciembre de 2026\
**Estado:** Plan aprobado como hoja de ruta; investigaciones técnicas
pendientes de cierre.

------------------------------------------------------------------------

## 1. Propósito

Iniciar una nueva etapa de investigación para explorar arquitecturas
alternativas de consenso que permitan obtener dos señales:

-   **SDV:** componente vocal derivado del Mix Original, conservando
    naturalidad, timbre, emoción, reverberación y espacialidad, con el
    mínimo posible de bleed instrumental.
-   **SDI:** componente instrumental derivado del Mix Original,
    reduciendo al mínimo posible la presencia vocal y los residuos
    vocales, sin destruir detalles ni alterar innecesariamente el
    contenido musical.

La nueva etapa no estará limitada por la arquitectura, los modelos ni la
cantidad de stems utilizados en motores anteriores. Cada consenso podrá
requerir modelos, servicios, tipos y cantidades de stems diferentes.

El objetivo no es aumentar la complejidad por sí misma, sino encontrar
combinaciones de estimaciones y métodos de consenso que aporten mejoras
audibles y técnicamente justificables.

## 2. Principio arquitectónico invariable

Los consensos producirán las estimaciones o máscaras que se aplicarán al
**Mix Original**. SDV y SDI siempre se derivarán directamente de ese Mix
Original.

En términos conceptuales:

\[ SDV = Mix Original - Instrumental estimado \]

\[ SDI = Mix Original - Vocal estimada \]

Cuando el consenso trabaje con máscaras en el dominio STFT, la secuencia
conceptual será:

\[ `\widehat{S}`{=tex}*{inst}=M*{inst}`\cdot `{=tex}X \]

\[ `\widehat{S}`{=tex}*{voc}=M*{voc}`\cdot `{=tex}X \]

\[ SDV=Mix-`\widehat{S}`{=tex}\_{inst} \]

\[ SDI=Mix-`\widehat{S}`{=tex}\_{voc} \]

Donde:

-   \(X\) es la representación STFT del Mix Original.
-   (M\_{inst}) es la máscara instrumental consensuada.
-   (M\_{voc}) es la máscara vocal consensuada.
-   (`\widehat{S}`{=tex}\_{inst}) es la estimación instrumental.
-   (`\widehat{S}`{=tex}\_{voc}) es la estimación vocal.

La representación concreta dependerá de cada investigación. No se
impondrá de antemano que todos los consensos trabajen con el mismo tipo
de máscara o representación.

### Reglas invariables

1.  SDV y SDI se calculan directamente desde el Mix Original; nunca se
    obtiene uno restando o modificando el otro.
2.  El consenso vocal y el instrumental pueden ser diferentes.
3.  Cada consenso puede utilizar modelos, servicios, tipos y cantidades
    de stems diferentes.
4.  No se exige que las máscaras vocal e instrumental sean
    complementarias perfectas.
5.  No se fuerza que SDV + SDI reconstruya exactamente el Mix Original.
    Se documentarán los residuos y solapamientos que correspondan.
6.  Se conserva el procesamiento estéreo independiente L/R. No se admite
    downmix mono como sustituto de la evaluación estéreo.

## 3. Estrategia de desarrollo elegida: opción C

Se investigará, diseñará y documentará cada consenso de forma
individual. Una investigación deberá alcanzar un cierre documental antes
de comenzar formalmente la siguiente.

Una vez investigadas las alternativas, se evaluará qué consensos pueden
integrarse de manera coherente:

-   en un único motor configurable;
-   en dos o tres motores especializados;
-   o en otra organización que la evidencia técnica justifique.

**La decisión sobre uno, dos o tres motores queda aplazada** hasta
conocer las arquitecturas, dependencias y compatibilidades reales.

No se implementará un mega motor por anticipado ni se fragmentará el
sistema sin una razón técnica.

## 4. Líneas de investigación

Se estudiarán cinco familias principales y una sexta línea exploratoria.

### Investigación 1 --- Promedios y ponderaciones

Estudiará cómo combinar estimaciones de varios modelos mediante:

-   media aritmética;
-   media ponderada estática;
-   ponderación por frecuencia;
-   ponderación por tiempo;
-   ponderación tiempo-frecuencia;
-   otras medias que tengan justificación para el dominio elegido;
-   fusión directa de señales como alternativa que se analizará por
    separado.

Preguntas centrales:

-   ¿Cómo establecer pesos sin disponer necesariamente de stems
    originales de referencia?
-   ¿Cómo medir la complementariedad entre modelos y la similitud de sus
    errores?
-   ¿Qué ocurre al combinar modelos que utilizan dominios o
    representaciones diferentes?
-   ¿Deben los pesos vocales e instrumentales aprenderse o determinarse
    de manera independiente?
-   ¿Qué riesgos aparecen al variar los pesos entre frecuencias o
    regiones temporales?

### Investigación 2 --- Consensos robustos

Estudiará métodos que reduzcan la influencia de estimaciones atípicas o
poco fiables:

-   mediana;
-   media recortada;
-   estimadores M;
-   Huber;
-   otras variantes robustas pertinentes.

Se analizará especialmente el riesgo de eliminar detalles musicales
legítimos cuando un modelo aporta una característica poco común que,
estadísticamente, parece atípica.

### Investigación 3 --- Consensos adaptativos y selección

Estudiará métodos que eligen o ponderan estimaciones de forma variable:

-   selección por frecuencia;
-   selección por región temporal;
-   ponderación adaptativa;
-   criterios de confianza;
-   cambios de modelo según las características locales de la mezcla.

Se evaluarán riesgos de cambios abruptos, inestabilidad, artefactos y
discontinuidades.

### Investigación 4 --- Consensos estadísticos y probabilísticos

Estudiará métodos basados en incertidumbre, dependencia y estimación
estadística:

-   inferencia bayesiana;
-   máxima verosimilitud;
-   mínimos cuadrados;
-   covarianza entre estimadores;
-   estimación de incertidumbre;
-   combinaciones lineales óptimas cuando sus supuestos sean aplicables.

Se investigará cómo estimar fiabilidad sin confundir una métrica de
reconstrucción con calidad perceptual.

### Investigación 5 --- Fusiones específicas para audio

Estudiará las diferencias entre combinar:

-   señales en el dominio temporal;
-   espectros complejos;
-   magnitudes espectrales;
-   máscaras binarias;
-   máscaras suaves;
-   razones o ratios;
-   log-ratios;
-   estimaciones de diferentes dominios o arquitecturas.

Se prestará atención a la fase, la cancelación, la consistencia entre
representaciones y la posibilidad de que dos operaciones aparentemente
similares produzcan resultados distintos.

### Investigación 6 --- Consensos híbridos (exploratoria)

Se estudiará únicamente si las investigaciones anteriores justifican
combinar dos o más familias. No se considera una obligación ni una
familia ya definida.

Un método híbrido deberá explicar qué aporta cada etapa y por qué la
combinación es preferible a una alternativa más sencilla.

## 5. Selección de modelos y stems

Los modelos y stems de MVSEP no serán fijos. Tampoco lo será su
cantidad.

Cada investigación deberá determinar qué entradas necesita para su
objetivo. Se podrán estudiar, cuando exista justificación:

-   distintos modelos de separación vocal/instrumental;
-   modelos especializados en voces principales o acompañamientos;
-   modelos o servicios de eliminación de reverberación;
-   modelos de Karaoke;
-   modelos basados en waveform;
-   modelos basados en espectrogramas;
-   otros modelos o servicios técnicamente pertinentes.

No se asumirá que Reverb Removal debe participar en todos los consensos
ni que Karaoke debe utilizarse siempre. Son posibles fuentes de
estimaciones, no requisitos universales.

El consenso SDV podrá emplear un conjunto de modelos distinto del
consenso SDI. La cantidad de stems también podrá variar entre ambos.

### Comparaciones controladas

Para estudiar el efecto del algoritmo de consenso, se mantendrá
inicialmente el mismo conjunto de entradas y se cambiará el método de
combinación.

Para estudiar el efecto del conjunto de modelos, se mantendrá
inicialmente el mismo método de consenso y se cambiarán las entradas.

Después podrán estudiarse las interacciones entre ambos factores. Esta
separación permite distinguir si una mejora procede del algoritmo, del
conjunto de modelos o de su combinación.

La cantidad de modelos no será considerada una medida de calidad. Se
estudiará su diversidad y complementariedad, no solamente su número.

## 6. Infraestructura común reutilizable

La documentación y experiencia del último motor servirán como punto de
partida para la infraestructura común. No será necesario volver a
investigar desde cero todos los aspectos de gestión de archivos, pero sí
revisar su aplicabilidad a las nuevas arquitecturas.

Los componentes candidatos a reutilización son:

-   carga y lectura de archivos;
-   identificación de roles;
-   lectura de metadatos;
-   validación de frecuencia de muestreo, canales y longitud;
-   comprobaciones de finitud e integridad;
-   hashes y trazabilidad;
-   gestión de entradas variables;
-   almacenamiento de resultados;
-   informes y procedencia;
-   registro de parámetros y configuraciones.

La estructura fija de 15 entradas del motor anterior **no será un
requisito**. La nueva infraestructura deberá admitir conjuntos de
entrada variables y roles definidos según cada consenso.

La infraestructura común se especificará de manera independiente de los
algoritmos. Así, incorporar un nuevo consenso no debería exigir
reconstruir la gestión general de archivos y resultados.

La revisión de la infraestructura no implica copiar automáticamente el
código anterior ni modificarlo. Los motores anteriores se conservarán
como referencias archivadas.

## 7. Motores anteriores como comparadores

Los siguientes motores quedan archivados como referencias
experimentales, no como ruta principal de desarrollo:

-   `motor_sinfonico.py`;
-   Motor Propio Dual v2;
-   Motor Fusión Dual v2.

Se podrán utilizar sus resultados y documentación para comparar
comportamientos, reconocer fortalezas y detectar aspectos pendientes. No
se modificarán ni se ejecutarán nuevos procesamientos sin autorización
explícita.

Los resultados anteriores no constituyen una declaración de ganador
definitivo para las nuevas arquitecturas.

## 8. Procedimiento para cerrar cada investigación

Cada consenso seguirá estas etapas:

1.  **Investigación documental:** fundamentos, publicaciones, métodos
    existentes, fórmulas y antecedentes.
2.  **Análisis de compatibilidad:** modelos, servicios, stems, dominios
    y cantidades de entrada que podrían utilizarse.
3.  **Diseño conceptual:** flujo de estimaciones, construcción de
    máscaras y derivación de SDV/SDI desde el Mix Original.
4.  **Análisis de riesgos:** artefactos, bleed, pérdida de contenido,
    fase, dependencia entre modelos, inestabilidad y complejidad.
5.  **Criterios de evaluación:** métricas objetivas y criterios
    auditivos apropiados.
6.  **Especificación técnica:** entradas, roles, parámetros,
    operaciones, salidas, validaciones y procedencia.
7.  **Auditoría documental:** revisión independiente de consistencia,
    viabilidad y cumplimiento de los principios del proyecto.
8.  **Cierre:** registrar decisiones, cuestiones abiertas y limitaciones
    antes de pasar al siguiente consenso.

Una investigación puede cerrarse con limitaciones o con una conclusión
de no viabilidad. No es necesario que todas terminen en una arquitectura
aprobada para implementación.

## 9. Criterios de evaluación

La calidad no se decidirá únicamente por reconstrucción matemática ni
por una sola métrica.

Se estudiarán, según disponibilidad y pertinencia:

-   naturalidad vocal;
-   conservación de timbre, emoción y detalle;
-   conservación de reverberación y espacialidad;
-   bleed vocal en SDI;
-   bleed instrumental en SDV;
-   conservación o *fullness* del contenido deseado;
-   distorsión y artefactos;
-   estabilidad temporal y frecuencial;
-   coherencia estéreo L/R;
-   comportamiento del residuo y reconstrucción;
-   coste computacional y complejidad.

Las métricas objetivas y la evaluación auditiva se documentarán por
separado. Una mejora en SDR, SNR de reconstrucción u otra métrica no
demuestra por sí sola una mejora perceptual.

## 10. Límites y controles del proyecto

Hasta recibir autorización explícita:

-   no se modificarán los motores archivados;
-   no se implementarán nuevos motores;
-   no se ejecutarán separaciones ni procesamientos musicales;
-   no se alterarán archivos de audio;
-   no se cambiarán rutas de resultados ni estructuras existentes;
-   no se aplicarán normalización, ganancia, EQ, limitación, dither,
    remuestreo, desplazamientos temporales ni inversiones de polaridad;
-   no se introducirán downmix mono ni correcciones automáticas de fase;
-   no se declarará un método ganador a partir de investigación
    documental solamente.

Los estados de trabajo se expresarán con precisión: pendiente, en
investigación, no evaluado, no ejecutado, bloqueado, aprobado
documentalmente o probado. Una comprobación documental no se presentará
como prueba auditiva o de procesamiento real.

## 11. Primer trabajo activo: Investigación 1

La primera investigación será **Promedios y ponderaciones**.

Sus variantes iniciales de interés son:

1.  media aritmética;
2.  media ponderada estática;
3.  ponderación por frecuencia;
4.  ponderación por tiempo;
5.  ponderación tiempo-frecuencia;
6.  comparación entre consenso de máscaras y fusión directa de
    estimaciones de señal.

Antes de cerrar esta investigación se deberán responder, al menos, estas
preguntas:

-   ¿Cómo establecer pesos sin disponer necesariamente de fuentes
    originales aisladas?
-   ¿Cómo caracterizar la complementariedad y dependencia entre modelos?
-   ¿Cómo combinar estimaciones provenientes de dominios distintos?
-   ¿Qué estrategia conviene para ponderaciones vocales e instrumentales
    independientes?
-   ¿Qué riesgos introduce la adaptación temporal o frecuencial?
-   ¿Qué método constituye una referencia sencilla, reproducible y justa
    para futuras comparaciones?

La investigación se encuentra iniciada, pero no cerrada. No existe
todavía una selección definitiva de método, modelos, stems, pesos ni
arquitectura.

## 12. Bibliografía inicial

Las siguientes publicaciones constituyen puntos de partida. Sus
resultados no deben extrapolarse automáticamente al proyecto SDV-SDI; se
revisarán sus métodos, condiciones experimentales y limitaciones.

1.  Jaureguiberry, X., Vincent, E., & Richard, G. (2016). *Fusion
    Methods for Speech Enhancement and Audio Source Separation*.
    IEEE/ACM Transactions on Audio, Speech, and Language Processing.\
    https://doi.org/10.1109/TASLP.2016.2553441

2.  Grais, E. M., Roma, G., Simpson, A. J. R., & Plumbley, M. D. (2016).
    *Combining Mask Estimates for Single Channel Audio Source Separation
    Using Deep Neural Networks*. Interspeech.\
    https://doi.org/10.21437/Interspeech.2016-216

3.  Yu, C.-Y., & Cheuk, K.-W. (2021). *Danna-Sep: Unite to separate them
    all*. ISMIR Workshop on Music Source Separation.\
    https://arxiv.org/abs/2112.03752

4.  Solovyev, R. A., Stempkovskiy, A., & Habruseva, T. (2023).
    *Benchmarks and Leaderboards for Sound Demixing Tasks*.\
    https://doi.org/10.48550/arXiv.2305.07489

------------------------------------------------------------------------

## 13. Resultado esperado de esta etapa

Al terminar las investigaciones, el proyecto dispondrá de:

-   documentación independiente y cerrada para cada familia de consenso;
-   una especificación reutilizable de infraestructura común;
-   criterios para seleccionar modelos y stems según el objetivo;
-   diseños técnicos comparables;
-   una evaluación de compatibilidad entre consensos;
-   una decisión fundamentada sobre construir uno, dos o tres motores;
-   una ruta de implementación y pruebas que requerirá autorización
    explícita.

**Principio rector:** libertad para investigar distintas maneras de
obtener los consensos; invariabilidad en que SDV y SDI se derivan
directamente del Mix Original mediante sus respectivas estimaciones
instrumental y vocal.

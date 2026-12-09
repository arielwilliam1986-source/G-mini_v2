# Investigaciones de Consensos — SDV-SDI_SGM

**Plan maestro de referencia:** [Plan de investigación por consensos](../assets/aistudio/Plan_Investigacion_Consensos_SDV_SDI_d52510ea.md)  
**Estrategia activa:** Opción C (cierre documental individual por línea antes de iniciar la siguiente)  
**Informe de auditoría técnica:** [Auditoria_Tecnica_Inv1_Inv2.md](./Auditoria_Tecnica_Inv1_Inv2.md)  
**Última actualización:** 9 de diciembre de 2026  

---

## Estado general de las líneas de investigación

| Línea | Tema | Estado documental | Estado experimental / audio | Documento |
| :--- | :--- | :--- | :--- | :--- |
| **Investigación 1** | Promedios y ponderaciones | **`aprobado documentalmente`** *(actualizado tras auditoría técnica)* | **`no ejecutado`** / **`no evaluado`** / **`no implementado`** | [Investigacion_1_Promedios_y_Ponderaciones.md](./Investigacion_1_Promedios_y_Ponderaciones.md) |
| **Investigación 2** | Consensos robustos | **`aprobado documentalmente`** *(cierre documental aprobado tras auditoría técnica y correcciones H9–H14; no implica validación experimental ni implementación)* | **`no ejecutado`** / **`no evaluado`** / **`no implementado`** | [Investigacion_2_Consensos_Robustos.md](./Investigacion_2_Consensos_Robustos.md) |
| **Investigación 3** | Consensos adaptativos y selección | **`en investigación`** *(tercera revisión correctiva tras segunda auditoría: H3-03, H3-07, H3-10/11, H3-12 y H3-13 a H3-19; **no aprobada documentalmente**, pendiente de última auditoría técnica independiente y revisión final)* | **`no ejecutado`** / **`no evaluado`** / **`no implementado`** | [Investigacion_3_Consensos_Adaptativos_y_Seleccion.md](./Investigacion_3_Consensos_Adaptativos_y_Seleccion.md) |
| **Investigación 4** | Consensos estadísticos y probabilísticos | **`pendiente`** | **`no ejecutado`** | — |
| **Investigación 5** | Fusiones específicas para audio | **`pendiente`** | **`no ejecutado`** | — |
| **Investigación 6** | Consensos híbridos (exploratoria) | **`pendiente`** *(condicional a Investigaciones 1–5)* | **`no ejecutado`** | — |

---

## Reglas invariables y controles vigentes

1. $SDV$ y $SDI$ siempre se derivan directamente desde el **Mix Original** ($SDV = Mix - \widehat{S}_{inst}$, $SDI = Mix - \widehat{S}_{voc}$).
2. El consenso vocal e instrumental son independientes (pueden diferir en modelos, stems, $K$, dominio y método).
3. No se exige complementariedad perfecta ni reconstrucción exacta $SDV + SDI = Mix$.
4. Procesamiento estéreo **L/R independiente** en todas las etapas (prohibido downmix mono).
5. Ninguna investigación cuenta todavía con pruebas auditivas ni ejecución sobre audio real (`no ejecutado` / `no evaluado`).
6. No se implementan motores, no se modifican los motores archivados y no se declara ningún método ganador sin evidencia experimental real (Sección 10).

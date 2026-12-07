# Hallazgos · Brújula Soporte IT · Service Desk SLA Analytics

> **Contexto.** Brújula Soporte IT es una empresa **ficticia**: los tickets, clientes y agentes son
> sintéticos (generador con semilla fija), y el **clima** (Open-Meteo) y los **festivos** (Nager.Date +
> BOCM) de Madrid son **reales**. Periodo: 2024–2025, 25.300 tickets, 40 clientes, 35 agentes, sprints de
> 3 semanas. Las cifras en € llevan el tope del contrato (−3,5 % / +3 % por cliente y sprint).
> Análisis completo y reproducible en [`04_analysis/eda_completo.ipynb`](../04_analysis/eda_completo.ipynb).

## Resumen ejecutivo

Durante el periodo 2024–2025, Brújula Soporte IT registra una facturación simulada de **10,97 M€**, con un
balance económico asociado al SLA de **−68.066 €** (−0,62 % de la cuota): **74.447 €** en bonificaciones
frente a **142.513 €** en penalizaciones.

A pesar de alcanzar un cumplimiento global del **92 %**, el análisis identifica tres factores operativos
asociados al riesgo de incumplimiento:

1. **Disponibilidad de personal.** La reducción de capacidad durante agosto coincide con los niveles de
   cumplimiento más bajos (79–83 %). El modelo de dimensionamiento estima que mantener **31 agentes
   disponibles de 35** (como máximo 4 de vacaciones a la vez) permitiría alcanzar un objetivo del 93 %.
2. **Reasignación de tickets.** Es el indicador de riesgo más fuerte: cada reasignación multiplica por
   2,97 las *odds* de incumplir. El modelo predictivo (**AUC 0,80**) identifica el **44,5 %** de los
   incumplimientos priorizando únicamente el **10 %** de los tickets.
3. **Estacionalidad de la demanda.** El primer día laborable tras un festivo entra un **24 %** más de
   trabajo que un lunes y el cumplimiento baja al **87,0 %** (frente al 93,1 %).

Desde la perspectiva contractual, el riesgo económico se concentra en los segmentos **Gold y Silver**
(objetivos del 95 % y del 90 %). En 2025, **7 de los 8 clientes Gold** quedaron por debajo de su objetivo,
pese a registrar los mejores niveles de servicio.

Los resultados permiten plantear acciones para optimizar la planificación de recursos, reducir las
ineficiencias operativas, anticipar incumplimientos y evaluar la sostenibilidad de los compromisos
contractuales.

---

## Hallazgo 1 — La disponibilidad de personal, principal factor asociado al incumplimiento del SLA en verano

**Dato:**

| | Todo el año | Solo julio y agosto (mismas ausencias) |
|---|---|---|
| % de agentes ausentes (días > 35 °C / ≤ 35 °C) | 21,5 % / 7,4 % | 25,4 % / 25,6 % |
| Incidencias P1/P2 de Infraestructura por día | 1,00 / 0,55 | **1,13 / 0,55** (p = 0,003) |
| % de cumplimiento del SLA | 87,5 % / 92,8 % | **85,7 % / 85,3 %** |

Mes a mes, el % de ausentes y el cumplimiento se mueven juntos (**r = −0,92**, 24 meses). En una regresión
con ausencias y días de calor a la vez (R² = 0,85), **cada punto de ausencias se asocia con 0,48 puntos
menos de cumplimiento (p < 0,001)**, mientras que para el calor **no se detecta un efecto propio
estadísticamente significativo** (p = 0,31).

**Interpretación:** comparando todo el año, las temperaturas elevadas parecen afectar al cumplimiento,
pero actúan como **variable de confusión**: los días de calor coinciden con los de vacaciones. Con las
mismas ausencias, el calor **duplica las incidencias graves de Infraestructura** (servidores,
refrigeración), aunque el equipo las absorbe sin perder SLA. La disponibilidad de personal presenta la
asociación más fuerte con el cumplimiento. Es una relación estadística, no una causa demostrada.

**Acción recomendada:**
- Gestionar el SLA de verano mediante la **política de vacaciones** (ver hallazgo 2) más que con medidas
  centradas en el calor.
- **Guardia de Infraestructura** los días con previsión de más de 35 °C: no por el SLA, sino porque se
  duplican las incidencias graves que sufre el cliente.

![Contexto externo](../04_analysis/outputs/04_contexto_externo.png)

## Hallazgo 2 — Dimensionamiento de plantilla: cómo mantener un SLA del 93 % en agosto

**Dato:** agosto es el mes con **menos** entrada (44,7 tickets por día laborable frente a ~50) y, aun así,
el **peor** en cumplimiento (80,8 %; 79,0 % en 2025, con una media de 10,4 agentes ausentes). El
cumplimiento mensual cae con la carga por agente disponible (R² = 0,67): para sostener un **93 %**, la
carga no debería superar **1,60 tickets por agente y día**. Con la previsión de Prophet para agosto de
2026 (~49 tickets/día; validada con un error medio de 6 tickets/día en el segundo semestre de 2025), se
estiman necesarios **31 agentes disponibles de 35**.

| Cumplimiento que se quiere sostener | 90 % | 92 % | 93 % | 94 % |
|---|---|---|---|---|
| Máximo estimado de agentes de vacaciones a la vez | 6 | 5 | 4 | 3 |

**Interpretación:** el problema de agosto es de **capacidad, no de demanda**, y es planificable: el
volumen es estable y previsible (primer trimestre de 2026: ~3.400 tickets, IC 95 % 2.520–4.276). El cupo
es una **estimación basada en un modelo** de 24 puntos mensuales, no una garantía de cumplimiento.

**Acción recomendada:**
- Fijar un **cupo de vacaciones simultáneas en agosto** (4 para un 93 %) o cubrir el exceso con refuerzo
  temporal. Responsable: dirección del Service Desk y RR. HH., antes de abrir el calendario de vacaciones.
- Revisar el cupo cada año con la previsión actualizada.

![Previsión](../04_analysis/outputs/06_forecast.png)

## Hallazgo 3 — Las reasignaciones como indicador de riesgo de incumplimiento

**Dato:** en un modelo de regresión logística (entrenado con 2024, probado con 2025: **AUC 0,80**), cada
reasignación multiplica por **2,97** las *odds* de incumplir (la razón entre la probabilidad de incumplir
y la de cumplir; no la probabilidad en sí). Los tickets atípicos (los que más SLA consumen) tienen el
**doble de escalados** (≈ 65 % frente al 33 %), y Desarrollo, que recibe los tickets al final de la
cadena, incumple **1 de cada 3** (32,7 %). Revisando solo el **10 % de tickets con más riesgo** se
encuentra el **44,5 % de los incumplimientos**, cuatro veces más que revisando al azar.

**Interpretación:** el incumplimiento no es un problema general (la mediana consume el 40–44 % del SLA),
sino una **cola larga** asociada a las colas entre departamentos: cada reasignación vuelve a poner el
ticket a esperar con el reloj corriendo.

**Acción recomendada:**
- **Lista diaria de escalado preventivo** con los tickets de más riesgo (reasignados, entrados tras un
  festivo, clientes Gold/Silver). Al corte de los datos, los 15 primeros concentraban el 57 % de la
  penalización esperada.
- Mejorar el **triaje en N1** para reducir reasignaciones (enviar a la primera al departamento correcto).

> **Validación pendiente:** el modelo se entrenó con el número **final** de reasignaciones y el
> departamento **final** de cada ticket. En uso real solo se conocerían los valores hasta ese momento,
> así que el AUC de 0,80 es probablemente optimista (ver *Rigor metodológico y limitaciones*).

![Riesgo](../04_analysis/outputs/07_riesgo.png)

## Hallazgo 4 — El departamento con mayor cumplimiento concentra la mayor penalización

**Dato:**

| Departamento | Tickets medidos | % de incumplimiento | % de la penalización |
|---|---|---|---|
| Service Desk N1 | 15.965 (65 %) | **4,3 %** (el mejor) | **36,6 %** (el que más) |
| Desarrollo | 1.030 | **32,7 %** (el peor) | 14,8 % |

**Interpretación:** es un **efecto volumen**: un porcentaje pequeño sobre un elevado volumen de tickets
genera más incumplimientos (686 en N1) que un porcentaje alto sobre pocos (337 en Desarrollo). Tasa e
importe responden a preguntas distintas: la **tasa** indica dónde se concentran las ineficiencias
operativas; el **importe**, dónde se concentra el impacto económico. Los tickets P1 representan una
proporción reducida de la penalización: 1.985 € de 142.513 € (1,4 %).

**Acción recomendada:**
- Para el **impacto económico**: mejoras pequeñas en N1 rinden mucho (1 punto menos de incumplimiento
  ≈ 160 tickets menos en los dos años, unos 80 al año).
- Para el **proceso**: revisar la cadena de escalados hacia Desarrollo (hallazgo 3).

![Pareto](../04_analysis/outputs/03_pareto.png)

## Hallazgo 5 — Clientes Gold: mayor calidad de servicio, mayor exigencia contractual

**Dato:** Gold cumple entre el 92 y el 96 % (más que cualquier otro nivel), pero su objetivo es el
**95 %**: **7 de 8 clientes Gold** quedaron por debajo en 2025 (4 de 8 en 2024). El 43 % de sus sprints cae
en tramo deficiente y otro **18 % queda al borde** (a menos de 1 punto). No se cumple el «80/20»: hacen
falta **14 de 22** clientes para sumar el 80 % de la penalización, y son **los 8 Gold y 6 Silver**.

**Interpretación:** la pérdida no está concentrada en unos pocos clientes problemáticos; la marca el
**nivel de contrato**: el objetivo del 95 % resulta muy exigente para el servicio actual. Bronze no
penaliza por contrato, así que no aparece en la factura aunque incumpla más.

**Acción recomendada:**
- **Alerta de sprints «al borde»** en Gold y Silver antes del cierre de cada sprint: una intervención
  preventiva evita caer de tramo.
- Valorar en la próxima renovación si el objetivo del 95 % es sostenible con la plantilla actual o si
  conviene reforzar la cola Gold.

![Distribución](../04_analysis/outputs/01_distribucion.png)

## Hallazgo 6 — Impacto de los festivos en la demanda y el cumplimiento del SLA

**Dato:** el primer día laborable tras un festivo entran de media **68,9 tickets** frente a 55,5 un lunes
normal (**+24 %**; Mann-Whitney p = 3·10⁻⁵ con 19 días post-festivo). Los tickets de ese día cumplen el
**87,0 %** frente al 93,1 % de un lunes, y en el modelo de riesgo entrar tras un festivo multiplica por
**1,99** las *odds* de incumplir.

**Interpretación:** la cola se acumula mientras no se atiende; ese día y el siguiente se trabaja con
retraso. Es un efecto **predecible**: los festivos se conocen con un año de antelación.

**Acción recomendada:** **reforzar el turno** el primer día laborable tras cada festivo y puente (sin
vacaciones ese día), con prioridad en los tickets de Gold y Silver.

![Estacionalidad](../04_analysis/outputs/02_estacionalidad.png)

## Hallazgo 7 — Oportunidades de revisión contractual mediante segmentación de clientes

**Dato:** agrupando a los clientes solo por cómo usan el servicio (K-Means, 3 grupos; silueta 0,33,
estructura débil), **5 clientes Bronze** caen en el grupo de los Gold y Silver: tienen **152–238 usuarios**
(el segmento Silver contempla clientes desde 200 usuarios) y un incumplimiento del 10–14 %, como los
Silver. Aparte, 5 Bronze pequeños tienen un **4,2 % de P1**, más del doble que el resto.

**Interpretación:** su contrato no se ajusta a su uso real: reciben un servicio propio de Silver con
contrato Bronze y sin compromiso de SLA. Los perfiles son débiles, así que es una pista para revisar caso a
caso, no una segmentación cerrada.

**Acción recomendada:**
- **Gestión de cuentas:** proponer a esos 5 clientes una revisión individual de sus condiciones (paso a
  Silver, con más cuota y un SLA acorde al uso).
- Revisar los Bronze con muchos P1: o son urgencias reales que justifican otro contrato, o se está
  clasificando mal la prioridad.

![Perfiles](../04_analysis/outputs/05_clusters.png)

---

## Rigor metodológico y limitaciones

El proyecto combina datos empresariales sintéticos con información meteorológica y calendarios festivos
reales. Su objetivo es demostrar la capacidad de construir, validar e interpretar una solución analítica
integral en un escenario empresarial simulado.

El generador incorpora **seis relaciones conocidas** (Ficha §2.3): post-festivo, calor → Infraestructura,
saturación, coste del escalado, prioridad de Gold y vacaciones de verano. Detectarlas y cuantificarlas
permite evaluar la metodología. Un efecto inyectado que **no** se presenta como hallazgo: los agentes
senior incumplen menos (odds ratio 0,54) porque el generador los hace un ~18 % más rápidos.

Para garantizar la transparencia y reproducibilidad del análisis, se documentan las siguientes
limitaciones:

- **Historial de dos años**, insuficiente para caracterizar con robustez la estacionalidad anual en
  Prophet; además, los festivos de 2026 no están en los datos.
- **Relaciones estadísticas, no causales**: la relación carga → cumplimiento es una correlación mensual
  (24 puntos), no un experimento.
- **Resultados débiles, reportados como tales**: no se detecta un efecto propio del calor sobre el
  cumplimiento; el volumen por usuario es casi igual en todos los clientes (el generador lo reparte en
  proporción a los usuarios).
- **Segmentación de clientes** con una capacidad de separación limitada (coeficiente de silueta de 0,33).
- **Posible fuga de información en el modelo de riesgo**: usa el número final de reasignaciones y el
  departamento final del ticket, que no se conocen del todo mientras está abierto. Antes de usarlo en
  producción habría que reentrenarlo con los valores disponibles en el momento de la predicción.
- **Previsiones** sujetas a incertidumbre y a los supuestos del modelo.
- **Impacto económico por ticket** calculado mediante una regla de atribución (reparto a partes iguales
  de la penalización entre los tickets incumplidos de cada cliente × sprint).

Los resultados deben interpretarse como evidencias obtenidas en un entorno simulado y como propuestas de
actuación que requerirían validación con datos reales antes de su aplicación empresarial.

---
title: "Procedimiento aplicado · Grupo Ferreyo SL"
description: "El mismo procedimiento resuelto sobre el caso de referencia, para ver cómo queda cada decisión tomada."
icon: material/file-document-edit-outline
---

# Procedimiento aplicado · Grupo Ferreyo SL

**Módulo:** Digitalización aplicada al sistema producto · Desarrollo de Aplicaciones Web (DAW)

!!! abstract "Qué es este documento"

    El [procedimiento](01_Que_debe_contener_un_plan.md) aplicado al [caso de
    referencia](02_Caso_GrupoFerreyo.md). Sirve para **ver cada decisión ya tomada**: qué frentes
    se eligieron, qué objetivos salieron de ahí, qué iniciativas los sostienen, cómo se ordenó la
    hoja de ruta y con qué se mide el avance.

!!! warning "No es un modelo a copiar"

    Es **una** resolución válida del caso, no la única. Otras elecciones de frentes, objetivos o
    indicadores serían igual de defendibles si se justifican. Lo que se muestra aquí es **cómo se
    razona**, no qué hay que escribir.

---

# FASE 1 · Diagnóstico y definición de la visión

## 1.1 Diagnóstico inicial

!!! note "Decisión que se toma aquí"

    Se aborda el frente **A (datos y conectividad)**, que es **la condición de posibilidad** de
    todo lo demás, y se deja el frente D (modelo de servicios) fuera por no ser maduro todavía
    para la organización. La razón está al final de la fase.

### a) Inventario de sistemas IT y OT

| Capa | Elementos | Estado | Conectividad |
|---|---|---|---|
| **IT** | ERP Sage X3, SQE Access, Excel de OEE, correo | En uso | **Entrega de datos de producción al ERP: inexistente** |
| **OT** | 34 máquinas (28 sin sensorización), 5 CNC de 5 ejes, línea de soldadura robotizada, cabina térmica | En uso | **Protocolos propietarios**: ninguna máquina expone estado |
| **Red** | Un único segmento de red para planta y oficina, 20 Mbps, sin QoS | Segmentación OT/IT: **no existe** | — |

!!! tip "La lectura que cambia el diagnóstico"

    El inventario no revela «faltan sistemas»: revela que **falta el eslabón intermedio**.
    La empresa tiene un ERP (que gestiona bien el dinero) y un Excel (que gestiona mal el
    proceso), y **entre ambos no hay nada**. Por eso los dos MES anteriores fracasaron: se quiso
    poner la capa de software donde faltaba la capa de datos.

### b) Mapa de procesos

El diagrama de flujo de valor de la línea 1, levantado con observación directa durante 3 turnos,
arroja un resultado que no aparece en ningún procedimiento escrito:

| Etapa | Tiempo | Observación |
|---|---|---|
| Espera en cola | **61 min** | Espera por planificadora: el papel de producción se pasa a mano al final del turno |
| Mecanizado | 48 min | Incluye microparadas de < 5 min **que nadie registra** |
| Medición y retrabajo | 19 min | La pieza rechazada va a un carro a la espera de retrace |
| Otros | 14 min | — |
| **Lead time total** | **142 min** | **La cola es el 43 % del lead time** |

!!! warning "El hallazgo que reordena las prioridades"

    El 43 % del lead time **no es ejecución**: es **espera por información y por planificadora**.
    Ni una máquina más rápida ni un sensor lo arregla. Lo que lo arregla es **tener el dato de
    producción en tiempo real y que la planificadora se actualice sola**. Esto refuerza la
    decisión desensorizar y lo convierte en el **problema central**, no en uno más.

### c) DAFO

| | Positivo | Negativo |
|---|---|---|
| **Interno** | **Fortalezas:** 34 máquinas con capacidad de producción; cartera de clientes Tier-1 consolidada; OEE real (61 %) muy por debajo del potencial; conocimiento sólido de mecanizado de precisión; capacidad de inversión propia | **Debilidades:** cero datos de proceso; dos fracasos de MES sin lecciones aprendidas; no hay perfil de datos en plantilla; clima digital 2,1/5; sistemas legacy aislados |
| **Externo** | **Oportunidades:** presión de coste del cliente como palanca para digitalizar; IATF 16949 obliga a digitalizar la trazabilidad; proveedores de sensores y cloud maduros y normalizados; subcontratar la analítica a medida | **Amenazas:** competidor con planta gemela digital ya operativo; cierre de un cliente Tier-1 = 20 % de facturación; nuevos requisitos de trazabilidad de la UE; cada auditoría detecta las 3 no conformidades |

!!! tip "El cruce que genera las iniciativas"

    *Debilidad × Oportunidad:* **cero datos** + **la trazabilidad es obligatoria** →
    digitalizar la trazabilidad no es una opción, es el requisito para poder seguir vendiendo.
    *Amenaza × Debilidad:* **competidor con gemelo digital** + **sin perfil de datos** → el plan
    tiene que **formar a alguien**, no solo comprar tecnología.

### d) Madurez digital

| Nivel | ¿La empresa está aquí? | Evidencia |
|---|---|---|
| 0 · Inicial | | |
| 1 · Inicial digitalizado | **Sí** | ERP en finanzas, SQE en Access, hojas Excel en producción. Tareas informatizadas **aisladas**, sin integración |
| 2 · Conectado | No | No hay sistemas conectados entre sí; el ERP no recibe datos de producción |
| 3 · Inteligente | No | No hay datos estructurados de proceso, ni analítica, ni cuadros de mando |
| 4 · Transformador | No | — |

!!! warning "Por qué el nivel 1 condiciona todo el plan"

    Una empresa en nivel 1 **no puede saltar al 3**. Un proyecto de analítica predictiva sobre
    datos que nadie captura en la máquina es un proyecto que se queda en la fase de **demos**. El
    plan tiene que subir de 1 a 2 **antes** de plantearse la analítica, y por eso el primer
    bloque de la hoja de ruta es de datos y conectividad, no de software de gestión.

## 1.2 Visión y objetivos

### Visión a 3 años

> **«Ser una planta que conoce su proceso en tiempo real, donde cada pieza sabe dónde está y
> por qué salió bien o mal, y donde la dirección decide con datos del turno en curso, no con el
> informe del mes cerrado.»**

!!! tip "El test de la visión"

    No es una declaración de intenciones porque **implica dejar de hacer algo**: dejar de
    calcular el OEE a mano el último día del mes, dejar de reconstruir historiales en papel y
    dejar de decidir la producción con la hoja Excel del turno anterior.

### Objetivos del plan (con línea base)

| # | Objetivo | KPI | Línea base | Meta | Plazo |
|---|---|---|---|---|---|
| **O1** | Digitalizar los datos de producción de la línea 1 para que su OEE se pueda calcular **en tiempo real y sin intervención manual** | Desviación entre el OEE calculado automáticamente y el declarado por producción | **13 pts** (61 % real frente a 74 % declarado) | Desviación **≤ 2 puntos** | **9 meses** |
| **O2** | Registrar **todas** las paradas de la línea 1, incluidas las microparadas de menos de 5 min | % de paro registrado sobre el downtime no planificado | **66 %** (1.386 h registradas de 2.100 h) | **≥ 98 %** | **9 meses** |
| **O3** | Reducir el downtime no planificado de la línea 1 mediante el histórico de fallos y la alerta predictiva en los 5 CNC críticos | h/año de downtime no planificado | **2.100 h/año** | **≤ 1.450 h/año** (−31 %) | **15 meses** |
| **O4** | Alcanzar la **trazabilidad completa de lote**: máquina, operario, parámetros de proceso y motivo de rechazo | % de lotes con trazabilidad completa | **0 %** (solo papel, sin parámetros) | **100 %** | **12 meses** |
| **O5** | Cerrar las **3 no conformidades mayores** de IATF 16949 | Nº de no conformidades mayores abiertas | **3** | **0** | **12 meses** |

!!! warning "Los objetivos se derivan de los problemas, no al revés"

    Cada objetivo ataca un problema distinto de la sección 1.1, y cada uno tiene su propio KPI
    con línea base medida. **O1 y O2 atacan el mismo problema (medición)**, pero miden cosas
    distintas: O1 mide la **fidelidad** del dato y O2 la **cobertura** de la captura. Si O2 no se
    cumpliera, O1 daría un OEE igualmente «coherente» pero incompleto: por eso son dos objetivos
    y no uno.

!!! warning "O1 no es un objetivo de mejora del OEE: es de corrección"

    Cuando el sistema mida bien, el OEE que saldrá será **61 %, no 74 %**. El OEE va a **bajar**
    en el papel, y eso no es un fracaso: es el objetivo. O1 no promete un OEE más alto, promete
    un OEE **fiable**.

    El OEE mejora por la vía de O2 y O3 (más paradas registradas y menos paradas no planificadas),
    no por la de O1. Confundir las dos cosas es exactamente el error que hizo que la dirección
    creyera que la planta iba al 74 %.

### Alineación con la estrategia del negocio

| Objetivo estratégico | Objetivo del plan que lo sostiene |
|---|---|
| Reducir el coste de calidad para absorber la caída de precio del 3-5 % anual | O3, O4 |
| Mantener la certificación IATF 16949 y poder facturar a clientes Tier-1 | O4, O5 |
| Competir por plazo y flexibilidad ante pedidos de energía solar | O1, O2 |
| Reducir el coste de las paradas no planificadas | O3 |

!!! note "La prueba de alineación"

    **Cada objetivo del plan sostiene al menos un objetivo estratégico, y cada objetivo
    estratégico tiene al menos una iniciativa detrás.** No hay objetivos del plan "de sobra" y no
    hay objetivos estratégicos "sin cubrir".

---

# FASE 2 · Priorización y hoja de ruta

## 2.1 Priorización de iniciativas

### Matriz impacto / esfuerzo

| | **Esfuerzo bajo** | **Esfuerzo alto** |
|---|---|---|
| **Impacto alto** | **Quick wins** · I1 (reloj de producción con códigos QR), I2 (alertas de parada), I3 (segmentar red y QoS) | **Proyectos estratégicos** · I4 (sensores + gateways en 28 máquinas), I5 (MES sobre la línea 1), I6 (gemelo digital del CNC crítico) |
| **Impacto bajo** | · I7 (cuadro de mando de OEE en el panel de planta) | **Fuera de alcance** · I8 (analítica de proveedores), I9 (gemelo digital de toda la planta) |

### Mapa de dependencias

Este mapa es **la razón por la que el orden importa** y por la que los dos proyectos anteriores
fracasaron:

```
I3 (red y QoS)
      │
      ▼
I4 (sensores + gateways) ──► I5 (MES línea 1) ──► I7 (cuadro de mando)
      │                              │
      │                              ▼
      │                         I8 (analítica de proveedores)  [fase 2]
      ▼
I6 (gemelo digital CNC) ──► I2 (alertas predictivas)
      ▲
I1 (códigos QR) ──────────┘
```

!!! warning "La dependencia que se saltaron los proyectos anteriores"

    En 2019 y en 2022 se empezó por **el software (MES)** sin resolver la **captura de datos**.
    Sin I4, I5 no tiene insumo. En este plan, **I4 es anterior a I5** y no se puede invertir el
    orden. Saltarse esta dependencia es exactamente lo que produjo un presupuesto de 1,6 M€ para
    un sistema que no se integraba con la planta.

### Justificación de las exclusiones

| Iniciativa excluida | Motivo |
|---|---|
| **I8 · Analítica de proveedores** | Es valuable, pero depende de datos de calidad consolidados (I5). Se pasa a la fase 2 del plan, a partir del mes 12 |
| **I9 · Gemelo digital de toda la planta** | Exige datos de proceso de las 34 máquinas, no solo de la línea 1. Se limita a **un único activo crítico** (I6) como prueba de valor |
| **Front D · Modelo de servicios (servitización)** | No es un problema de datos sino de modelo de negocio y comercial. No hay en la empresa ninguna estructura comercial preparada para vender capacidad instalada. Se aborda en un plan posterior |
| **Front E · Personas** como iniciativa aislada | No se excluye: **se integra como parte de las iniciativas** (formación dentro de I4 e I5), porque una formación separada del proyecto es formación que se olvida |

!!! tip "La coherencia con el caso"

    El [caso](02_Caso_GrupoFerreyo.md) planteaba **cinco frentes**. En este plan entran el **A**
    (datos y conectividad) y el **C** (mantenimiento predictivo), de forma **integrada** porque
    comparten la misma infraestructura de captura. El **B** (trazabilidad) entra como
    **consecuencia** del A: no tiene sentido un proyecto de trazabilidad sin datos de proceso.
    El **D** y el **E** quedan fuera o se integran, como se explica arriba.

## 2.2 Hoja de ruta

| Horizonte | Periodo | Hitos | Iniciativas |
|---|---|---|---|
| **Corto plazo** | 0-6 meses | H1 · Red segura y priorizada. H2 · Códigos QR en la línea 1. H3 · Relojes y alertas de parada | I3, I1, I2 |
| **Medio plazo** | 6-18 meses | H4 · Sensorización de las 28 máquinas. H5 · MES en producción. H6 · Gemelo digital del CNC crítico. H7 · Trazabilidad completa | I4, I5, I6, I7 |
| **Largo plazo** | 1-3 años | H8 · Analítica de proveedores. H9 · Escalado a la planta 2. H10 · Revisión de la visión | Fase 2 del plan |

!!! warning "El horizonte vacío no es un horizonte"

    El largo plazo no está vacío: tiene tres hitos con contenido. Y hay **dos hitos en el medio**
    plazo, que es donde fallan los planes que sólo cuentan el principio y el final.

## 2.3 Recursos, responsables y entregables

| Hito | Entregable verificable | Recursos | Responsable (por rol) | Depende de |
|---|---|---|---|---|
| **H1** | Red planta-oficina segmentada, QoS configurado, informe de ciberseguridad sin riesgo alto | 2 semanas de 1 sysadmin + 40 h de un contractor de redes | Sysadmin | — |
| **H2** | 100 % de las piezas de la línea 1 identificadas por código QR en cada operación | 1 dispositivo móvil por turno, etiquetas, 3 h de formación por turno | Jefe de producción | H1 |
| **H3** | Cuadro de OEE de la línea 1 funcionando en el panel de planta, con datos en tiempo real | 1 profesional de datos, licencia, 40 h de desarrollo | Analista de datos | H1, H2 |
| **H4** | 28 máquinas instrumentadas, 98 % de las paradas registradas | 34 sensores, 6 gateways, 180 h de instalación | Responsable de OT | H1 |
| **H5** | MES en producción en la línea 1, con integración real con el ERP | Licencia MES, 320 h de integración, 120 h de formación | PMO + Proveedor | H4 |
| **H6** | Gemelo digital del CNC de 5 ejes con modelo de fallo y alerta predictiva | Modelo, 90 h de data science, 6 meses de histórico | Data scientist (externo) | H4, H5 |
| **H7** | 100 % de lotes con trazabilidad completa; 3 no conformidades cerradas | 60 h de calidad, auditoría externa | Responsable de calidad | H5 |
| **H8** | Scorecard de proveedores con tasa de defecto por proveedor | 60 h de analítica | Analista de datos | H5, H6 |

!!! tip "Por qué el responsable nunca es «sistemas»"

    El responsable del hito **H7** es calidad, no sistemas: porque lo que se entrega es
    trazabilidad y el cierre de no conformidades, que son objetivos de calidad. Sistemas
    construye; calidad responde. **El jefe del proceso es quien responde del resultado.**

## 2.4 Gobernanza

| Órgano | Composición | Cadencia | Función |
|---|---|---|---|
| **Comité de dirección** | Dirección general + jefes de planta, producción, calidad y mantenimiento | Mensual | Aprueba presupuesto, escalado y cambios de hoja de ruta |
| **PMO de transformación** | 1 project manager, 1 analyst de datos, 1 sysadmin | Semanal | Seguimiento de hitos, riesgos, consolidation de indicadores |
| **Business owners** | Jefes de producción, calidad y mantenimiento | Quincenal | Validan que el dato sirve para su decisión |
| **Champions de turno** | 1 por turno (4 en total) + jefe de mantenimiento | Semanal | Recogen resistencia real, tester del dato, enlace con la plantilla |

!!! warning "El dato que decide el modelo de gobierno"

    Hay **1 solo champion identificado** y **0 perfiles de datos en plantilla**. Eso hace que el
    comité dirección tenga que aprobar **contratar o formar al menos una persona de datos antes
    del mes 3**, porque el H3 (cuadro de mando) no se puede construir con el software: se
    construye con alguien que entienda los datos.

## 2.5 Riesgos

| # | Riesgo | Prob. | Impacto | Mitigación | Responsable |
|---|---|---|---|---|---|
| R1 | **La plantilla no adopta el sistema** (clima 2,1/5, edad media 48 años, 11 % de rotación) | Alta | Alto | Formación por turno dentro de cada hito; 4 champions; el sistema **no** se usa para vigilar al operario, se usa para planificar. Se comunica esto por escrito | Dirección + RRHH |
| R2 | **El proyecto se desvía a "modo MES"** y se personaliza por cliente, como en 2019 y 2022 | Media | Alto | **Alcance cerrado en el contrato**: 1 línea, 1 producto, cero parametrizaciones por cliente. Cualquier personalización se tramita como proyecto nuevo | PMO |
| R3 | Los **CNC de 5 ejes no exponen datos** (protocolos propietarios) | Alta | Medio | Compra de **pasarelas industriales** (gateway) que traduce el protocolo a OPC-UA. Presupuesto de contingency del 12 % | Responsable de OT |
| R4 | **No hay perfil de datos** en plantilla | Alta | Alto | Contratar 1 analyst de datos en el mes 1; formación cruzada de 2 técnicos de mantenimiento | Dirección |
| R5 | **El histórico de fallos no se digitaliza a tiempo** y el predictivo (H6) no tiene datos | Media | Alto | H3 y H4 exigen **registrar** desde el mes 2; el predictivo solo arranca cuando hay 6 meses de histórico | PMO |
| R6 | **Presupuesto**: el plan pide una inversión alta para una empresa de 118 personas | Media | Alto | **Inversión por fases con revisión en cada hito**: si el H4 no cumple el 98 % de captura, el H5 no se contrata. Cada fase tiene su propia decisión de inversión | Comité de dirección |
| R7 | El competidor con gemelo digital **gana un cliente Tier-1** | Media | Muy alto | Los 3 objetivos de O4 y O5 son la **defensa**: sin trazabilidad no se puede factar a esos clientes | Dirección |

!!! tip "El riesgo que vale la pena"

    **R2 y R7 no son riesgos técnicos**: son riesgos de estrategia. Son los que pueden hacer
    fracasar el plan, y por eso tienen responsable de dirección y no de sistemas. «Que el
    proveedor no entregue a tiempo» es un riesgo de manual; «que volvamos a comprar software
    sin datos debajo» es el riesgo real de esta empresa.

---

# FASE 3 · Ejecución y gestión del cambio

## 3.1 Modelo de implantación

| Fase | Contenido | Duración | Criterio de salida |
|---|---|---|---|
| **Pilotaje** | I1 + I2 + I3 en la línea 1 únicamente, con 12 operarios | Meses 1-4 | 90 % de las microparadas registradas |
| **Despliegue** | I4 + I5 en la línea 1 y en el turno de noche | Meses 5-10 | 98 % de captura; ERP alimentado con producción |
| **Escalado** | I6 + I7 + inicio de planta 2 | Meses 11-18 | Trazabilidad al 100 %; alertas predictivas operativas |

!!! tip "Dónde se aprende"

    El piloto de los meses 1-4 es la fase más barata de equivocarse. El aprendizaje más valioso
    es concreto: **si el operario introduce el código QR en menos de 3 segundos, funciona; si
    tarda más, se busca una solución distinta**. Ese dato se mide en el piloto y decide el
    diseño de la despliegue.

## 3.2 Gestión del cambio

| Palanca | Aplicación concreta en este plan |
|---|---|
| **Comunicación** | Comunicación **en el turno**, no por correo: 10 min en el relevo de turno en cada hito. Mensaje: *el sistema sirve para planificar mejor, no para controlar al operario* |
| **Formación** | 3 h por turno en H2 (código QR), 8 h para los 4 técnicos en H4 (lectura de sensores), formación por rol con manual de 4 páginas en el Pocket de cada operario |
| **Incentivos** | El OEE de la línea pasa a formar parte de la **concertación del turno**: el equipo que mejora el OEE participa en el reparto de productivity. Sin esto, el dato se ve como el KPI de la empresa sobre el operario |
| **Champions** | 4 champions de turno (uno por turno), con **tiempo asignado**: 2 h/semana fuera de su carga de producción |
| **Atención a la resistencia** | Entrevistas individuales antes de H2 con los 12 operarios del piloto. Motivos previstos: pérdida de control, carga extra, miedo al seguimiento. Se responde con formación, con el compromiso escrito de no usarlo para evaluar personas y con el ciclo de incentivos |

!!! warning "La resistencia casi siempre es legítima"

    El dato de clima digital (2,1/5) dice que esta plantilla **ya tiene motivos para desconfiar**.
    Un plan que llega con un software nuevo y unoplano de cumplimiento es un plan que va a
    funcionar contra ellos. La respuesta aquí no es comunicar más, es **cambiar el sistema para que les
    apporten**: incentives por turno, planificación real y la trazabilidad que les evita
    reconstructions de 3 semanas de historial.

!!! note "El punto de fricción inevitable: el doble registro"

    Durante el piloto, la línea 1 **seguirá rellenando la hoja de producción en papel** junto al
    sistema digital. El doble registro es una fuente de discrepancia entre datos y una fuente de
    resistencia. Se asume de forma explícita, con fecha de fin (mes 5) y con el criterio de que
    **el sistema digital es el que vale**: si las cifras no coinciden, la digital manda.

## 3.3 Metodología de trabajo

| Tipo de iniciativa | Metodología | Motivo |
|---|---|---|
| H1-H4 (red, QR, sensores) | **Scrum** en sprints de 2 semanas | Iteración rápida, ajuste con los operarios |
| H5 (MES) | **Incrementos con entrega cada 4 semanas** | Un MES no se entrega entero: se entrega por módulo |
| H6 (gemelo digital) | **Kanban + experimentación** | Incertidumbre alta: se prueban modelos y se miden |
| H7 (trazabilidad y calidad) | **Gestión de proyecto clásica** (fases) | Requisitos estables y normativa a cumplir |

!!! note "Ágil no es improvisar"

    La agilidad exige **más** disciplina: Definition of Done, retrospectivas, y un backlog
    visible para la plantilla. Sin eso, «ágil» es sólo una forma de dejar cosas sin terminar.

---

# FASE 4 · Medición y mejora continua

## 4.1 Indicadores

| # | Indicador | Objetivo | Línea base | Meta | Método de medición | Frecuencia |
|---|---|---|---|---|---|---|
| 1 | **Desviación entre el OEE automático y el declarado** | O1 | 13 pts (61 % real / 74 % declarado) | ≤ 2 pts | Cálculo estándar (disponibilidad × rendimiento × calidad) sobre datos del MES, media móvil 7 días, contrastado con el OEE que declara producción. El cálculo automático sustituye a la hoja manual | Semanal |
| 2 | **% de paro registrado** | O2 | 66 % (1.386 de 2.100 h) | ≥ 98 % | Eventos de paro con duración > 30 s registrados por los sensores, contrastados con el parte de turno, sobre el downtime no planificado de la línea. Se acepta un 2 % de desviación por eventos de duración indetectable | Semanal |
| 3 | **Downtime no planificado** | O3 | 2.100 h/año | ≤ 1.450 h/año | Registro de averías del MES: hora de inicio, hora de fin, código de fallo, causa. Media móvil anualizada | Mensual |
| 4 | **% de lotes con trazabilidad completa** | O4 | 0 % | 100 % | Auditoría mensual de 30 lotes sobre el MES: máquina, operario, parámetros de proceso y motivo de rechazo presentes en los 4 campos | Mensual |
| 5 | **No conformidades mayores IATF 16949** | O5 | 3 | 0 | Informe de la auditoría externa del organismo de certificación | Semestral |
| 6 | **Horas de formación por persona de planta** | transversal | 0 h en 3 años | ≥ 12 h | Registro de formación | Trimestral |
| 7 | **% de adopción: operarios que registran la parada en menos de 60 s** | transversal | 0 % (no existe) | ≥ 90 % | Registro de eventos en el MES | Mensual |

!!! info "Por qué hay siete indicadores para cinco objetivos"

    Los indicadores 6 y 7 son **de bloque de personas**, y no son decorativos: el 7 es el indicador
    que **anticipa el fracaso**. Un proyecto con el 60 % de adopción real está a punto de fracasar
    aunque los indicadores técnicos cuadren. Sin el 7, el plan se entera del problema cuando ya
    no tiene arreglo.

!!! warning "Cada indicador tiene su línea base medida"

    Los siete tienen línea base **con método**, los siete se pueden recalcular con la misma
    herramienta con la que se midieron al inicio, y **cada uno está asociado a un objetivo**. El
    indicador 1 es el que más se vigila: sin él, el OEE «automático» podría estar sesgado por el
    mismo criterio de microparadas que la hoja manual.

## 4.2 Impacto esperado

### Beneficios esperados

**Económicos.** El cálculo se hace sobre los datos de referencia del caso:

```
Downtime no planificado:  (2.100 − 1.450) h/año × 1.450 €/h de línea parada = 942.500 €/año
Retrabajos reducidos:      1.050 piezas (−27 %) × 4,80 €/pieza             =   5.040 €/año
Lead time:                    37 min × 38 €/min de capital circulante     =   1.406 €/año
                                                                              -------------
Ahorro anual total del plan                                                  ≈ 948.946 €/año
```

!!! warning "El cálculo del downtime es el que hay que mirar dos veces"

    942.500 € al año es una cifra **atractiva**, y precisamente por eso hay que ser honesto: la
    reducción de 650 h/año se apoya en el gemelo digital del CNC crítico (H6), que **es el hito
    con más incertidumbre del plan**. Si H6 se retrasa un trimestre, el ahorro se retrasa con
    él.

    Fíjate además en el reparto: **el 99 % del ahorro viene de un solo objetivo** (O3). Los
    otros dos aportan unos 6.400 € al año. Es un plan muy asimétrico, y eso hay que decirlo:
    **si H6 falla, el plan no ha valido el dinero**, aunque haya mejorado la trazabilidad, que
    es su otro valor.

!!! tip "Por qué el compromiso del año 1 es mucho menor"

    Por eso el plan **no compromete** el ahorro del downtime en el primer año: el compromiso del
    año 1 es de **6.446 €** (retrabajos + lead time), que depende de los hitos más ciertos.
    La cifra de 948.946 € es el **potencial a pleno rendimiento**, alcanzable en el año 3,
    cuando el gemelo digital ya esté en operación y con histórico.

**De cumplimiento.** Con O4 y O5 se cierra la exposición de la certificación IATF 16949. Con la
certificación en riesgo, el riesgo no es una multa: es **el 62 % de la facturación** de
automoción en juego.

**De personas.** El objetivo de formación (12 h) y el de adopción (90 %) son **objetivos del
plan**, no un efecto secundario. Una plantilla que usa el sistema porque le facilita el turno es
la diferencia entre un proyecto que se sostiene y uno que se apaga en el cambio de jefe de
planta.

**De sostenibilidad.** La línea de mecanizado emite ~1,9 t CO₂e/año. Reducir un 31 % el downtime
no planificado y un 27 % los retrabajos reduce la energía asociada a la producción defectuosa y
el consumo de material rehecho. Es un efecto secundario **no incluido como objetivo**, y no se
presenta como tal.

### Riesgos y oportunidades

| Tipo | Riesgo u oportunidad |
|---|---|
| **Riesgo** | La resistances de la plantilla (R1) se manifiesta en el H2: el operario no introduce el código QR porque "no le compensa". **Mitigación**: medir el tiempo real de introducción en el piloto y, si supera los 3 s, sustituir por lecturaNFC o escaneo automático en la puerta de la máquina |
| **Riesgo** | El OEE "automático" puede **no coincidir** con el OEE manual durante el piloto, y ese desacuerdo, sin explicar, destruye la credibilidad del sistema. **Mitigación**: publicar el criterio de microparadas (≥ 30 s) en el panel de planta, y explicar en qué se diferencia del criterio manual |
| **Riesgo** | Un cliente Tier-1 exige el gemelo digital **antes** de que el plan lo tenga. **Mitigación**: comunicar en el roadmap a los 3 clientes principales el H6 (mes 12-15) y, en el peor caso, comunicar el **estado real** de la planta, que ya es mejor que el de 2019 |
| **Oportunidad** | La trazabilidad completa permite **vender la capacidad instalada** con SLA (el frente D que queda fuera), que es la vía natural de diversificación de un proveedor Tier-2 |
| **Oportunidad** | El registro de calidad por máquina y por turno **localiza el problema real** de los 3.800 retrabajos: si el 40 % se concentra en una máquina o en un proveedor, el ahorro es directo y no requiere proyecto |
| **Oportunidad** | Digitalizar el proceso es el argumento comercial para acceder a **clientes de energía solar**, cuyo perfil de compra (plazo, flexibilidad, datos) se ajusta mejor al modelo digital que al del cliente de automoción |

---

## Criterios que guían estas decisiones

| Qué hace que la decisión sea sólida | Qué la haría frágil |
|---|---|
| **La coherencia interna:** la ficha dice 118 personas y 34 máquinas; todo lo demás debe cuadrar | Copiar este ejemplo: los datos son de otra empresa |
| **Las cuentas a la vista:** «(2.100 − 1.450) × 1.450 = 942.500 €» es una demostración; «reduciremos el downtime» es una afirmación | Presentar el ahorro del gemelo digital como comprometido en el año 1 |
| **El orden de las dependencias:** sensorizar antes de digitalizar | Empezar por el MES, como en 2019 y 2022 |
| **El límite del alcance:** 1 línea, 1 producto, 0 parametrizaciones por cliente | Un MES «generalista» para toda la empresa, con un presupuesto de 1,6 M€ |
| **La honestidad sobre la incertidumbre:** el hito de mayor riesgo es el que más se aporta al año 1 | Meter los 3 hitos de mayor incertidumbre en el primer semestre |
| **El bloque de personas como objetivo, no como coste:** formación y adopción tienen línea base y meta | Dar por hecho que la plantilla adoptará la herramienta |
| **Un plan modesto:** 5 objetivos en 18 meses para una empresa de 118 personas | 14 hitos en 9 meses |

!!! question "Sobre el número de objetivos"

    Aquí se usan **cinco**, y salen de los cinco problemas del caso. La alternativa sería
    **fusionar O1 y O2** en un único objetivo («medir la línea en tiempo real») y dejar un solo
    indicador, aceptando que el % de cobertura de captura deja de tener meta propia. Lo que no es
    negociable es que **cada objetivo tenga su indicador y que los indicadores midan cosas
    distintas**.

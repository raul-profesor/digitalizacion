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

    Se abordan los frentes **B (validación e integridad)**, **C (rendimiento)** y **D
    (integración)**, que son los tres que corresponden al equipo de DAW. Del frente **A** se
    asume la parte que le toca al desarrollo (el modelo de datos y el *gateway*), y la parte de
    red se escala a dirección. La razón está al final de la fase.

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
    decisión de sensorizar y lo convierte en el **problema central**, no en uno más.

### b bis) Diagnóstico del producto digital

Este es el diagnóstico **del lado de DAW**, y es el que ordena el plan. El inventario de sistemas
dice qué hay; este dice **qué está mal en el software que controlamos**.

| Capa de la jerarquía | Estado medido | Qué falla |
|---|---|---|
| **Capturar** | 28 de 34 máquinas sin sensorizar. Los 6 sensores existentes sólo cuentan piezas | No hay dato de máquina más allá del contador. Sin estado, no hay parada |
| **Integrar** | ERP por ODBC, 9 consultas por parte de trabajo, **sin caché** | Cada parte reconsulta el ERP: 9 idas y vueltas por parte |
| **Validar** | **Sólo en el cliente**. El servidor acepta cualquier JSON | **La frontera de confianza está mal puesta**: cualquiera que llegue al servidor puede escribir una parte de trabajo falsificada |
| **Presentar** | 3,4 MB de inicio, 5,1 MB en la parte de trabajo, LCP 4,4 s, 118 peticiones | En la red de planta, con tablets, **el operario no puede trabajar**: la parte tarda 4,4 s en aparecer |
| **Analizar** | Cobertura de tests del 12 %. Sin histórico de eventos | No se puede saber qué falla ni cuándo |

!!! abstract "El diagnóstico en una frase"

    **La intranet de planta funciona, pero no es de fiar y no es usable.** Es el único sistema que
    el personal de planta abre cada día, y en un turno con prisa, con LCP de 4,4 s y sin validación
    en el servidor, se evita.

    Los dos problemas son **enteramente de DAW**: no hacen falta sensores nuevos para resolverlos.
    Uno se arregla con esquemas y validación en el servidor; el otro, con compresión de imágenes,
    *code splitting* y caché.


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
| **O1** | **Validar en el servidor** toda la entrada de datos de la intranet de planta, con esquemas de tipos, control de acceso por rol y registro de auditoría de quién firma cada parte de trabajo | % de endpoints de escritura con validación en servidor y registro de auditoría | **0 %** (validación sólo en el cliente) | **100 %** | **6 meses** |
| **O2** | Reducir el peso y el tiempo de carga de la **parte de trabajo** para que sea utilizable en la red de planta y en las tablets del taller | LCP de la parte de trabajo (móvil, red de planta) | **4,4 s** | **≤ 2,0 s** | **6 meses** |
| **O3** | Eliminar las consultas repetidas al ERP y al servidor en cada parte de trabajo, concentrando la lectura en **una consulta por parte** | Consultas a PostgreSQL por parte de trabajo | **27** | **≤ 8** | **9 meses** |
| **O4** | Registrar **todas** las paradas de la línea 1, incluidas las microparadas de menos de 5 min, capturando el dato de máquina vía *gateway* | % de paro registrado sobre el downtime no planificado | **66 %** (1.386 h registradas de 2.100 h) | **≥ 98 %** | **12 meses** |
| **O5** | Alcanzar la **trazabilidad completa de lote** en la aplicación: máquina, operario, parámetros de proceso y motivo de rechazo, y cerrar las **3 no conformidades mayores** de IATF 16949 | % de lotes con trazabilidad completa en el sistema | **0 %** (solo papel, sin parámetros) | **100 %** | **12 meses** |

!!! warning "Todos los objetivos son ejecutables por el equipo de DAW"

    Cada objetivo se sostiene sobre una decisión que el equipo de desarrollo toma: **qué se valida**
    (O1), **cuánto se envía y cuánto tarda** (O2), **cuántas veces se pregunta al servidor** (O3),
    **qué datos se capturan de la máquina y cómo llegan** (O4) y **qué se guarda de cada lote**
    (O5).

    Los dos que no lo son —**segmentar la red** y **comprar sensores**— aparecen en el plan con su
    responsable, pero no como objetivos del equipo de desarrollo. Un plan de DAW que incluye
    objetivos que el perfil no puede ejecutar es un plan que se queda a medias.

!!! tip "Por qué O1 va primero, y no es una casualidad"

    **O1 es el único objetivo que protege a la empresa de un daño ya existente**: hoy cualquiera
    que alcance el servidor puede escribir una parte de trabajo falsificada, y eso es un problema
    de trazabilidad y de auditoría, no de rendimiento. Los demás objetivos *mejoran*; O1
    *corta un riesgo*.

    Por eso es un **quick win** del bloque de validación, y por eso va en el primer trimestre,
    aunque el impacto en negocio no sea el más alto de los cinco.

### Alineación con la estrategia del negocio

| Objetivo estratégico | Objetivo del plan que lo sostiene |
|---|---|
| Reducir el coste de calidad para absorber la caída de precio del 3-5 % anual | O4, O5 |
| Mantener la certificación IATF 16949 y poder factar a clientes Tier-1 | O1, O5 |
| Conseguir que el personal de planta use el sistema en lugar de la papeleta | O1, O2 |
| Reducir el coste de las paradas no planificadas | O4 |

!!! note "La prueba de alineación"

    **Cada objetivo del plan sostiene al menos un objetivo estratégico, y cada objetivo
    estratégico tiene al menos una iniciativa detrás.** No hay objetivos del plan «de sobra» y no
    hay objetivos estratégicos «sin cubrir».



# FASE 2 · Priorización y hoja de ruta

## 2.1 Priorización de iniciativas

### Matriz impacto / esfuerzo

| | **Esfuerzo bajo** | **Esfuerzo alto** |
|---|---|---|
| **Impacto alto** | **Quick wins** · I1 (validación en servidor + auditoría), I2 (imágenes y *code splitting*), I3 (caché y consulta única a PostgreSQL) | **Proyectos estratégicos** · I4 (gateway y captura de máquina), I5 (integración con el ERP por API), I6 (gemelo digital del CNC crítico) |
| **Impacto bajo** | · I7 (cuadro de mando en la intranet) | **Fuera de alcance** · I8 (analítica de proveedores), I9 (gemelo digital de toda la planta) |

!!! tip "Las tres acciones que decide el equipo de DAW"

    De las nueve iniciativas, **tres son enteramente de desarrollo** y son además los tres *quick
    wins*: **validar en el servidor** (I1), **aligerar el cliente** (I2) y **reducir las consultas**
    (I3). Las tres atacan, por este orden, un daño existente (seguridad), una barrera de uso
    (rendimiento) y un coste de infraestructura (consultas).

    Ninguna requiere comprar nada, y por eso pueden empezar en el mes 1.

### Mapa de dependencias

Este mapa es **la razón por la que el orden importa** y por la que los dos proyectos anteriores
fracasaron:

```
I1 (validación) ──┬─► I5 (integración ERP por API) ──► I8 (analítica)  [fase 2]
                   │
I2 (peso y LCP) ──┼─► I3 (caché y consultas) ─────────► I7 (cuadro de mando)
                   │
I4 (gateway) ─────┴─► I6 (gemelo digital CNC) ───────► O4 (paradas registradas)
```

!!! warning "La dependencia que se saltaron los proyectos anteriores"

    En 2019 y en 2022 se empezó por **el software (MES)** sin resolver la **captura de datos**.
    Sin I4, I5 no tiene insumo. En este plan, **I4 es anterior a I5** y no se puede invertir el
    orden. Saltarse esta dependencia es exactamente lo que produjo un presupuesto de 1,6 M€ para
    un sistema que no se integraba con la planta.

    La diferencia con este plan es que **I1, I2 e I3 no dependen de nada**: son trabajo sobre el
    código que ya existe. Por eso son los *quick wins* y por eso pueden empezar de inmediato.

### Justificación de las exclusiones

| Iniciativa excluida | Motivo |
|---|---|
| **I8 · Analítica de proveedores** | Es valuable, pero depende de datos de calidad consolidados (I5). Se pasa a la fase 2 del plan, a partir del mes 12 |
| **I9 · Gemelo digital de toda la planta** | Exige datos de proceso de las 34 máquinas, no solo de la línea 1. Se limita a **un único activo crítico** (I6) como prueba de valor |
| **Front D · Modelo de servicios (servitización)** | No es un problema de software ni de datos: es de modelo de negocio y comercial. No hay en la empresa ninguna estructura comercial preparada para vender capacidad instalada. Se aborda en un plan posterior |
| **Segmentación de la red OT/IT** | **Es decisión de ASIR y de dirección**, no de DAW. Aparece en el plan con su responsable, pero **no es un objetivo del equipo de desarrollo**. Sacarlo del alcance del equipo no significa negarlo: significa que tiene que ir en otro plan, con su presupuesto |
| **Formación como iniciativa aislada** | No se excluye: **se integra dentro de cada hito** (formación dentro de I1, I2 e I4), porque una formación separada del proyecto es formación que se olvida |

!!! tip "La coherencia con el caso"

    El [caso](02_Caso_GrupoFerreyo.md) planteaba **cinco frentes**. En este plan entran el **B**
    (validación), el **C** (rendimiento) y el **D** (integración), que son los tres del perfil de
    DAW. El **A** se asume sólo en su parte de software (el *gateway* y el modelo de datos) y el
    resto se escala a dirección. El frente de **personas y cultura** se integra dentro de los
    hitos, como se explica arriba.


## 2.2 Hoja de ruta

| Horizonte | Periodo | Hitos | Iniciativas |
|---|---|---|---|
| **Corto plazo** | 0-6 meses | H1 · Validación en servidor y auditoría. H2 · Peso y LCP de la parte de trabajo. H3 · Consulta única y caché | I1, I2, I3 |
| **Medio plazo** | 6-18 meses | H4 · *Gateway* y captura de máquina. H5 · Integración del ERP por API. H6 · Gemelo digital del CNC crítico. H7 · Trazabilidad completa | I4, I5, I6 |
| **Largo plazo** | 1-3 años | H8 · Analítica de proveedores. H9 · Escalado a la planta 2. H10 · Revisión de la visión | Fase 2 del plan |

!!! warning "El horizonte vacío no es un horizonte"

    El largo plazo no está vacío: tiene tres hitos con contenido. Y hay **dos hitos en el medio**
    plazo, que es donde fallan los planes que sólo cuentan el principio y el final.

## 2.3 Recursos, responsables y entregables

| Hito | Entregable verificable | Recursos | Responsable (por rol) | Depende de |
|---|---|---|---|---|
| **H1** | **Validación en servidor** en los 4 endpoints de escritura, con registro de auditoría y control de acceso por rol. **Cobertura de tests del 12 % al 60 %** | 60 h de desarrollo, 20 h de tests | Dev fullstack | — |
| **H2** | Imágenes en WebP con `srcset`, carga diferida y *code splitting*. **LCP de la parte de trabajo ≤ 2,0 s** y peso ≤ 1,8 MB | 40 h de desarrollo, 4 h de formación por turno | Dev frontend | — |
| **H3** | **Una consulta** a PostgreSQL por parte de trabajo, caché de servidor y cliente HTTP al ERP con deduplicación | 35 h de desarrollo | Dev backend | H2 |
| **H4** | *Gateway* industrial que traduce el protocolo de los CNC a OPC-UA y publica el estado por MQTT. **98 % de las paradas registradas** | 6 gateways, 180 h de instalación, 40 h de desarrollo del *subscriptor* | Responsable de OT + dev backend | H3 |
| **H5** | Integración del ERP por **API REST** en lugar de ODBC, con modelo de datos unificado y *webhooks* | 120 h de desarrollo, 60 h con el proveedor del ERP | Dev backend + proveedor | H1, H3 |
| **H6** | Gemelo digital del CNC de 5 ejes con modelo de fallo y alerta predictiva | 90 h de *data science*, 6 meses de histórico | *Data scientist* (externo) | H4, H5 |
| **H7** | **100 %** de lotes con trazabilidad completa en la aplicación; 3 no conformidades cerradas | 60 h de calidad y desarrollo, auditoría externa | Responsable de calidad + dev fullstack | H1, H5 |
| **H8** | Scorecard de proveedores con tasa de defecto por proveedor | 60 h de analítica | Analista de datos | H5, H6 |

!!! tip "Por qué el responsable nunca es «sistemas»"

    El responsable del hito **H7** es calidad, con el desarrollo como apoyo: porque lo que se
    entrega es trazabilidad y el cierre de no conformidades, que son objetivos de calidad.
    Sistemas construye; calidad responde. **El jefe del proceso es quien responde del
    resultado.**

    Y al revés: el responsable de **H4** es OT, no desarrollo, porque **comprar y colocar los
    sensores no es software**. El equipo de DAW desarrolla el *subscriptor* que consume lo que
    el *gateway* publica, pero no es dueño del sensor.

## 2.4 Gobernanza

| Órgano | Composición | Cadencia | Función |
|---|---|---|---|
| **Comité de dirección** | Dirección general + jefes de planta, producción, calidad y mantenimiento | Mensual | Aprueba presupuesto, escalado y cambios de hoja de ruta |
| **PMO de transformación** | 1 *project manager*, 1 analista de datos, 1 sysadmin | Semanal | Seguimiento de hitos, riesgos, consolidación de indicadores |
| **Business owners** | Jefes de producción, calidad y mantenimiento | Quincenal | Validan que el dato sirve para su decisión |
| **Champions de turno** | 1 por turno (4 en total) + jefe de mantenimiento | Semanal | Recogen resistencia real, testean el dato, hacen de enlace con la plantilla |

!!! warning "El dato que decide el modelo de gobierno"

    Hay **1 solo champion identificado** y **0 perfiles de datos en plantilla**. Eso hace que el
    comité de dirección tenga que aprobar **contratar o formar al menos una persona de datos antes
    del mes 3**, porque el H3 (cuadro de mando) no se puede construir con el software: se
    construye con alguien que entienda los datos.

    Y hay una segunda decisión que el comité tiene que tomar: **quién responde de la red**. Hoy
    la red de planta es responsabilidad de sistemas, que es un perfil de ASIR, pero el plan
    necesita que alguien de IT se siente a **priorizar el tráfico de la aplicación** en la red
    de fábrica. Sin eso, el H2 puede estar perfecto y seguir sin notarse.

## 2.5 Riesgos

| # | Riesgo | Prob. | Impacto | Mitigación | Responsable |
|---|---|---|---|---|---|
| R1 | **La plantilla no adopta el sistema** (clima 2,1/5, edad media 48 años, 11 % de rotación) | Alta | Alto | Formación por turno dentro de cada hito; 4 champions; el sistema **no** se usa para vigilar al operario, se usa para planificar. Se comunica esto por escrito | Dirección + RRHH |
| R2 | **Se abre el alcance**: la intranet crece hasta ser un MES, como en 2019 y 2022 | Media | Alto | **Alcance cerrado**: la intranet sigue siendo una intranet. Lo que no cabe en el H1-H3, no entra. Cualquier ampliación se tramita como proyecto nuevo | PMO |
| R3 | Los **CNC de 5 ejes no exponen datos** (protocolos propietarios) | Alta | Medio | Compra de **pasarelas industriales** (*gateway*) que traduce el protocolo a OPC-UA. Presupuesto de contingencia del 12 % | Responsable de OT |
| R4 | **No hay perfil de datos** en plantilla | Alta | Alto | Contratar 1 analista de datos en el mes 1; formación cruzada de 2 técnicos de mantenimiento | Dirección |
| R5 | **El histórico de fallos no se digitaliza a tiempo** y el predictivo (H6) no tiene datos | Media | Alto | H1 y H4 exigen **registrar** desde el mes 2; el predictivo solo arranca cuando hay 6 meses de histórico | PMO |
| R6 | **Presupuesto**: el plan pide una inversión alta para una empresa de 118 personas | Media | Alto | **Inversión por fases con revisión en cada hito**: si el H4 no cumple el 98 % de captura, el H5 no se contrata. Cada fase tiene su propia decisión de inversión | Comité de dirección |
| R7 | El competidor con gemelo digital **gana un cliente Tier-1** | Media | Muy alto | Los objetivos O4 y O5 son la **defensa**: sin trazabilidad no se puede factar a esos clientes | Dirección |
| R8 | **La validación en servidor rompe la intranet** y el personal vuelve al papel | Media | Alto | **Despliegue en modo sombra**: primero se valida en paralelo sin rechazar nada, se registra el error y se avisa; sólo cuando la tasa de rechazo es razonable se pasa a rechazar | Dev fullstack |
| R9 | **La red de planta estrangula la aplicación** y el H2 no se nota | Media | Medio | El H2 se mide en la **red real de planta**, no en un laboratorio. La priorización de tráfico (QoS) se escala a IT con el H2 como evidencia | IT + dev frontend |

!!! tip "El riesgo que vale la pena"

    **R2 y R7 no son riesgos técnicos**: son riesgos de estrategia. Son los que pueden hacer
    fracasar el plan, y por eso tienen responsable de dirección y no de sistemas. «Que el
    proveedor no entregue a tiempo» es un riesgo de manual; «que volvamos a comprar software
    sin datos debajo» es el riesgo real de esta empresa.

    Y **R8 es el riesgo más interesante de todos**, porque es el que tiene que ver el propio
    equipo: un plan que valida en servidor y rompe la herramienta el primer día es un plan que
    pierde la poca confianza que la plantilla. La mitigación no es técnica, es de despliegue.

---



# FASE 3 · Ejecución y gestión del cambio

## 3.1 Modelo de implantación

| Fase | Contenido | Duración | Criterio de salida |
|---|---|---|---|
| **Pilotaje** | I1 (validación) e I2 (peso) en **una línea y un turno**, con 12 operarios | Meses 1-4 | Tasa de rechazo por validación < 2 %; LCP ≤ 2,0 s en la red de planta |
| **Despliegue** | I2 e I3 en toda la intranet, e I4 en la línea 1 | Meses 5-10 | 98 % de captura; una consulta por parte de trabajo |
| **Escalado** | I5, I6, I7 e inicio de planta 2 | Meses 11-18 | Trazabilidad al 100 %; alertas predictivas operativas |

!!! tip "Dónde se aprende"

    El piloto de los meses 1-4 es la fase más barata de equivocarse, y tiene **dos aprendizajes
    distintos** que no se pueden obtener de otra forma:

    1. **De la validación (R8):** si el servidor rechaza el 15 % de las partes de trabajo, el
       esquema está mal y hay que relajarlo. Ese dato **sólo** se obtiene con operarios reales
       escribiendo partes reales.
    2. **Del rendimiento (R9):** si el LCP baja de 4,4 s a 2,0 s en el laboratorio del equipo pero
       en la red de planta sigue en 3,8 s, el problema no era la aplicación sino la red. Ese
       dato **sólo** se obtiene midiendo en la red de planta.

## 3.2 Gestión del cambio

| Palanca | Aplicación concreta en este plan |
|---|---|
| **Comunicación** | Comunicación **en el turno**, no por correo: 10 min en el relevo de turno en cada hito. Mensaje: *el sistema sirve para planificar mejor, no para controlar al operario* |
| **Formación** | 2 h por turno en H1 (qué cambia al firmar una parte), 2 h por turno en H2 (la nueva interfaz), 8 h para los 4 técnicos en H4 (lectura de sensores), manual de 4 páginas en el Pocket de cada operario |
| **Incentivos** | El OEE de la línea pasa a formar parte de la **concertación del turno**: el equipo que mejora el OEE participa en el reparto de productividad. Sin esto, el dato se ve como el KPI de la empresa sobre el operario |
| **Champions** | 4 champions de turno (uno por turno), con **tiempo asignado**: 2 h/semana fuera de su carga de producción |
| **Atención a la resistencia** | Entrevistas individuales antes de H1 con los 12 operarios del piloto. Motivos previstos: pérdida de control, carga extra, miedo al seguimiento. Se responde con formación, con el compromiso escrito de no usarlo para evaluar personas y con el ciclo de incentivos |

!!! warning "La resistencia casi siempre es legítima"

    El dato de clima digital (2,1/5) dice que esta plantilla **ya tiene motivos para desconfiar**.
    Un plan que llega con un software nuevo y un plan de cumplimiento es un plan que va a
    funcionar contra ellos. La respuesta aquí no es comunicar más, es **cambiar el sistema para que
    les aporten**: incentivos por turno, planificación real y la trazabilidad que les evita
    reconstrucciones de 3 semanas de historial.

!!! note "El punto de fricción inevitable: el doble registro"

    Durante el piloto, la línea 1 **seguirá rellenando la hoja de producción en papel** junto al
    sistema digital. El doble registro es una fuente de discrepancia entre datos y una fuente de
    resistencia. Se asume de forma explícita, con fecha de fin (mes 5) y con el criterio de que
    **el sistema digital es el que vale**: si las cifras no coinciden, manda el digital.

    Y hay un segundo doble registro que sólo aparece en este plan: durante el H1, la validación
    se aplica **en modo sombra**, es decir, **se registra el error pero no se rechaza nada**. El
    operario no se entera hasta que la tasa de rechazo es razonable.

## 3.3 Metodología de trabajo

| Tipo de iniciativa | Metodología | Motivo |
|---|---|---|
| H1-H3 (validación, peso, consultas) | **Scrum** en *sprints* de 2 semanas | Iteración rápida y ajuste con los operarios en cada entrega |
| H4 (*gateway* y captura) | **Scrum**, con entregas integra **semanales** | Dependencia técnica con OT, pero el *subscriptor* es desarrollo |
| H5 (integración con el ERP) | **Incrementos con entrega cada 4 semanas** | Una integración no se entrega entera: se entrega por endpoint |
| H6 (gemelo digital) | **Kanban + experimentación** | Incertidumbre alta: se prueban modelos y se miden |
| H7 (trazabilidad y calidad) | **Gestión de proyecto clásica** (fases) | Requisitos estables y normativa a cumplir |

!!! note "Ágil no es improvisar"

    La agilidad exige **más** disciplina, no menos: Definition of Done, ceremonias, retrospectivas,
    y un *backlog* visible para la plantilla. Sin eso, «ágil» es sólo una forma de dejar cosas sin
    terminar.

---

# FASE 4 · Medición y mejora continua

## 4.1 Indicadores

| # | Indicador | Objetivo | Línea base | Meta | Método de medición | Frecuencia |
|---|---|---|---|---|---|---|
| 1 | **% de endpoints de escritura con validación en servidor y auditoría** | O1 | 0 % | 100 % | Revisión de código de los 4 endpoints + prueba de escritura con datos inválidos | Quincenal |
| 2 | **LCP de la parte de trabajo** (móvil, red de planta) | O2 | 4,4 s | ≤ 2,0 s | Lighthouse 12.4, Chrome 130, perfil *Mobile*, throttling de red de planta (3G), 5 ejecuciones, mediana. Se mide **desde la red de fábrica**, no desde la oficina | Semanal |
| 3 | **Consultas a PostgreSQL por parte de trabajo** | O3 | 27 | ≤ 8 | Registro de consultas (`pg_stat_statements`) sobre una semana de producción | Mensual |
| 4 | **% de paro registrado** | O4 | 66 % (1.386 de 2.100 h) | ≥ 98 % | Eventos de paro con duración > 30 s recibidos por el *subscriptor* MQTT, contrastados con el parte de turno | Semanal |
| 5 | **% de lotes con trazabilidad completa** | O5 | 0 % | 100 % | Auditoría mensual de 30 lotes sobre la aplicación: máquina, operario, parámetros de proceso y motivo de rechazo presentes en los 4 campos | Mensual |
| 6 | **No conformidades mayores IATF 16949** | O5 | 3 | 0 | Informe de la auditoría externa del organismo de certificación | Semestral |
| 7 | **Cobertura de tests** del producto digital | transversal | 12 % | ≥ 60 % | `nyc report` sobre la suite, en la integración continua | Quincenal |
| 8 | **Horas de formación por persona de planta** | transversal | 0 h en 3 años | ≥ 12 h | Registro de formación | Trimestral |
| 9 | **% de adopción: operarios que firman la parte en menos de 60 s** | transversal | 0 % (no existe) | ≥ 90 % | Registro de eventos en la aplicación | Mensual |

!!! info "Por qué hay nueve indicadores para cinco objetivos"

    Los indicadores 7, 8 y 9 son **transversales**, y no son decorativos: el 9 es el que
    **anticipa el fracaso**. Un proyecto con el 60 % de adopción real está a punto de fracasar
    aunque los indicadores técnicos cuadren. Sin el 9, el plan se entera del problema cuando ya
    no tiene arreglo.

    Y el 7 es particular de DAW: **la cobertura de tests es el indicador que avisa de que el
    H1, que toca la validación, no va a romper nada**. Sin él, el equipo se entera de que el
    código estaba mal cuando el operario ya ha perdido el turno.

!!! warning "Cada indicador tiene su línea base medida"

    Los nueve tienen línea base **con método**, los nueve se pueden recalcular con la misma
    herramienta con la que se midieron al inicio, y **cada uno está asociado a un objetivo**. El
    indicador 2 es el que más se vigila, y con una condición: **se mide siempre en la red de
    planta**. Un LCP de 1,8 s medido desde la oficina es un dato que no sirve para decidir nada.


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

    Fíjate además en el reparto: **el 99 % del ahorro viene de un solo objetivo** (O4). Los
    otros dos aportan unos 6.400 € al año. Es un plan muy asimétrico, y eso hay que decirlo:
    **si H6 falla, el plan no ha valido el dinero**, aunque haya mejorado la trazabilidad, que
    es su otro valor.

!!! tip "Por qué el compromiso del año 1 es mucho menor"

    Por eso el plan **no compromete** el ahorro del downtime en el primer año: el compromiso del
    año 1 es de **6.446 €** (retrabajos + lead time), que depende de los hitos más ciertos.
    La cifra de 948.946 € es el **potencial a pleno rendimiento**, alcanzable en el año 3,
    cuando el gemelo digital ya esté en operación y con histórico.

**De riesgo evitado.** Este es el beneficio que **no aparece en la cuenta de arriba** y que, en el
perfil de DAW, es probablemente el más importante: **evitar que se falsifique una parte de
trabajo**.

El valor de una línea de datos no está en lo que cuesta, sino en lo que **evita que pase**. Si
una pieza defectuosa sale de la planta con una parte de trabajo falsificada, la trazabilidad
deja de servir para nada: la auditoría deja de poder reconstruir el lote, y las 3 no conformidades
mayores dejan de ser un problema de mejora continua para pasar a ser un problema de **credibilidad
ante el cliente**. Ese daño no tiene una cifra limpia, y precisamente por eso no se puede meter
en la tabla de arriba sin falsearla. Se dice en texto, y con nombre.

**De cumplimiento.** Con O4 y O5 se cierra la exposición de la certificación IATF 16949. Con la
certificación en riesgo, el riesgo no es una multa: es **el 62 % de la facturación** de
automoción en juego.

**De personas.** El objetivo de formación (12 h) y el de adopción (90 %) son **objetivos del
plan**, no un efecto secundario. Una plantilla que usa el sistema porque le facilita el turno es
la diferencia entre un proyecto que se sostiene y uno que se apaga en el cambio de jefe de
planta.

**De sostenibilidad.** La línea de mecanizado emite ~1,9 t CO₂e/año. Reducir un 31 % el downtime
no planificado y un 27 % los retrabajos reduce la energía asociada a la producción defectuosa y
el consumo de material rehecho. La intranet, además, pasa de 3,4 MB a 1,8 MB por página, lo que
reduce la energía de la entrega de contenido en la red de planta. Es un efecto secundario **no
incluido como objetivo**, y no se presenta como tal.

### Riesgos y oportunidades

| Tipo | Riesgo u oportunidad |
|---|---|
| **Riesgo** | La resistencia de la plantilla (R1) se manifiesta en el H1: el operario no firma la parte si el sistema le devuelve errores. **Mitigación**: despliegue en **modo sombra**, con el registro del error y sin rechazo, hasta que la tasa de rechazo sea razonable |
| **Riesgo** | El H2 se mide desde la oficina y da bien, pero en la red de planta sigue igual (R9). **Mitigación**: el LCP se mide **siempre desde la red de fábrica**, y si no mejora, el problema es de red: se escala a IT con el dato como evidencia |
| **Riesgo** | El H1 rompe la intranet y el personal vuelve al papel. **Mitigación**: modo sombra + formación de 2 h por turno antes de activar el rechazo |
| **Riesgo** | Un cliente Tier-1 exige el gemelo digital **antes** de que el plan lo tenga. **Mitigación**: comunicar en la hoja de ruta a los 3 clientes principales el H6 (mes 12-15) y, en el peor caso, comunicar el **estado real** de la planta, que ya es mejor que el de 2019 |
| **Oportunidad** | La trazabilidad completa permite **vender la capacidad instalada** con SLA (el frente que queda fuera), que es la vía natural de diversificación de un proveedor Tier-2 |
| **Oportunidad** | El registro de calidad por máquina y por turno **localiza el problema real** de los 3.800 retrabajos: si el 40 % se concentra en una máquina o en un proveedor, el ahorro es directo y no requiere proyecto |
| **Oportunidad** | Digitalizar el proceso es el argumento comercial para acceder a **clientes de energía solar**, cuyo perfil de compra (plazo, flexibilidad, datos) se ajusta mejor al modelo digital que al del cliente de automoción |

---


## Criterios que guían estas decisiones

| Qué hace que la decisión sea sólida | Qué la haría frágil |
|---|---|
| **La coherencia interna:** la ficha dice 118 personas, 34 máquinas y 3 personas de desarrollo; todo lo demás debe cuadrar | Copiar este ejemplo: los datos son de otra empresa |
| **Las cuentas a la vista:** «(2.100 − 1.450) × 1.450 = 942.500 €» es una demostración; «reduciremos el downtime» es una afirmación | Presentar el ahorro del gemelo digital como comprometido en el año 1 |
| **El orden de las dependencias:** sensorizar antes de digitalizar | Empezar por el MES, como en 2019 y 2022 |
| **Que los objetivos sean del perfil que los ejecuta:** los cinco son decidibles por el equipo de DAW | Meter la segmentación de red como objetivo del equipo de desarrollo |
| **El límite del alcance:** la intranet sigue siendo una intranet, 1 línea, 1 producto, 0 parametrizaciones por cliente | Convertir la intranet en un MES «generalista», con un presupuesto de 1,6 M€ |
| **La honestidad sobre la incertidumbre:** el hito de mayor riesgo es el que más se aporta al año 1 | Meter los 3 hitos de mayor incertidumbre en el primer semestre |
| **El bloque de personas como objetivo, no como coste:** formación y adopción tienen línea base y meta | Dar por hecho que la plantilla adoptará la herramienta |
| **Un plan modesto:** 5 objetivos en 18 meses para una empresa de 118 personas | 14 hitos en 9 meses |
| **Medir en el entorno real:** el LCP se mide en la red de planta, no en la oficina | Validar el rendimiento en un laboratorio y declarar el objetivo cumplido |

!!! question "Sobre el número de objetivos"

    Aquí se usan **cinco**, y salen de los cinco problemas del caso. La alternativa sería
    **fusionar O2 y O3** en un único objetivo («que la aplicación sea rápida y eficiente») y dejar
    un solo indicador, aceptando que el LCP y el número de consultas dejan de tener meta propia.
    Lo que no es negociable es que **cada objetivo tenga su indicador y que los indicadores midan
    cosas distintas**.

!!! abstract "Lo que este plan NO es"

    Este plan **no** es un plan de implantación de un MES, ni un plan de compra de sensores, ni un
    plan de segmentación de la red de fábrica. Es un plan de **mejora del producto digital** que la
    empresa ya tiene, y que es la única pieza del sistema que el equipo de desarrollo puede
    cambiar por sí mismo.

    Esa es la diferencia con 2019 y con 2022: entonces se compró software para una planta que no
    estaba conectada. Ahora se mejora la aplicación de una planta que ya se está conectando.

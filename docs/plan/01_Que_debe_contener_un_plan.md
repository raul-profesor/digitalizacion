---
title: "El plan de transformación digital"
description: "Qué es un plan de transformación digital, por qué se hace y cómo debe construirse paso a paso, aplicado al perfil de Desarrollo de Aplicaciones Web: diagnóstico, objetivos, prioridades, hoja de ruta, ejecución y medición."
icon: material/clipboard-text-outline
---

# El plan de transformación digital

**Módulo:** Digitalización aplicada al sistema producto · Desarrollo de Aplicaciones Web (DAW)

!!! abstract "El encuadre: de dónde viene este material"

    El procedimiento de un plan de transformación digital es **universal**: lo aplica una
    siderurgia, un hospital o un retailer. Lo que **no** es universal es **dónde está la
    palanca**.

    Este material está escrito para el **perfil de DAW**, y por eso en cada fase se indica **qué
    decide el equipo de desarrollo** y qué es, en cada caso, **decisión de otro perfil**.
    La regla es simple: **el plan se sostiene sobre el software que escribes**, y no sobre
    el datacenter que alquila tu proveedor.

    | Palanca | Qué decide el equipo de DAW | Qué decide otro perfil |
    |---|---|---|
    | **Producto digital** | Qué datos se capturan, dónde, cómo se validan y cómo se consultan | — |
    | **Conectividad con la OT** | Qué gateways y protocolos se integra (OPC-UA, MQTT, REST) | Diseño de la red y la seguridad (ASIR) |
    | **Sistema de gestión** | Qué expone el ERP y cómo se consume (API, integraciones) | El proyecto de ERP (ASIR) |
    | **Datos** | Modelo de datos, calidad y validación de la entrada | Gobierno del dato (dirección) |
    | **Personas** | La formación y la experiencia de uso de las herramientas | Dirección y RRHH |

!!! info "Materiales de este bloque"

    | Documento | Qué contiene |
    |---|---|
    | [Este documento](01_Que_debe_contener_un_plan.md) | La explicación teórica: qué es un plan, por qué y cómo se hace |
    | [Caso de referencia](02_Caso_GrupoFerreyo.md) | Grupo Ferreyo SL: la situación de partida sobre la que decidir |
    | [Procedimiento aplicado](03_Ejemplo_Plan_Transformacion_Digital.md) | El mismo procedimiento resuelto sobre ese caso |
    | [Test en formato GIFT](04_Test_Plan_Transformacion_Digital.gift) | 50 preguntas: 20 sobre las motivaciones del plan y 30 sobre esta explicación teórica |

## 1. Qué es un plan de transformación digital

Es un **documento estratégico de dirección** que fija **qué va a cambiar** en la organización
mediante tecnología, **por qué**, **en qué orden**, **con qué recursos** y **cómo se comprueba que
ha funcionado**.

!!! abstract "La diferencia entre un plan y un proyecto tecnológico"

    Un proyecto tecnológico es **una herramienta**: un ERP, un MES, un gemelo digital, un lago de
    datos. Un plan de transformación digital es **el mapa completo**: qué procesos se rediseñan,
    qué datos se generan, qué personas cambian su forma de trabajar, qué se deja fuera y en qué
    plazos. El ERP es una línea del plan; el plan es el documento.

!!! warning "El error que más caro sale"

    Confundir **digitalización** con **transformación digital**. Digitalizar es aplicar
    herramientas digitales a una tarea: poner un CRM, escanear albaranes, montar una web.
    Transformar es cambiar el **modelo de operación** de la empresa y, con él, su estructura, sus
    procesos y su cultura. Se puede digitalizar al 100 % una empresa y seguir exactamente igual.

| Concepto | Qué cambia | Escala temporal |
|---|---|---|
| **Digitalización** | La herramienta | Semanas o meses |
| **Transformación digital** | El modelo de negocio y la forma de trabajar | Años |

!!! note "De quién es el plan"

    El plan **no es un documento de TI**. El departamento tecnológico es un *proveedor* del plan,
    no su dueño. Si lo escribe el departamento de sistemas y no lo firma la dirección, es una lista
    de compras; en ese caso no es un plan de transformación digital.

---

## 2. Por qué se hace un plan de transformación digital

### 2.1 Las motivaciones

Las razones que empujan a una organización a la transformación digital son varias, y **no todas tienen
la misma fuerza**. Un buen plan sabe decir cuál es la dominante, porque de ella dependen la
priorización y el presupuesto.

| # | Motivación | Qué la provoca | Qué exige el plan |
|---|---|---|---|
| 1 | **Supervivencia ante un competidor digital** | Un *startup* o un gigante internacional entra en el sector con una propuesta digital | Replantear el modelo de negocio, no sólo el producto |
| 2 | **Presión competitiva y de costes** | El margen se estrecha; la competencia de precio es insostenible | Automatizar procesos, automatizar tareas repetitivas |
| 3 | **Expectativas del cliente** | El cliente ya compara con la mejor experiencia digital que conoce, sea del sector o no | Rediseñar el proceso de relación con el cliente (customer journey) |
| 4 | **Acceso a nuevos mercados** | La empresa puede vender más allá de su zona o sector gracias a lo digital | Canales digitales, logística, cumplimiento normativo |
| 5 | **Eficiencia y productividad** | Se quiere hacer más con los mismos recursos o reducir el coste de operación | Automatización de tareas, integración de sistemas, analítica |
| 6 | **Cumplimiento normativo y trazabilidad** | Exigen registro digital de procesos (calidad, seguridad alimentaria, medio ambiente) | Sensores, registros digitales, auditoría y gestión documental |
| 7 | **Sostenibilidad y eficiencia energética** | Coste de la energía, descarbonización, requisitos de cliente | Instrumentación, medición del consumo, eficiencia |
| 8 | **Atracción y retención de talento** | Es difícil contratar y retener sin herramientas modernas | Cultura digital, formación, autonomía en el trabajo |
| 9 | **Continuidad del negocio** | Legacy que no se puede mantener, sistemas que no soportan el negocio | Migración de sistemas, riesgo técnico controlado |
| 10 | **Innovación y nuevos productos** | La empresa quiere crear productos que antes no existían | Modelo de negocio, THD, proyectos experimentales |

!!! tip "La pregunta que ordena las motivaciones"

    Ante dos motivaciones que tiran en direcciones distintas, hay que decidir **cuál manda**.
    La pregunta que resuelve casi todos los casos es: **¿el plan tiene que reducir costes
    (motivación 2 y 5) o tiene que abrir mercado (motivaciones 3, 4 y 10)?** Son dos lógicas
    distintas de priorización: la primera premia el impacto a corto plazo; la segunda, la
    apuesta estratégica.

!!! warning "La motivación que no puede ser la única"

    «Queremos modernizarnos» no es una motivación: no indica contra qué competimos, con qué métrica
    se gana, ni qué se hace primero. Una motivación de transformación digital **nombra un dolor
    concreto y un indicador**. «Reducir el OEE de la línea 3 del 61 % al 75 %» sí.

### 2.2 Por qué no improvisar

Una transformación digital **sin plan** produce el conjunto de fracasos que la literatura describe
con las mismas siete causas:

1. Se **compra tecnología sin problema de negocio** detrás.
2. Los proyectos **no se priorizan**, y todos compiten por el mismo presupuesto.
3. **No hay líneas base**, así que nadie puede demostrar el beneficio.
4. Los **pilotos no escalan**: quedan en un limbo de «prueba que ya no se usa».
5. **La resistencia al cambio** se gestiona tarde, cuando ya es un conflicto.
6. El **coste total** (licencias, integración, formación, mantenimiento) no estaba previsto.
7. Nadie sabe, tres años después, **si la transformación ha funcionado**.

!!! abstract "El argumento económico"

    Un plan no elimina el riesgo: **lo hace explícito y lo pone en su sitio**. Un plan permite
    pedir 300.000 € sabiendo explicar para qué, en qué plazo y con qué retorno, en lugar de
    descubrir tres años después que la herramienta no se usaba.

---

## 3. Cómo se realiza un plan de transformación digital

El plan se construye en **cuatro fases** que siguen el orden de la decisión: primero se entiende
el estado actual y se decide **qué** se quiere conseguir; después se decide **en qué orden**; luego
se ejecuta; y por último se comprueba y se corrige.

| Fase | Pregunta que responde | Qué tiene que aportar |
|---|---|---|
| **1 · Diagnóstico y definición de la visión** | ¿Dónde estamos y a dónde queremos ir? | Punto de partida con datos, DAFO, mapa de procesos, madurez digital, visión a 3-5 años y objetivos medibles |
| **2 · Priorización y diseño de la hoja de ruta** | ¿Qué hacemos y en qué orden? | Iniciativas priorizadas por impacto/esfuerzo, hoja de ruta por plazos, recursos, responsables, gobernanza y riesgos |
| **3 · Ejecución y gestión del cambio** | ¿Cómo lo implantamos? | Plan de despliegue por fases, formación, comunicación, gestión de resistencias, proveedores, indicadores de avance |
| **4 · Medición y mejora continua** | ¿Funcionó? | Cuadro de mando con KPIs y línea base, revisión periódica (PDCA), ajuste del plan |

!!! warning "El error de orden más común"

    Empezar por la fase 2. Escribir el objetivo («vamos a implantar un ERP») antes de haber
    hecho el diagnóstico lleva a proyectos que no encajan con el proceso real. **La fase 1
    sostiene a todas las demás**: sin saber cómo se trabaja hoy, no se puede rediseñar nada, ni
    priorizar con criterio, ni medir la mejora.

---

## 4. Fase 1 · Diagnóstico y definición de la visión

### 4.1 Diagnóstico inicial

La decisión aquí es **dónde estamos realmente**, no dónde cree la dirección que estamos. Un
diagnóstico de transformación digital tiene cuatro piezas.

#### a) Inventario de sistemas (IT y OT)

Qué hay instalado, quién lo mantiene y **cómo hablan entre sí**. La pregunta clave no es «qué
software tenemos» sino **si la información fluye**.

| Pregunta | Por qué importa |
|---|---|
| ¿Qué aplicaciones, máquinas, sensores y dispositivos hay? | Es la base de la foto real, no de la que recuerda la dirección |
| ¿Qué protocolos usan? (OPC-UA, Modbus, MQTT, REST, ficheros planos) | Un equipo moderno que no habla con la máquina es un museo |
| ¿Cuántos sistemas hay y cuántos se integran entre sí | El coste de integración crece con el número de sistemas |
| ¿Cuántos datos se captura y se pierde? | El dato que no se captura no se puede analizar |

#### b) Mapa de procesos

Entender **cómo se trabaja de verdad**, no cómo dice el manual. Herramientas: BPMN, diagramas de
flujo de valor (*value stream mapping*), entrevistas y observación directa en planta.

!!! tip "La prueba del diagrama de flujo de valor"

    Si el diagrama del proceso oficial y el observado en la planta no coinciden, **el oficial es
    el que está mal**. El proceso real es el que hay que digitalizar; digitalizar el proceso
    dibujado en el manual es digitalizar un error.

#### c) Análisis DAFO

El DAFO clasifica los factores en función de **su origen** (interno o externo) y **su signo**
(positivo o negativo). Se presenta como matriz de 2 × 2:

| | **Positivo** | **Negativo** |
|---|---|---|
| **Interno** | **Fortalezas** — qué se hace bien y se debe conservar | **Debilidades** — qué impide competir |
| **Externo** | **Oportunidades** — qué puede aprovechar la empresa | **Amenazas** — qué puede dañarla |

El DAFO **no es un ejercicio de formato**: su valor está en cruzar filas. *Debilidad × Oportunidad*
produce las iniciativas; *Amenaza × Debilidad* produce el riesgo principal.

#### d) Madurez digital

Los modelos de referencia (Siemens, Acatech) sitúan a la empresa en un nivel y permiten compararla
con su sector. La escala de 0 a 4 es la más usada:

| Nivel | Nombre | Descripción |
|---|---|---|
| 0 | Inicial | Procesos manuales, sin datos digitalizados, decisiones por intuición |
| 1 | Inicial digitalizado | Algunas tareas informatizadas pero aisladas, sin integración |
| 2 | Conectado | Sistemas conectados entre sí, ERP implantado, datos estructurados |
| 3 | Inteligente | Datos integrados, analítica y soporte a la decisión, dashboards |
| 4 | Transformador | IA, gemelos digitales, innovación continua, nuevos modelos de negocio |

!!! warning "Para qué sirve la madurez"

    El nivel **no es una nota**: es un **argumento de viabilidad**. Una empresa en nivel 0 no
    puede saltar a analítica predictiva; tiene que pasar por 1 y 2. Saltarse niveles es la causa
    más común de proyectos de analítica que fracasan: los datos no están donde el modelo los busca.

### 4.2 Visión y objetivos

Con el diagnóstico hecho, se establece **hacia dónde se quiere ir**.

**La visión** es una descripción del tipo de empresa digital que se quiere ser en 3 a 5 años. No
contiene fechas ni números: describe el estado final.

> **Ejemplo de visión:** «Ser una planta que opera en red y en tiempo real, donde el dato de
> producción se usa para decidir, no para registrar después.»

**Los objetivos** traducen la visión en resultados medibles. Cada objetivo debe tener línea base,
meta, plazo y responsable.

| Objetivo | KPI | Línea base | Meta | Plazo |
|---|---|---|---|---|
| Reducir el tiempo de ciclo de la línea 3 | Lead time (min) | 142 | ≤ 90 | 12 meses |
| Aumentar la disponibilidad de la línea 2 | Disponibilidad (%) | 78 | ≥ 88 | 9 meses |
| Reducir el coste de calidad | €/unidad defectuosa | 4,80 | ≤ 2,50 | 18 meses |

!!! warning "Objetivo sin línea base = objetivo no verificable"

    «Mejorar la productividad» no se puede evaluar. «Pasar de 142 a 90 minutos de lead time en la
    línea 3 antes de diciembre» sí. **Toda cifra de partida del plan debe llevar su método de
    medición**: qué herramienta, en qué condiciones, cuándo.

!!! tip "El test de la visión"

    Si la visión sirve para cualquier empresa del sector, no es la visión de esta empresa. Y si
    nadie puede decir qué habría que dejar de hacer para poder cumplirla, es una declaración de
    intenciones.

### 4.4 La palanca propia del perfil de DAW

En una planta industrial, la mayor parte de la tecnología **ya está comprada**: los CNC, el ERP,
los sensores. Lo que **no** está resuelto es la capa que conecta una cosa con otra, y esa capa
**es software**. Por eso, para el perfil de DAW, el plan no empieza por elegir tecnología: empieza
por **decidir qué datos se capturan y cómo llegan al software que escribes**.

!!! tip "La jerarquía de decisiones de un plan de DAW"

    ```
    Capturar  ➜  Integrar  ➜  Validar  ➜  Presentar  ➜  Analizar
    ```

    | Palanca | Qué decides como DAW | Herramientas del ciclo | Error típico |
    |---|---|---|---|
    | **Capturar** | Qué datos se toman de la máquina y con qué frecuencia | Sensores, gateways, OPC-UA, MQTT | Capturarlo todo: el dato que no se usa es coste |
    | **Integrar** | Cómo se conecta tu aplicación con el ERP y con la OT | APIs REST, webhooks, colas de mensajes | Duplicar el dato: dos fuentes de verdad |
    | **Validar** | Qué se acepta y qué se rechaza, y dónde | Validación en cliente y en servidor, tipos, reglas | Validar sólo en el formulario: el servidor es la frontera real |
    | **Presentar** | Cómo se ve y se usa en cada rol y dispositivo | HTML, CSS, JS, diseño responsivo, accesibilidad | Una interfaz para todos: el operario de planta y el director no son el mismo usuario |
    | **Analizar** | Qué se extrae del histórico y con qué objetivo | SQL, agregaciones, informes, API | Analítica sobre datos que nadie captura |

!!! warning "La dependencia que hunde los proyectos de DAW"

    No se puede construir una aplicación sobre un modelo de datos que nadie ha definido. El orden
    es **modelo de datos → captura → integración → interfaz**: al revés, se acaba escribiendo dos
    veces el mismo código y acabas con dos fuentes de verdad para el mismo dato.

!!! note "Qué NO es decisión de DAW"

    | Decisión | Perfil que la toma |
    |---|---|
    | Diseño de la red de planta, segmentación OT/IT, cortafuegos | ASIR / infraestructura |
    | Proveedor y licenciamiento del ERP | Dirección + ASIR |
    | Modelo de negocio, precios, contrato con el cliente | Dirección / comercial |
    | Gobierno del dato, quién puede ver qué | Dirección |
    | **Qué datos captura la aplicación y cómo los presenta** | **DAW** |

### 4.3 Alineación con la estrategia del negocio

El plan **no puede vivir al lado de la estrategia del negocio**: tiene que ser su traducción
operativa. La prueba es directa: **cada objetivo del plan debe contribuir a un objetivo
estratégico de la empresa**. Si hay un objetivo del plan que no encaja en ninguno, sobra; si hay un
objetivo estratégico sin ninguna iniciativa que lo sostenga, falta.

---

## 5. Fase 2 · Priorización y hoja de ruta

### 5.1 Priorización de iniciativas

Rara vez una empresa puede hacerlo todo a la vez. Hay que elegir, y elegir con un criterio
explícito.

#### a) Matriz impacto / esfuerzo

Eje X: esfuerzo (coste, complejidad, tiempo). Eje Y: impacto en el negocio.

| | **Esfuerzo bajo** | **Esfuerzo alto** |
|---|---|---|
| **Impacto alto** | **Quick wins** — hacer primero | **Proyectos estratégicos** — planifican recursos a largo plazo |
| **Impacto bajo** | Relleno — no invertir | Trampas — no invertir |

!!! tip "Por qué los quick wins van primero"

    No sólo por el beneficio: **por la credibilidad**. Los quick wins financian la confianza de la
    plantilla en el plan y demuestran que la transformación es real, no un eslogan. Una
    transformación que tarda 18 meses en su primera entrega visible se pierde por el camino.

#### b) Análisis de dependencias

Qué proyectos necesitan ir **antes** que otros. Reglas habituales:

- No hay analítica avanzada sin datos limpios y accesibles **antes**.
- No hay automatización de un proceso sin sensores y conectividad **antes**.
- No hay gemelo digital sin el modelo de datos del proceso **antes**.

!!! warning "La dependencia mal detectada"

    Escalar un piloto sin resolver la dependencia que lo sostenía produce el **efecto de
    escala**: 300 usuarios con un sistema que no se integra con el ERP. La dependencia hay que
    mapearla **antes** de la hoja de ruta, no cuando se rompe.

### 5.2 La hoja de ruta (roadmap)

Es la traducción temporal del plan.

| Horizonte | Periodo | Contenido característico |
|---|---|---|
| **Corto plazo** | 0-6 meses | Quick wins, formación básica, pilotajes, conectividad |
| **Medio plazo** | 6-18 meses | Implantaciones principales, integración de sistemas, escalado |
| **Largo plazo** | 1-3 años | Proyectos estratégicos, transformación cultural, nuevos modelos de negocio |

!!! warning "El horizonte vacío no es un horizonte"

    Un roadmap a 3 años con 14 hitos solo en el primer trimestre es una lista de deseos. Si la hoja
    de ruta no tiene ningún hito en el medio y en el largo plazo, no es una hoja de ruta: es una
    lista de tareas.

En cada hito se define: **recursos** (humanos, técnicos, económicos), **responsable** (por rol) y
**entregable verificable**.

### 5.3 Gobernanza

Quién decide y quién responde. La gobernanza mínima de un plan:

| Elemento | Contenido |
|---|---|
| **Comité de dirección** | Aprueba la estrategia, el presupuesto y las decisiones de escalado |
| **Oficina de transformación (PMO)** | Coordina, hace seguimiento, consolida indicadores |
| **Business owners** | Responsables del proceso y de los KPI de negocio, no del proyecto |
| **Champions** | Personas del negocio que arrastran el cambio dentro de su área |

!!! warning "El error clásico: el responsable es siempre el de sistemas"

    Si el único responsable de una iniciativa es el departamento de TI, el proyecto se convierte en un
    proyecto de TI. **El responsable de que el proceso cambie es el jefe de ese proceso.** Quien
    pidió el cambio es quien lo sostiene.

### 5.4 Riesgos

Se identifican antes de empezar, con probabilidad, impacto y mitigación. Un plan sin registro de
riesgos no es que no tenga riesgos: es que los tiene **sin gestionar**.

| Tipo de riesgo | Ejemplo | Mitigación |
|---|---|---|
| **Técnico** | El sensor no es compatible con el protocolo actual | Prueba de concepto antes de la compra |
| **Organizativo** | La resistencia al cambio bloquea la adopción | Plan de comunicación y formación desde el mes 1 |
| **De talento** | No hay perfiles de datos en la plantilla | Contratar o formar antes de iniciar el proyecto |
| **De proveedor** | Dependencia de un único proveedor | Cláusulas de salida y portabilidad de datos |
| **Financiero** | El ROI se retrasa más de lo previsto | Revisar la hoja de ruta en el primer hito |

---

## 6. Fase 3 · Ejecución y gestión del cambio

### 6.1 El ciclo de implantación

El camino desde la idea hasta la operación habitual:

```
Análisis ➜ Selección ➜ Pilotaje ➜ Despliegue ➜ Operación ➜ Mejora continua
```

| Fase | Qué se decide | Riesgo principal |
|---|---|---|
| **Análisis** | Problema, requisitos, criterios de éxito | Plantear un problema que no es el de negocio |
| **Selección** | Tecnología y proveedor (hacer o comprar) | Elegir por marketing y no por encaje |
| **Pilotaje** | Prueba en entorno reducido y controlado | Piloto que no se escala por falta de patrocinio |
| **Despliegue** | Extensión por fases | Salto a toda la empresa sin escalar la curva de aprendizaje |
| **Operación** | Mantenimiento, soporte, incidencias | El sistema nadie lo mantiene |
| **Mejora continua** | Feedback y nuevas capacidades | Sistema congelado en la versión inicial |

!!! tip "Dónde se aprende"

    El **pilotaje** es la fase donde más se aprende y más barato sale equivocarse. Un error
    detectado sobre 20 usuarios cuesta días; el mismo error detectado tras el despliegue a 400
    cuesta meses y presupuesto.

### 6.2 Gestión del cambio

La parte que más se subestima, porque no se ve en la factura. Un plan sin gestión del cambio
produce un sistema que funciona y no se usa.

| Palanca | En qué consiste |
|---|---|
| **Comunicación** | Por qué, para qué, qué cambia y a quién afecta. Continua, no sólo al principio |
| **Formación** | Por rol y por nivel. Sin formación, la herramienta se abandona |
| **Incentivos** | Que el cambio tenga sentido económico para quien lo hace |
| **Champions** | Personas creíbles dentro de cada área que explican el por qué |
| **Atención a la resistencia** | Escuchar las razones reales: pérdida de control, pérdida de puesto, o carga no compensada |

!!! warning "La resistencia casi siempre es legítima"

    La resistencia no es ignorancia ni «actitud negativa». Casi siempre señala un problema real
    del plan: una carga de trabajo que no se ha compensado, una pérdida de autonomía, una
    herramienta que no encaja con el trabajo. **Atacar la resistencia sin resolver su causa es
    garantizar que se esconda**, y entonces el problema sale de forma peor.

### 6.3 Metodología de trabajo

Las metodologías ágiles (Scrum, Kanban) se ajustan bien porque permiten **iterar, adaptarse
y entregar valor en ciclos cortos**. No son un requisito: una transformación con un ERP
monolítico no se ejecuta en sprints. Pero **sí** son obligatorias en los proyectos con
incertidumbre (analítica, gemelos digitales, prototipos).

!!! note "Ágil no significa caótico"

    Lo ágil exige **más** disciplina, no menos: Definition of Done, ceremonias, retrospectivas.
    Sin disciplina, «ágil» es un sinónimo de improvisar.

---

## 7. Fase 4 · Medición y mejora continua

### 7.1 Los indicadores

Todo lo decidido en las fases anteriores tiene que ser **comprobable**. Un indicador necesita
cuatro campos:

| Campo | Ejemplo |
|---|---|
| Nombre | Lead time de la línea 3 |
| Línea base | 142 min (medido con los datos de producción de Q3, mediana) |
| Meta | ≤ 90 min |
| Método de medición | Sistema MES, minutos entre entrada y salida de pieza |

!!! warning "La coherencia entre fases es el criterio más caro de incumplir"

    Si un objetivo no tiene un indicador asociado, o si un indicador mide algo que ningún objetivo
    persigue, el plan tiene un agujero. **Cada objetivo debe poder rastrearse hasta una cifra
    medible**, y cada cifra debe poder rastrearse hasta un objetivo.

### 7.2 El cuadro de mando

Un cuadro de mando de plan de transformación combina **cuatro bloques**. Es habitual olvidar el
cuarto, y es el que más valor da:

| Bloque | Pregunta | Ejemplo de indicador | Palanca DAW típica |
|---|---|---|---|
| **Negocio** | ¿Estamos ganando? | OEE, lead time, coste por unidad, NPS, conversión | — |
| **Proceso digital** | ¿Lo estamos haciendo bien? | % de procesos digitalizados, cobertura de sensores, tasa de adopción | Cobertura de captura, % de datos validados |
| **Tecnología** | ¿Está el sistema sano? | Disponibilidad, % de integración, deuda técnica, incidencias | Tasa de error de las APIs, tiempo de respuesta, cobertura de tests |
| **Personas** | ¿Lo está adoptando la gente? | % de usuarios activos, horas de formación, tasa de rotación de clave | Adopción por rol, uso de la PWA |

!!! tip "Por qué el bloque de personas va en el cuadro de mando"

    El bloque de personas es **el que anticipa el fracaso**. Un proyecto con el 40 % de adopción
    real está a punto de fracasar aunque el bloque de tecnología luzca perfecto. Medir la adopción
    pronto permite corregir antes de que sea irreversible.

### 7.3 El ciclo PDCA

La revisión del plan no es un informe anual: es un ciclo.

```
Plan ➜ Do ➜ Check ➜ Act ➜ (y vuelta a empezar)
```

- **Plan**: los objetivos y la hoja de ruta revisados con los datos del trimestre.
- **Do**: la ejecución del trimestre.
- **Check**: comparación entre lo previsto y lo real, con la causa de la desviación.
- **Act**: se corrige la hoja de ruta y se decide si hay que **cambiar el plan**, no solo la
  ejecución.

!!! warning "Un plan de transformación que no se revisa es un documento muerto"

    Las prioridades cambian: aparece un competidor, se cae una inversión, cambia la dirección.
    Un plan sin revisión trimestral es un plan que se ejecuta a medias y que nadie sabe por qué.

### 7.4 La línea base, siempre

!!! abstract "El requisito que más se incumple"

    **Todo indicador necesita su línea base medida antes de empezar.** Sin ella, cualquier
    resultado posterior es discutible: ¿ha mejorado la planta, o ha mejorado el trimestre? La
    línea base con su método es lo que convierte una impresión en un indicador defendible.

---

## 8. Errores que invalidan un plan

| # | Error | Cómo evitarlo |
|---|---|---|
| 1 | Empezar por la fase 2 (la solución) | Diagnostica antes de proponer |
| 2 | Empezar por la tecnología | Define primero el problema de negocio |
| 3 | Objetivo sin línea base | Mide antes de cambiar nada |
| 4 | Objetivos sin plazo | Todo objetivo SMART tiene fecha |
| 5 | Nueve iniciativas sin priorizar | Matriz impacto/esfuerzo y horizonte temporal |
| 6 | Saltarse niveles de madurez | Resolver datos y conectividad antes de analítica |
| 7 | Ignorar las dependencias | Mapa de dependencias antes de la hoja de ruta |
| 8 | Plan desproporcionado al tamaño | Una empresa de 20 personas no implanta un datacenter |
| 9 | Sin gestión del cambio | Comunicación y formación desde el mes 1 |
| 10 | Sin revisión periódica | Ciclo PDCA trimestral |
| 11 | El plan es un documento de TI | La dirección lo firma y lo gobierna |
| 12 | Sin registro de riesgos | Identifícalos y mitígalos antes de empezar |

### Y los errores propios del ciclo de DAW

| Error | Por qué resta puntos |
|---|---|
| **Proponer acciones que no puede hacer un desarrollador web** | «Migrar a un datacenter propio» o «renovar el ERP» no son acciones de DAW: son de ASIR o de dirección |
| **Confundir el software con la infraestructura** | El ERP y el servidor son del proveedor de sistemas; el 90 % de lo que decides está en el código |
| **Medir sólo lo que da el proveedor** | El hosting y el ERP los mide otro. Tu plan tiene que medir lo tuyo: cobertura de captura, validación, integración |
| **Escribir el plan como si fuera de «administración de sistemas»** | Hablar de RAID, DNS o Active Directory es el perfil de ASIR, no el tuyo |
| **Dar por hecho que el dato existirá** | Si nadie define qué se captura y cómo se valida, la aplicación se queda sin insumo |

---

## 9. Resumen del procedimiento

1. **Diagnostica antes de proponer.** Inventario IT/OT, mapa de procesos real, DAFO y madurez
   digital: con datos, no con recuerdos. Y recuerda que **tu palanca es el software**: antes de
   decidir qué tecnología se compra, decide qué datos se capturan y cómo llegan a tu aplicación.
2. **Define la visión y los objetivos.** Visión a 3-5 años y objetivos medibles con línea base,
   meta y plazo, alineados con la estrategia del negocio.
3. **Prioriza con criterio.** Matriz impacto/esfuerzo, mapa de dependencias, quick wins primero.
4. **Escribe la hoja de ruta.** Horizontes de 0-6, 6-18 y 1-3 años, con recursos, responsables y
   entregables verificables. Añade gobernanza y riesgos.
5. **Ejecuta y gestiona el cambio.** Pilotaje antes de despliegue, comunicación y formación
   continuas, atención a las resistencias.
6. **Mide y corrige.** Cuadro de mando de cuatro bloques, revisión PDCA trimestral, línea base
   medida de antemano.

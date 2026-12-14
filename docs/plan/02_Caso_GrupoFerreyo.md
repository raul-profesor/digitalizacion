---
title: "Caso de referencia · Grupo Ferreyo SL"
description: "Empresa industrial ficticia pero verosímil, con los datos de partida medidos sobre los que se decide qué hacer en el plan de transformación digital."
icon: material/factory
---

# Caso de referencia · Grupo Ferreyo SL

!!! abstract "Para qué sirve este caso"

    Es la **situación de partida** sobre la que se aplica el
    [procedimiento](01_Que_debe_contener_un_plan.md). Aquí están los datos; las decisiones se
    toman en el [plan aplicado](03_Ejemplo_Plan_Transformacion_Digital.md).

    **Grupo Ferreyo SL es una empresa ficticia**, pero sus datos están medidos y son coherentes
    entre sí: sirven para ver cómo se razona un plan, no para ejercicios.

---

## 1. La empresa

**Grupo Ferreyo SL** es un **grupo industrial** especializado en la fabricación de componentes
metálicos para el sector delutz automoción y energies renewable. Fundada en 1998 en Vila-real
(Castellón), tiene dos plantas y un centro de distribución.

| Campo | Dato |
|---|---|
| **Sector** | Fabricación de componentes metálicos (automoción y energía solar) |
| **Sede** | Vila-real (España) |
| **Plantilla** | 118 personas: 96 en planta (4 turnos), 11 en calidad, 6 en mantenimiento, 5 en administración y ventas |
| **Instalaciones** | Planta 1 (Vila-real): Mecanizado y tratamiento superficial. Planta 2 (Onda): Estampación y soldadura. Centro de distribución (Vila-real) |
| **Instalaciones productivas** | 34 máquinas: 12 centros de mecanizado CNC, 6 prensas, 4 líneas de soldadura robotizada, 4 cabinas de tratamiento superficial, 8 líneas de montaje, 1 línea de acabado |
| **Machines críticas** | 5 centros CNC de 5 ejes, 1 línea de soldadura robotizada (ABB IRB 6700), 1 cabina de tratamiento térmico (horno de 1.200 °C) |
| **Sistemas de gestión** | ERP (Sage X3) para finanzas, compras y ventas. SQE de calidad propio en Access. Hojas de cálculo Excel para OEE y producción. No hay MES |
| **OT / sensores** | Los 5 CNC de 5 ejes y la línea de soldadura robotizada **saben fabricar**, pero **no comunican**: cada uno tiene su propio panel. Ninguna máquina emite datos a un sistema central |
| **Mantenimiento** | Preventive correctivo y preventivo, gestionado en Excel. **No hay histórico de fallos**: se conserva la última hoja de reparación |
| **Calidad** | **3.800 retrabajos al año** por piezas fuera de tolerancia. No hay trazabilidad por lote |
| **Trazabilidad** | Cada lote lleva una papeleta física. El tiempo de búsqueda del histórico de un lote es de **~20 min** |
| **Proveedor de datos** | Se han contratado dos intentos anteriores de proyecto MES (2019 y 2022), **ambos abortados** por costes y falta de integración con la planta real |
| **Clientes principales** | 3 clientes de automoción (el 62 % de la facturación) con requisitos de trazabilidad ISO 9001 e IATF 16949; 2 clientes de energía solar (el 24 %) |

### Contexto sectorial

El sector del componente metálico para automoción vive bajo una **presión de coste extrema**: los
clientes envían cada año su *quotation* con reducciones de precio del 3-5 % anual, y los márgenes se
han reducido un 41 % en los últimos cinco años. Al mismo tiempo, la*IATF 16949* y la presión de
clientes como *Tier-1* exigen **trazabilidad completa y medición digital del proceso**.

---

## 2. Datos de partida para el plan

Estos datos están **medidos** y sirven como línea base. Cualquier propuesta del plan debe partir
de aquí, no sustituirlos.

### 2.1 Línea base de producción y calidad

| Parámetro | Valor | Cómo se ha medido |
|---|---|---|
| **OEE de la planta** | **61 %** | Cálculo estándar (disponibilidad × rendimiento × calidad) con datos de las hojas Excel de producción, media de los 12 meses anteriores |
| **Disponibilidad de la línea 1** | **78 %** | Paradas registradas en el parte de turno, media 12 meses |
| **Lead time de la línea 1** | **142 min** | Tiempos de entrada/salida de pieza en la Hoja de Producción, media 12 meses |
| **Retrabajos al año** | **3.800 piezas** (4,1 % de la producción) | Registro de Reparaciones, media 12 meses |
| **Coste de calidad** | **4,80 €/pieza defectuosa** | Coste de material, rehacer y transporte de retrabajos (Finanzas + Calidad) |
| **Downtime no planificado** | **2.100 h/año** | Registro de mantenimiento, media 12 meses |
| **Paradas NO registradas en ninguna parte** | **714 h/año** (34 % de las 2.100 h) | Estimación por contraste entre el parte de turno y el consumo eléctrico de la línea |
| **Paradas registradas** | **1.386 h/año** (66 % de las 2.100 h) | Registro de mantenimiento, media 12 meses |
| **Tiempo medio de respuesta de un mantenimiento** | **4,2 h** desde la llamada hasta el inicio de la reparación | Registro de mantenimiento, media 12 meses |
| **Consultas a BBDD de la SQE** | **No hay BBDD**: Access sobre ficheros locales | — |
| **Tiempo de búsqueda del histórico de un lote** | **~20 min** | Observación directa en el almacén, 12 búsquedas cronometradas |

### 2.2 Línea base de sistemas y datos

| Elemento | Estado | Observación |
|---|---|---|
| **ERP Sage X3** | En uso para finanzas, compras y ventas | **No recibe datos de producción**: el OEE sale de una hoja Excel |
| **SQE de calidad (Access)** | En uso | Fichero local en el PC del responsable de calidad. **Sin backup automático**: pérdida de datos ante fallo |
| **Hojas Excel de OEE y producción** | En uso | 3 hojas críticas, una por turno, **sin control de versiones** ni trazabilidad de cambios |
| **MES** | **No existe** | Dos intentos abortados (2019, 2022) |
| **Gemelo digital** | **No existe** | — |
| **Sensores en máquinas** | 6 de 34 máquinas (18 %) | Las 6 son de nueva compra y solo registran contador de piezas |
| **Conectividad OT** | Red aislada en la red de fábrica | **Ningún protocolo abierto**: los CNC no exponen datos (protocolos propietarios) |
| **Ciberseguridad** | **Sin segmentación OT/IT**: la red de fábrica y la de oficina son el mismo segmento | Auditoría interna de 2024: riesgo alto |
| **Ancho de banda de planta** | 20 Mbps, **sin QoS** | Las cámaras de calidad consumen el 40 % del ancho de banda en turno |
| **Cumplimiento de IATF 16949** | **Parcial**: trazabilidad de lote solo en papel | Auditoría externa de 2024: 3 no conformidades mayores |

### 2.3 Línea base de personas y cultura

| Parámetro | Valor | Cómo se ha medido |
|---|---|---|
| **Edad media de la plantilla de planta** | **48 años** | Registro de personal |
| **Formación digital** | **Ninguna**: 0 horas de formación en herramientas digitales en los últimos 3 años | Registro de formación |
| **Perfiles de datos / analytics** | **0 en plantilla**. 1 persona de sistemas (formada en el legacy) | Analítica de plantilla |
| **Rotación de personal de planta** | **11 % anual** | Registro de personal |
| **Encuesta de clima digital (2025)** | **2,1 / 5** en «la empresa me forma para el futuro» | 71 respuestas sobre 96 de planta (74 %) |
| **Champions identificados** | **1** (jefe de mantenimiento, Sunshine voluntaría) | — |

---

## 3. Problemas detectados por el equipo

El equipo de dirección y el jefe de mantenimiento han identificado **cinco problemas**. **No son
impresiones: están medidos y localizados.**

| # | Problema | Evidencia |
|---|---|---|
| 1 | **La producción no se mide en tiempo real.** El OEE se calcula a fin de mes, a mano, sobre una hoja Excel, y con los datos de un mes ya cerrado | El OEE real de la línea 1 es del **61 %**, pero el informe de dirección del mes anterior decía «74 %» porque no tenía en cuenta las microparadas de menos de 5 min que nadie registraba. **13 puntos de desviación** |
| 2 | **Las máquinas no hablan con la empresa.** 28 de 34 máquinas no emiten ningún dato: no se sabe qué máquina está parada, por qué, ni cuánto tiempo | Se ha medido que el **34 % del downtime** (714 h/año) corresponde a paradas no registradas en ninguna parte |
| 3 | **No hay histórico de fallos, ni mantenimiento predictivo.** El mantenimiento preventivo se programa en Excel y el histórico se tira al archivo cada año | **2.100 h/año** de downtime no planificado, con **4,2 h** de tiempo medio de respuesta. Un fallo del CNC de 5 ejes para 6 h detiene la línea completa |
| 4 | **La trazabilidad es de papel y no hay trazabilidad del proceso.** Se sabe qué lote se produjo, no **en qué máquina, con qué parámetros, por qué operario**. Los retrabajos son 3.800 al año y no se puede ver si se concentran en una máquina, un turno o un proveedor | IATF 16949 con **3 no conformidades mayores**. Auditoría de cliente: 3 semanas para reconstruir el histórico de un lote |
| 5 | **La red de fábrica no está preparada para digitalizar.** Sin segmentación OT/IT, con solo 20 Mbps y sin QoS | Auditoría de ciberseguridad de 2024 con **riesgo alto**. Con las cámaras al 40 % del ancho de banda, una conexión de datos a 10 Mbps es inviable sin repriorizar |

!!! warning "El antecedente que condiciona todo"

    Los **dos intentos anteriores de MES (2019 y 2022) se abortaron**. Los motivos están
    documentados: presupuesto de 480.000 € que se disparó al 1,6 M€ por las personalizaciones
    por cliente, y ninguna integración real con la planta porque seGuireon por **estado de la
    máquina** y no por el estado de la pieza. **Cualquier plan que no responda a por qué fallaron
    esos dos proyectos está condenado a repetirlos.**

---

## 4. Grupos de interés afectados

| Tipo | Grupo | Qué le afecta | Preocupación principal |
|---|---|---|---|
| **Interno** | Dirección (5 personas) | Coste, cumplimiento de IATF, capacidad de competir por precio | Rentabilidad y riesgo de perder certificaciones |
| **Interno** | Jefe de producción y encargados de turno (4) | Cambios en cómo se rellena el parte y se controla la línea | Que la parte de producción no desaparezca y se pueda seguir haciendo a mano |
| **Interno** | Mantenimiento (6) | Sus hojas Excel se sustituyen; su criterio deja de ser el único registro de fallos | Que el sistema no sirva para **predecir** sino solo para **registrar** |
| **Interno** | Calidad (11) | La SQE en Access se sustituye; desaparece el doble registro manual | Reducir el trabajo de inspección y ganar trazabilidad real |
| **Interno** | Personal de planta (96) | Cambio de Rutinas, posible sensación de vigilancia | **El dato de clima digital (2,1/5) y la edad media de 48 años son la principal resistencia previsible** |
| **Externo** | Clientes de automoción (62 % de facturación) | Exigen trazabilidad y capacidad de reacción a 24 h | Auditorías y penalizaciones por no conformidades |
| **Externo** | Clientes de energía solar (24 %) | Requieren capacidad de producción flexible y plazo corto | Flexibilidad ante picos de pedido |
| **Externo** | Proveedores de componentes | Sus entregas son la causa del 62 % de los retrabajos | Que se les pueda medir y mejorar como proveedor |
| **Externo** | Administración ambiental | Cumplimiento de la normativa europea de emisiones y vertidos | Evitar sanciones y ajustar la eficiencia energética |
| **Externo** | Organismo de certificación | Auditorías IATF 16949 | Evitar la suspensión de la certificación |

---

## 5. Decisiones que hay que tomar

Sobre esta situación hay **cinco frentes** por los que se puede actuar. No todos tienen el mismo
peso, y elegir bien es parte del criterio del procedimiento: un plan que intenta abordar los cinco
a la vez acaba sin foco.

| # | Ámbito | Qué decide el equipo | Palanca técnica |
|---|---|---|---|
| A | **Datos y conectividad de planta (IT/OT)** | Si conviene invertir en instrumentar las 28 máquinas sin datos y en una red preparada: sin datos reales no hay ni MES, ni mantenimiento predictivo, ni trazabilidad | Sensores y gateways, protocolos abiertos (OPC-UA, MQTT), red segmentada con QoS |
| B | **Trazabilidad y calidad** | Si el proyecto debe incluir la trazabilidad real del proceso (parámetros, operario, máquina) que exige la IATF 16949, o si se pospone y se vive con el papel | Registro de parámetros en proceso, identificación de lote automática, conexión con la SQE |
| C | **Mantenimiento predictivo** | Si merece la penaDotar a mantenimiento con histórico de fallos y modelos de predicción sobre los 5 CNC críticos, en lugar de seguir con el mantenimiento correctivo y la hoja Excel | Registro de fallos, sensores de vibración y temperatura, gemelo digital del activo crítico |
| D | **Modelo de negocio y servicios** | Si conviene ir más allá de fabricar componentes: vender la capacidad instalada del cliente (disponibilidad, calidad) como un servicio con SLA | Sensorización del producto en uso, contratos de servicio, analítica de cumplimiento |
| E | **Personas y cultura digital** | Si la formación y la gestión del cambio son un frente propio con presupuesto y calendario, o si se tratan como un coste accesorio del proyecto técnico | Formación por rol, champion interno por turno, rituales de datos |

!!! question "Las tres decisiones que condicionan el resto"

    1. **¿Cuál de los cinco frentes entra en el plan?** Los cinco son reales, pero un plan con
       cinco objetivos no es un plan: es una lista de deseos.

    2. **¿Qué partes van juntas?** Los frentes A, B y C **dependen de la misma infraestructura de
       datos**. Resolverlos juntos sale mucho más barato que tres proyectos separados que
       compran tres veces los mismos sensores.

    3. **¿Qué se deja fuera y por qué?** Un plan que no dice qué deja fuera no ha decidido nada.

---

## 6. Datos de referencia para el cálculo

Para que los cálculos del plan sean reproducibles, se usan estas constantes:

| Dato | Valor | Fuente |
|---|---|---|
| Coste de una hora de parada no planificada de línea | **1.450 €** | Finanzas (margen de contribución medio por hora de línea) |
| Valor de un minuto de lead time reducido | **38 €** | Finanzas (coste de capital circulante por minuto de ciclo) |
| Coste medio de un retrabajo | **4,80 €** | Calidad + Finanzas |
| Emisiones de una línea de mecanizado (estimación sectorial) | **~1,9 t CO₂e/año** por línea, 12.000 h/año | Factor sectorial del MMA |
| Coste de industrialización con IA | **0,45 €/pieza** | Compras, media ponderada del último año |
| Tipos de mantenimiento predictivo en un CNC de 5 ejes | **6 meses** | Benchmark del sector de automoción |
| Ahorro típico de un proyecto MES bien implantado | **3-5 puntos de OEE** | Benchmark sectorial |

---

## 7. De este caso a un plan

Aplicando el [procedimiento](01_Que_debe_contener_un_plan.md) a esta situación, las cuatro fases
quedarían así:

| Fase | Qué habría que decidir |
|---|---|
| **1 · Diagnóstico y visión** | Qué frente de los cinco se aborda, en qué nivel de madurez digital está la empresa, qué visión a 3 años se propone y qué objetivos medibles se fijan con su línea base |
| **2 · Priorización y hoja de ruta** | Qué iniciativas entran, cuáles son *quick wins* y cuáles proyectos estratégicos, cómo se ordenan por dependencias y qué recursos, responsables y riesgos se asignan |
| **3 · Ejecución y gestión del cambio** | Cómo se implanta por fases, qué formación necesita cada turno y cómo se gestiona la resistencia previsible del personal de planta |
| **4 · Medición y mejora** | Qué KPIs miden el avance, con qué método y con qué frecuencia se revisa y se corrige el plan |

El [plan aplicado](03_Ejemplo_Plan_Transformacion_Digital.md) es **una** forma válida de
resolverlo, no la única. Otras decisiones —abordar otros frentes, otros objetivos, otros
indicadores— serían igual de defendibles si se justifican.

!!! abstract "Pista de encuadre"

    La transformación digital de una planta industrial **no empieza por el software**: empieza
    por **el dato**. Sin datos fiables de la máquina y del proceso, no hay MES que valga, ni
    mantenimiento predictivo, ni trazabilidad defendible en una auditoría. La jerarquía
    correcta es **sensorizar → integrar → analizar → decidir**.

!!! note "Los datos no se sustituyen"

    Los datos de partida son coherentes y verificables. Cualquier razonamiento que se haga sobre
    ellos debe apoyarse en esas cifras, no sustituirlas.

---

!!! quote ""

    **Documento de apoyo del módulo de Digitalización aplicada al sistema producto.**
    *Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web.*

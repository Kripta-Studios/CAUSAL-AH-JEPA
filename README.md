# Recomendación principal

El mejor tema doctoral, combinando **novedad científica, viabilidad, encaje con la USC y tus conocimientos previos**, sería:

> **Modelos del mundo JEPA causales, jerárquicos y adaptativos con incertidumbre calibrada para planificación segura a largo horizonte bajo cambios de distribución.**

Una formulación más concreta y atractiva para una propuesta doctoral sería:

## **CAUSAL-AH-JEPA**

**Causal Adaptive Hierarchical Joint-Embedding Predictive Architectures for Safe Long-Horizon Control from Visual and Event-Based Sensing**

En español:

> **Arquitecturas JEPA causales, adaptativas y jerárquicas para control seguro a largo horizonte mediante visión convencional y cámaras de eventos.**

La **contribución científica central** no debe ser simplemente “aplicar JEPA a cámaras de eventos”. Las cámaras de eventos serían el dominio experimental especialmente exigente donde demostrar que el método funciona. La tesis debe investigar cómo aprender un estado latente:

* causal y condicionado por acciones;
* con objetos o entidades persistentes;
* probabilístico y con incertidumbre calibrada;
* útil tanto para control rápido como para planificación abstracta;
* capaz de adaptarse durante el despliegue;
* robusto ante cambios de dinámica, sensores, objetos y entorno.

Esto coincide precisamente con la pregunta abierta principal identificada en tus apuntes: aprender estados latentes causalmente correctos, calibrados y estables bajo acciones fuera de distribución, suficientemente detallados para controlar y suficientemente abstractos para planificar.  Tus referencias cubren ya las piezas fundamentales de JEPA, modelos del mundo, planificación jerárquica, adaptación y regularización. 

---

# 1. Por qué este problema todavía no está resuelto

A julio de 2026, las piezas individuales han avanzado mucho, pero **nadie ha resuelto de manera convincente su integración completa**.

## Lo que ya está relativamente resuelto

**I-JEPA y V-JEPA** demostraron que se pueden aprender representaciones visuales semánticas prediciendo embeddings en lugar de píxeles. V-JEPA 2 añadió datos de interacción y planificación robótica, pero no proporciona por sí solo estados causalmente identificables, garantías de seguridad ni adaptación continua. ([arXiv][1])

**LeWorldModel** ha solucionado buena parte del problema de estabilidad de entrenamiento: aprende desde píxeles con una pérdida predictiva y regularización gaussiana, tiene aproximadamente 15 millones de parámetros y puede entrenarse en una sola GPU. Por tanto, “entrenar un JEPA estable extremo a extremo” ya no sería una contribución doctoral suficiente. ([arXiv][2])

**Causal-JEPA** ya introduce masking a nivel de objetos y una forma de intervención latente. Esto significa que tampoco se podría presentar una tesis diciendo simplemente “el primer JEPA causal”. Su evaluación se centra principalmente en razonamiento contrafactual y tareas de control relativamente acotadas, no en incertidumbre calibrada, adaptación continua y planificación jerárquica segura. ([arXiv][3])

**Hierarchical Planning with Latent World Models y FF-JEPA** descomponen planes largos en escalas o subobjetivos. No obstante, FF-JEPA presenta resultados preliminares en PushT y no resuelve conjuntamente causalidad, incertidumbre y adaptación bajo cambios severos. ([arXiv][4])

**AdaJEPA** actualiza el modelo durante MPC usando las transiciones que realmente observa. Resuelve parte del cambio de distribución, pero sigue dependiendo de que la representación preentrenada ya contenga la información necesaria; adaptar el predictor no permite recuperar automáticamente factores físicos que nunca fueron representados. ([arXiv][5])

**SLS²** ya combina modelos del mundo latentes, predicción conformal y MPC robusto para imponer restricciones probabilísticas de seguridad. Por tanto, “añadir conformal prediction a un JEPA” tampoco sería por sí solo una tesis novedosa. ([arXiv][6])

## El hueco que continúa abierto

Lo que no está resuelto es:

> **Aprender una representación latente causal y multiescala, cuantificar qué partes del futuro son desconocidas, adaptar el modelo sin olvidar ni colapsar y planificar únicamente sobre futuros que estén respaldados por datos o garantías de seguridad.**

La necesidad es real. En el benchmark What-If World, que modifica una variable física manteniendo el resto de la escena, ninguno de los nueve modelos evaluados superó el 52 % en la métrica causal conjunta. Los modelos podían producir vídeos visualmente plausibles mientras ignoraban la intervención física que debía cambiar el resultado. ([arXiv][7])

CausalVerse proporciona datos con procesos causales conocidos, aproximadamente 200.000 imágenes y tres millones de frames en física, manipulación, tráfico y generación estática, pero es fundamentalmente un benchmark: todavía hace falta convertir la recuperación causal en mejor planificación cerrada y segura. ([arXiv][8])

También existen Delta Embeddings para representar intervenciones de manera dispersa e invariante al escenario, y modelos que aprenden distribuciones sobre estructuras causales para planificación robótica robusta. Eso confirma que la causalidad es una línea activa, pero también obliga a ir más allá de simplemente introducir un grafo causal. ([arXiv][9])

---

# 2. La pregunta doctoral exacta

## Pregunta principal

> **¿Puede una arquitectura JEPA aprender, a partir de observaciones visuales, eventos neuromórficos, propiocepción y acciones, un estado latente causal, probabilístico y multiescala que permita planificación jerárquica segura y adaptación online bajo cambios de dinámica y percepción no observados durante el entrenamiento?**

Esta pregunta es:

* suficientemente específica para evaluarse;
* suficientemente general para producir varias publicaciones;
* no depende de entrenar un modelo fundacional gigantesco;
* conecta representación, dinámica, causalidad, incertidumbre y control;
* admite resultados positivos y negativos científicamente relevantes.

## Hipótesis central

> Un modelo del mundo que represente explícitamente los efectos dispersos de las acciones sobre entidades persistentes, separe incertidumbre aleatoria de desconocimiento del modelo y opere en varias escalas temporales generalizará mejor y producirá menos fallos peligrosos que los JEPA deterministas, planos y congelados.

## Hipótesis secundarias

**H1 — Estado causal.** Una pérdida basada en intervenciones y cambios latentes dispersos permitirá representar mejor qué variables son modificadas por cada acción, mejorando la generalización a nuevas combinaciones de objetos, masas, geometrías y condiciones visuales.

**H2 — Incertidumbre.** Un predictor distribucional o un ensemble calibrado distinguirá entre futuros multimodales plausibles y estados fuera del soporte de entrenamiento.

**H3 — Jerarquía.** Separar una dinámica rápida de control y una dinámica lenta de subobjetivos reducirá la acumulación de error y el coste de búsqueda en tareas largas.

**H4 — Adaptación segura.** Actualizar solo componentes seleccionados del modelo utilizando transiciones fiables, memoria de repetición y restricciones anticolapso permitirá adaptarse sin olvidar la dinámica anterior.

**H5 — Planificación consciente del soporte.** Penalizar incertidumbre y distancia al soporte durante MPC reducirá las acciones que explotan errores del modelo.

---

# 3. Objetivo general y objetivos específicos

## Objetivo general

Desarrollar y validar un modelo del mundo JEPA causal, probabilístico, jerárquico y adaptativo que permita anticipar consecuencias de acciones y realizar control seguro a largo horizonte bajo cambios de distribución.

## Objetivos específicos

1. **Aprender variables latentes persistentes.**
   Representar objetos, agente, contactos, movimiento y contexto mediante tokens persistentes, no mediante una nube de patches sin identidad temporal.

2. **Aprender efectos de acciones e intervenciones.**
   Hacer que la diferencia entre el estado anterior y posterior identifique qué variables fueron afectadas por una acción.

3. **Modelar futuros múltiples.**
   Sustituir la predicción puntual por una distribución o conjunto de futuros posibles.

4. **Separar escalas temporales.**
   Un predictor rápido modelaría dinámica local; otro predictor lento descubriría eventos, fases, habilidades o subobjetivos.

5. **Adaptarse durante el despliegue.**
   Detectar cambios y actualizar selectivamente el modelo sin degradar conocimientos anteriores.

6. **Planificar con riesgo explícito.**
   Optimizar éxito, coste, incertidumbre y seguridad, no solo distancia entre embeddings.

7. **Demostrar transferencia real.**
   Evaluar en simulación con causalidad conocida, en benchmarks robóticos estándar y en un sistema físico con cámara convencional y cámara de eventos.

---

# 4. Arquitectura que investigaría

El sistema podría dividirse en seis módulos.

## 4.1 Encoder multimodal

Recibiría:

[
o_t =
{\text{RGB}*t,\ \text{eventos}*{t-\Delta:t},
\text{propiocepción}*t,\ \text{acción}*{t-1}}.
]

El flujo de eventos no debería convertirse siempre en frames convencionales. Conviene investigar tokens asincrónicos, superficies temporales y ventanas adaptativas según actividad.

El encoder produciría:

[
z_t =
[z_t^{agent},z_t^{obj_1},\ldots,z_t^{obj_n},z_t^{context}].
]

La identidad de los tokens se mantendría temporalmente mediante asociación o memoria.

## 4.2 Objetivo JEPA causal

Además de minimizar el error predictivo:

[
\mathcal L_{\mathrm{pred}}
==========================

\left|
\hat z_{t+h}-\operatorname{sg}(z_{t+h})
\right|^2,
]

se introduciría un **delta causal**:

[
\Delta z_t = z_{t+1}-z_t.
]

La acción debería modificar solamente un subconjunto pequeño y coherente de variables. Podría imponerse:

* dispersión de (\Delta z_t);
* invariancia del efecto de una acción entre escenarios equivalentes;
* consistencia entre intervención real y contrafactual;
* separación entre variables controlables y exógenas;
* regularización SIGReg o VISReg para evitar colapso.

La novedad no sería usar una sola de estas pérdidas, sino formular un criterio que conecte **identificabilidad causal, predicción y utilidad para planificación**.

## 4.3 Predictor probabilístico

En vez de devolver un único futuro:

[
\hat z_{t+h}=F(z_t,a_{t:t+h}),
]

devolvería una distribución:

[
p_\theta
\left(
z_{t+h}\mid z_t,a_{t:t+h}
\right).
]

Conviene separar:

* **incertidumbre aleatoria o aleatoric:** distintos futuros físicamente posibles;
* **incertidumbre epistémica:** el modelo no tiene datos suficientes;
* **cambio de distribución:** el estado o la acción están fuera del soporte conocido.

## 4.4 Jerarquía temporal aprendida

Un modelo rápido operaría a milisegundos o pocos pasos:

[
z_{t+1}^{fast}
==============

F_{fast}(z_t,a_t).
]

Otro operaría sobre eventos, fases o habilidades:

[
g_{k+1}
=======

F_{slow}(g_k,\text{skill}_k).
]

El punto novedoso debería ser **aprender automáticamente cuándo termina una fase o surge un subobjetivo**, en lugar de fijar manualmente una acción cada (K) frames.

## 4.5 Adaptación online controlada

La adaptación no actualizaría toda la red indiscriminadamente. Un gate decidiría:

* si la transición es fiable;
* qué módulo necesita adaptación;
* cuánto aprender;
* si la observación debe guardarse en memoria;
* si es más seguro detenerse o solicitar nuevos datos.

Se compararían adapters, LoRA, actualización del predictor, actualización de normalización y actualización parcial del encoder.

## 4.6 MPC consciente de incertidumbre

La planificación podría formularse como:

[
a^\star =
\arg\min_a
\left[
\mathbb E[J(a)]
+
\beta U_{\mathrm{epistémica}}(a)
+
\gamma D_{\mathrm{soporte}}(a)
\right]
]

sujeto a:

[
P(\text{violación de seguridad})\leq\delta.
]

En lenguaje ordinario: elegir el plan que cumpla la tarea, pero evitar planes que solo parecen buenos porque el modelo está imaginando regiones que realmente desconoce.

---

# 5. Dominio experimental recomendado

## Dominio principal: robótica rápida con cámaras de eventos

Es el mejor dominio para ti porque ya has trabajado en estimación de TTC, transformers espaciotemporales y un modelo JEPA para datos de eventos. 

Las cámaras de eventos ofrecen un banco de pruebas especialmente útil para:

* dinámica rápida;
* iluminación cambiante;
* motion blur;
* observaciones asincrónicas;
* volumen de datos dependiente del movimiento;
* necesidad de latencia baja;
* situaciones donde la incertidumbre importa.

Ya existe investigación en navegación y visual servoing neuromórfico, así como simuladores para sensores de eventos, pero la búsqueda no muestra una solución consolidada que combine **JEPA causal, jerarquía, incertidumbre, adaptación online y planificación segura**. ([arXiv][10])

### Experimentos físicos posibles

* predicción y evitación de colisiones;
* interceptación o seguimiento de objetos rápidos;
* manipulación con contactos y oclusiones;
* vuelo o navegación con cambios de iluminación;
* transferencia entre sensores o frecuencias de eventos;
* adaptación a masas, fricciones y retardos diferentes.

## Segundo dominio: manipulación industrial

Serviría para demostrar generalización e impacto:

* piezas y herramientas no vistas;
* desgaste o cambio de propiedades;
* cambios de receta;
* cámaras RGB + eventos + fuerza/par;
* planificación multietapa;
* validación en otra máquina o célula.

Pero solo lo elegiría como dominio principal si se consigue un socio industrial con datos y acceso físico. Tus propias especificaciones ya reconocen que los datasets públicos no bastan para una afirmación industrial fuerte y que sería necesario un piloto con acciones, sensores, calidad, mantenimiento y máquinas o emplazamientos retenidos para test. 

---

# 6. Qué no escogería como núcleo de la tesis

## No escogería “JEPA para trading” como tema principal

Puede ser una aplicación secundaria, pero presenta problemas para una tesis centrada en causalidad:

* no existen intervenciones controladas;
* la política de otros agentes cambia;
* el proceso generador no es estacionario;
* es muy difícil separar causalidad de correlación;
* las métricas económicas pueden esconder leakage o selección retrospectiva;
* un buen backtest no demuestra que el estado latente represente la dinámica real.

Podría incorporarse como experimento extremo de no estacionariedad, pero no lo usaría como evidencia científica principal.

## No escogería “otro modelo de anomalías industriales”

PatchCore, DINO y numerosos métodos de anomalías ya son muy fuertes. Para que fuese doctoral tendría que pasar de detectar anomalías a:

> modelar cómo las acciones, el estado físico y el desgaste producen futuros fallos o cambios de calidad.

## No centraría la tesis en DeepSeek o en un LLM propio

El entrenamiento de MoE y modelos de razonamiento está mucho más saturado y requiere grandes recursos. Las técnicas de distillation, RL o razonamiento de tus referencias DeepSeek pueden utilizarse para el planificador de alto nivel o para explicaciones, pero añadir simultáneamente LLM, JEPA, robótica y causalidad haría la tesis demasiado amplia. 

---

# 7. Protocolo experimental que convencería a un tribunal

El tribunal no debería tener que confiar en una única cifra de éxito. La tesis debe demostrar separadamente cada afirmación.

## Comparaciones obligatorias

* LeWorldModel.
* DINO-WM o modelos con encoder congelado.
* V-JEPA/V-JEPA 2 cuando sea computacionalmente posible.
* TD-MPC2 y Dreamer como baselines no JEPA.
* FF-JEPA o planificación jerárquica equivalente.
* AdaJEPA para adaptación.
* Causal-JEPA o métodos de representación causal.
* predictor determinista frente a probabilístico.
* planificación con y sin penalización de incertidumbre.

## Cambios fuera de distribución

Los tests deben separar:

* apariencia e iluminación;
* geometrías nuevas;
* masa y fricción;
* retardos de control;
* ruido, pérdida o desalineación sensorial;
* cámaras diferentes;
* frecuencia o polaridad de eventos;
* acciones no frecuentes;
* combinaciones nuevas de factores conocidos;
* cambios verdaderamente nuevos.

## Métricas

No solo éxito de tarea:

* error predictivo por horizonte;
* calibración y cobertura de intervalos;
* detección OOD;
* identificación de variables causales;
* error contrafactual;
* violaciones de seguridad;
* éxito condicionado a nivel de riesgo;
* latencia y consumo;
* número de muestras requeridas;
* tiempo de recuperación tras un cambio;
* olvido después de adaptarse;
* correlación entre calidad de rollout y éxito real.

GigaWorld-1 y WMBench subrayan precisamente que la fidelidad visual a corto plazo no garantiza que un modelo pueda evaluar correctamente políticas robóticas reales; su benchmark compara cientos de miles de rollouts simulados con ejecuciones reales. ([arXiv][11])

## Criterios internos de éxito

Yo fijaría antes de comenzar umbrales como:

* mejora estadísticamente significativa en éxito OOD frente al mejor baseline;
* reducción de fallos peligrosos a igualdad de éxito;
* cobertura de incertidumbre cercana al nivel nominal;
* menor degradación con el horizonte;
* recuperación después de un cambio sin degradación grave en escenarios anteriores;
* beneficio demostrado en al menos dos familias de entornos y un sistema físico.

---

# 8. Roadmap doctoral de cuatro años

## Antes de iniciar el doctorado

1. Finalizar el grado.
2. Cursar un máster oficial relacionado con IA, visión, robótica o investigación en TI.
3. Reproducir LeWorldModel, AdaJEPA y al menos un modelo jerárquico.
4. Convertir E-JEPA-TTC en un trabajo reproducible o publicación inicial.
5. Encontrar dirección conjunta entre world models/ML y robótica/visión de eventos.
6. Asegurar acceso a hardware robótico o un colaborador experimental.

## Año 1 — Definición y representación causal

### Semestre 1

* revisión sistemática y living survey;
* definición formal del problema;
* suite unificada de baselines;
* benchmark de shifts e intervenciones;
* reproducción de LeWorldModel, Causal-JEPA, AdaJEPA y FF-JEPA;
* análisis de shortcuts y leakage.

### Semestre 2

* diseño del encoder con entidades persistentes;
* objetivo JEPA basado en deltas de intervención;
* experimentos en CausalVerse y simulación robótica;
* primer artículo:
  **Intervention-Aware JEPA for Causal Latent Dynamics**.

**Resultado exigible:** demostrar que el nuevo estado recupera o representa mejor los factores afectados por las acciones y generaliza a nuevas combinaciones.

## Año 2 — Incertidumbre y planificación segura

### Semestre 3

* predictor variacional, ensemble o distribución explícita;
* separación epistémica/aleatoria;
* calibración por horizonte;
* detección de acciones fuera de soporte.

### Semestre 4

* integración con MPC robusto;
* restricciones conformales;
* análisis de cuándo el planificador explota el modelo;
* segundo artículo:
  **Calibrated Causal JEPA World Models for Risk-Aware Planning**.

**Resultado exigible:** reducir fallos peligrosos y demostrar que la incertidumbre predice cuándo los rollouts dejarán de ser fiables.

## Año 3 — Jerarquía y adaptación

### Semestre 5

* dinámica rápida y lenta;
* descubrimiento de skills, eventos o subobjetivos;
* selección automática de escala temporal;
* comparación con planificación plana.

### Semestre 6

* adaptación online selectiva;
* memoria y prevención de olvido;
* active learning o acciones informativas;
* tercer artículo:
  **Adaptive Hierarchical JEPA under Dynamics and Sensor Shift**.

**Resultado exigible:** recuperar rendimiento tras cambios sin reentrenamiento completo y sin olvidar escenarios anteriores.

## Año 4 — Validación real y tesis

### Semestre 7

* despliegue con cámara de eventos;
* test entre diferentes cámaras, robots o entornos;
* comparación simulación–realidad;
* posible validación industrial;
* cuarto artículo de integración y validación.

### Semestre 8

* análisis conjunto y conclusiones;
* liberación de código, protocolos y datos permitidos;
* estancia o colaboración internacional;
* redacción;
* informes externos;
* preparación de defensa.

---

# 9. Requisitos del doctorado en la USC

El encaje natural sería el **Programa de Doutoramento en Investigación en Tecnoloxías da Información**, código E4041V01, relacionado con las líneas del CiTIUS y con tesis anteriores en visión, aprendizaje automático, sensores y robótica. ([Citius][12])

## Acceso

Con carácter general, la USC exige:

* título oficial de grado o equivalente;
* máster universitario o equivalente;
* al menos 300 ECTS sumando grado y máster.

El programa puede establecer requisitos adicionales y puede solicitar una carta de un PDI que avale la viabilidad de la tesis dentro de una de sus líneas. ([Xunta de Galicia][13])

Por tanto, estando actualmente en el grado, el itinerario normal sería:

> **Grado en Ingeniería Informática → máster oficial de IA/visión/robótica → admisión al programa doctoral.**

## Duración

La duración máxima es:

* cuatro años naturales a tiempo completo;
* siete años a tiempo parcial;
* posible prórroga de un año con informe favorable.

La duración mínima es de 18 meses a tiempo completo o 30 a tiempo parcial. ([Xunta de Galicia][14])

## Plan inicial y seguimiento

Durante los primeros seis meses naturales desde la matrícula, y siempre antes de terminar el primer curso, deben presentarse:

* plan de investigación;
* plan personal de formación.

La CAPD los aprueba y evalúa anualmente el progreso, el plan y el documento de actividades. Una segunda evaluación negativa puede causar la baja definitiva. ([Xunta de Galicia][13])

## Contenido de la tesis

La tesis debe ser un trabajo original relacionado con el programa y capacitar para investigación autónoma. Debe incluir, como mínimo:

* resumen;
* introducción;
* objetivos e hipótesis;
* metodología;
* análisis y discusión;
* conclusiones;
* bibliografía. ([Xunta de Galicia][13])

## Tesis por compendio

Desde septiembre de 2025, la regulación actual exige para una tesis por compendio:

* al menos tres contribuciones científicas;
* aceptación definitiva o publicación;
* revisión anónima por pares;
* revistas reconocidas en JCR, Scopus o criterios equivalentes;
* al menos una publicación en el **primer tercil** de su categoría;
* coherencia temática y metodológica;
* contribución sustancial del doctorando;
* normalmente primera o segunda autoría cuando el orden no sea alfabético. ([Xunta de Galicia][13])

En informática, donde los congresos tienen mucho peso, convendría no depender exclusivamente de ellos. Prepararía al menos tres artículos de revista que cumplan claramente los requisitos USC y usaría los congresos de robótica o ML como exposición y validación adicional.

## Depósito y tribunal

Antes de la defensa se necesitan:

* al menos dos informes de expertos doctores externos;
* posibilidad de introducir correcciones;
* autorización de la CAPD y de la EDIUS;
* exposición pública durante diez días hábiles;
* tribunal con mayoría de miembros externos a la USC y al programa. ([Xunta de Galicia][13])

La defensa debe exponer investigación, metodología, resultados y conclusiones, haciendo especial énfasis en las aportaciones originales. El tribunal puede formular todas las preguntas y objeciones que estime necesarias. El *cum laude* requiere sobresaliente y voto secreto favorable por unanimidad. ([Xunta de Galicia][13])

---

# 10. Qué hará que el tribunal la apruebe

No existe un tema que garantice la aprobación. Lo que vuelve una tesis defendible es que pueda responder claramente a estas preguntas:

1. **¿Qué problema abierto existía?**
2. **¿Por qué los métodos anteriores no lo resolvían?**
3. **¿Qué mecanismo nuevo introduces?**
4. **¿Qué hipótesis concreta prueba cada experimento?**
5. **¿Qué parte de la mejora procede realmente de tu método?**
6. **¿Funciona fuera de las condiciones de entrenamiento?**
7. **¿Cuáles son sus límites y cuándo falla?**
8. **¿Puede otro investigador reproducir los resultados?**

Para esta tesis, las contribuciones defendibles serían:

* una formulación causal de la predicción JEPA;
* un mecanismo de incertidumbre calibrada;
* una jerarquía temporal aprendida;
* un algoritmo de adaptación online estable;
* un planificador consciente de soporte y riesgo;
* un benchmark reproducible;
* validación física externa.

La tesis no debería presentarse como seis proyectos independientes. La narrativa única sería:

> **Los modelos del mundo actuales fallan bajo cambios porque sus estados latentes no representan de forma fiable qué puede cambiar, qué acción lo provoca y cuánto puede confiarse en cada futuro. Esta tesis diseña un estado predictivo causal y multiescala, cuantifica su incertidumbre y lo adapta durante la interacción para permitir planificación segura.**

---

# 11. Encaje concreto en la USC

La estructura de dirección más fuerte sería una **codirección interdisciplinar**:

* una persona especializada en robótica, manipulación y control;
* otra en aprendizaje automático, incertidumbre o safe RL;
* colaboración con visión artificial o sensores de eventos.

En la USC existen perfiles actuales en:

* manipulación robótica e interacción segura, como Juan Antonio Corrales; ([Investigación USC][15])
* safe reinforcement learning, incertidumbre y transferencia entre tareas, como Francisco Javier García Polo; ([Investigación USC][16])
* sensores CMOS y cámaras de eventos, como Víctor Brea y Paula López. ([Investigación USC][17])

Esto no implica que cualquiera de ellos pueda o quiera dirigir exactamente esta tesis, pero demuestra que el ecosistema local reúne las tres competencias necesarias. Lo ideal sería presentarles una propuesta de dos páginas con la pregunta, tres hipótesis, los baselines y el primer experimento, no solo una lista de papers.

---

# Conclusión

La tesis más fuerte no sería:

> “Aplicar JEPA a robótica, industria, mercados o cámaras de eventos”.

Sería:

> **Investigar cómo construir estados latentes causales, probabilísticos, jerárquicos y adaptativos que sigan siendo fiables para la planificación cuando el mundo cambia.**

Las cámaras de eventos y la robótica rápida serían la aplicación principal porque te dan especialización, dificultad científica y un encaje singular con tu experiencia. La manipulación industrial sería la segunda validación si consigues acceso real.

Esta propuesta tiene una ventaja importante: cada bloque produce una contribución publicable, pero todos responden a una única pregunta doctoral. Además, LeWorldModel muestra que las primeras fases pueden investigarse con modelos pequeños y una GPU, sin competir directamente con laboratorios que entrenan modelos de miles de millones de parámetros. ([arXiv][2])

[1]: https://arxiv.org/pdf/2301.08243?utm_source=chatgpt.com "arXiv:2301.08243v3 [cs.CV] 13 Apr 2023"
[2]: https://arxiv.org/abs/2603.19312?utm_source=chatgpt.com "LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels"
[3]: https://arxiv.org/abs/2602.11389?utm_source=chatgpt.com "Causal-JEPA: Learning World Models through Object-Level Latent Interventions"
[4]: https://arxiv.org/html/2604.03208v1?utm_source=chatgpt.com "Hierarchical Planning with Latent World Models"
[5]: https://arxiv.org/abs/2606.32026?utm_source=chatgpt.com "AdaJEPA: An Adaptive Latent World Model"
[6]: https://arxiv.org/abs/2606.15594?utm_source=chatgpt.com "Pixels to Proofs: Probabilistically-Safe Latent World Model Control via Parallel Conformal Robust MPC"
[7]: https://arxiv.org/abs/2605.27589?utm_source=chatgpt.com "What-If World: A Causal Benchmark for General World Models in Embodied Scenarios"
[8]: https://arxiv.org/html/2510.14049v2?utm_source=chatgpt.com "CausalVerse: Benchmarking Causal Representation ..."
[9]: https://arxiv.org/abs/2508.04492?utm_source=chatgpt.com "Learning Robust Intervention Representations with Delta Embeddings"
[10]: https://arxiv.org/html/2503.09636v1?utm_source=chatgpt.com "Real-Time Neuromorphic Navigation: Guiding Physical ..."
[11]: https://arxiv.org/html/2607.02642v1?utm_source=chatgpt.com "GigaWorld-1: A Roadmap to Build World Models for Robot ..."
[12]: https://citius.gal/research/publications/estimacion-do-tempo-restante-en-procesos-de-negocio-utilizando-informacion-estrutural-das-trazas/?utm_source=chatgpt.com "Estimación do tempo restante en procesos de negocio ..."
[13]: https://www.xunta.gal/dog/Publicados/2024/20240830/AnuncioG2018-060824-0004_gl.html "DOG 167 do 30/8/2024 - RESOLUCIÓN do 6 de agosto de 2024 pola que se ordena a publicación do Regulamento de estudos de doutoramento."
[14]: https://www.xunta.gal/dog/Publicados/2024/20240830/AnuncioG2018-060824-0004_gl.html?utm_source=chatgpt.com "DOG 167 do 30/8/2024"
[15]: https://investigacion.usc.gal/investigadores/190417/detalle?lang=en&utm_source=chatgpt.com "JUAN ANTONIO CORRALES RAMON - Universidade de ..."
[16]: https://investigacion.usc.gal/investigadores/186092/detalle?lang=es&utm_source=chatgpt.com "FRANCISCO JAVIER GARCIA POLO - Universidade de Santiago de Compostela"
[17]: https://investigacion.usc.gal/investigadores/59471/colaboracion/organizaciones/35521?lang=en&utm_source=chatgpt.com "PAULA LOPEZ MARTINEZ - Portal da investigación - USC"

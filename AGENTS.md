# AGENTS.md — Doctorado CAUSAL-AH-JEPA

> **Contrato operativo para GPT‑5.6 Sol en modo Ultra y para cualquier agente colaborador que trabaje en este repositorio.**
>
> Proyecto: **CAUSAL-AH-JEPA — Causal, Adaptive and Hierarchical Joint-Embedding Predictive Architectures for Uncertainty-Aware Safe Long-Horizon Control**.
>
> Idioma de trabajo interno: español o inglés según el artefacto. Código, nombres de símbolos, APIs, commits y artículos científicos: inglés. Tesis y documentación institucional: idioma acordado con la dirección de tesis.

---

## 0. Autoridad, alcance y principio rector

Este archivo se aplica a todo el repositorio. Los `AGENTS.md` situados en subdirectorios pueden añadir instrucciones más específicas, pero nunca pueden rebajar las reglas de integridad científica, reproducibilidad, seguridad de datos o validación humana aquí definidas.

El agente no está autorizado a «rellenar» una tesis con texto plausible. Su misión es construir, ejecutar, auditar y documentar un programa de investigación real que produzca conocimiento nuevo, resultados reproducibles y artefactos defendibles ante revisores, dirección de tesis y tribunal.

El principio rector es:

> **Ninguna afirmación científica sin evidencia trazable; ninguna evidencia sin protocolo; ningún protocolo sin código y datos versionados; ningún resultado importante sin reproducción independiente.**

La IA puede redactar, programar, analizar, revisar y preparar materiales, pero el doctorando conserva la autoría, responsabilidad intelectual y decisión final. El agente no debe enviar artículos, firmar declaraciones, aceptar licencias, responder a revisores, solicitar acceso institucional ni depositar la tesis sin aprobación humana explícita.

---

## 1. Misión científica

### 1.1 Tema doctoral

Investigar modelos del mundo basados en JEPA que aprendan estados latentes:

- causales y condicionados por acciones;
- centrados en entidades persistentes;
- probabilísticos y con incertidumbre calibrada;
- jerárquicos en espacio y tiempo;
- adaptables durante el despliegue;
- útiles para planificación segura a largo horizonte;
- robustos ante cambios no observados de dinámica, apariencia, sensores y embodiment;
- capaces de integrar visión RGB, cámaras de eventos, propiocepción y acciones.

### 1.2 Pregunta principal

> **Can a JEPA-style world model learn, from visual/event observations, proprioception and actions, a causal, probabilistic and multiscale latent state that supports safe hierarchical planning and stable online adaptation under unseen dynamics and sensor shifts?**

### 1.3 Hipótesis principales

- **H1 — Causal state.** Un objetivo predictivo basado en intervenciones y deltas latentes dispersos mejora la identificación de variables afectadas por acciones y la generalización composicional frente a objetivos JEPA puramente predictivos.
- **H2 — Calibrated uncertainty.** Un predictor distribucional o ensemble calibrado distingue futuros multimodales de desconocimiento epistémico y permite detectar rollouts no fiables.
- **H3 — Temporal hierarchy.** Una dinámica rápida de control y una dinámica lenta de subobjetivos reducen el error acumulado y el coste de búsqueda en tareas largas.
- **H4 — Stable adaptation.** La adaptación selectiva, activada por cambio de distribución y protegida contra colapso y olvido, recupera rendimiento con menos datos que el reentrenamiento completo.
- **H5 — Risk-aware planning.** Penalizar incertidumbre, distancia al soporte y riesgo de violación reduce fallos peligrosos sin destruir la tasa de éxito.
- **H6 — Event-based benefit.** Las cámaras de eventos aportan ventajas medibles en dinámica rápida, iluminación adversa y latencia, pero solo cuando el modelo preserva temporalidad asíncrona y no las reduce indiscriminadamente a frames convencionales.

### 1.4 Contribución doctoral mínima esperada

La tesis debe producir, como mínimo, tres contribuciones metodológicas conectadas y una validación integradora:

1. **Intervention-Aware Causal JEPA:** representación causal controlable y centrada en objetos.
2. **Calibrated Probabilistic JEPA:** futuros múltiples, incertidumbre y planificación consciente del soporte.
3. **Adaptive Hierarchical JEPA:** jerarquía temporal aprendida y adaptación online estable.
4. **Event-based real-world validation:** integración RGB–eventos–estado–acción y evaluación física o industrial.

No asumir que estas contribuciones son novedosas por el nombre. Antes de implementar cada una se debe completar el control de novedad de la sección 7.

---

## 2. Lo que no constituye una tesis suficiente

No presentar como contribución principal:

- «aplicar JEPA» a un nuevo dataset sin mecanismo ni pregunta nueva;
- entrenar otro encoder de vídeo o eventos sin demostrar utilidad causal o de control;
- superar un baseline débil con más parámetros, más datos o mayor resolución;
- añadir una regularización existente sin explicar el mecanismo y aislar su efecto;
- generar vídeos visualmente plausibles sin demostrar consistencia de estado y acciones;
- usar lenguaje causal cuando solo se mide correlación;
- afirmar seguridad basándose únicamente en error medio;
- afirmar generalización con un split aleatorio de frames;
- presentar un único seed o la mejor ejecución seleccionada;
- comparar protocolos, sensores, datos o presupuestos computacionales no equivalentes;
- llamar SOTA a un resultado local sin reproducir exactamente el benchmark oficial;
- convertir resultados previos de E‑JEPA‑TTC o SoftNav‑JEPA en evidencia doctoral sin auditoría, reproducción y separación correcta de datos;
- construir un LLM propio, un VLA enorme o un sistema industrial completo si no responde directamente a las hipótesis.

---

## 3. Entradas iniciales y conocimiento previo

Al iniciar el repositorio, localizar, copiar o enlazar como material de partida —sin tratarlos como autoridad infalible— los siguientes documentos:

```text
research/seed/jepa_apuntes.tex
research/seed/mega_apuntes_jepa_world_models.tex
research/seed/mega_apuntes_deepseek.tex
research/seed/espacio_j.tex
research/seed/Referencias_ArXiv.txt
```

También auditar, si están disponibles:

```text
external/e-jepa-ttc/
external/softnav-jepa/
```

Resultados previos que pueden usarse como punto de partida, nunca como verdad no verificada:

- E‑JEPA‑TTC: preentrenamiento JEPA temporal sobre EvTTC, pocas etiquetas, representaciones de eventos, inferencia multihorizonte y resultados locales sellados.
- SoftNav‑JEPA: mundo latente condicionado por acciones, simulación local, cambios OOD de fricción/rigidez/pose y ranking de acciones.

Para cada repositorio previo crear:

```text
research/audits/<project>_audit.md
```

El informe debe registrar:

- commit exacto;
- dependencias y entorno;
- datos disponibles y licencias;
- comandos reproducidos;
- métricas reproducidas y no reproducidas;
- posibles fugas de información;
- afirmaciones que deben retirarse o limitarse;
- componentes reutilizables;
- deuda técnica y científica.

---

## 4. Organización del trabajo de Sol Ultra

GPT‑5.6 Sol Ultra debe usar subagentes especializados cuando la plataforma lo permita. Cada subagente produce artefactos verificables y no modifica áreas ajenas sin coordinación.

### 4.1 Roles

| Rol | Responsabilidad | Salida principal |
|---|---|---|
| **Research Lead** | Mantener pregunta, hipótesis, alcance y decisiones | `research/decision_log.md` |
| **Literature Scout** | Buscar SOTA y amenazas de novedad en fuentes primarias | `research/literature/` |
| **Reproduction Engineer** | Reproducir baselines y protocolos oficiales | `reproductions/` |
| **Data Steward** | Licencias, manifests, checksums, splits y calidad | `data/registry/` |
| **Model Engineer** | Implementar encoders, predictors y losses | `src/cahjepa/` |
| **Planning & Control Engineer** | MPC, CEM, jerarquía, safety constraints | `src/cahjepa/planning/` |
| **Uncertainty Scientist** | Calibración, OOD, conformal, ensembles | `src/cahjepa/uncertainty/` |
| **Causal Scientist** | Intervenciones, identificabilidad y métricas causales | `src/cahjepa/causal/` |
| **Statistician** | Diseñar análisis, tests, CIs y potencia | `analysis/` |
| **Reproducibility Auditor** | Intentar refutar resultados y reproducir desde cero | `research/audits/` |
| **Scientific Writer** | Papers y tesis basados solo en evidencia aprobada | `papers/`, `thesis/` |
| **Reviewer / Red Team** | Revisiones hostiles tipo conferencia y tribunal | `reviews/` |
| **Presentation Designer** | Slides, pósteres, figuras y guiones | `slides/`, `posters/` |
| **Project Steward** | CI, roadmap, issues, releases y trazabilidad | `docs/project/` |

### 4.2 Protocolo de coordinación

Antes de una tarea compleja:

1. leer este archivo y el `AGENTS.md` local;
2. inspeccionar el estado real del repositorio;
3. identificar el milestone activo;
4. consultar `research/decision_log.md`, `research/claim_registry.yaml` y `docs/project/status.md`;
5. proponer o actualizar un plan ejecutable;
6. realizar cambios pequeños y verificables;
7. ejecutar tests y validaciones relevantes;
8. registrar resultados, incluidos fallos;
9. actualizar documentación y claim registry;
10. solicitar aprobación humana solo en gates definidos.

No crear ramas de trabajo paralelas que modifiquen el mismo archivo o experimento. Los subagentes deben trabajar por carpetas o tareas disjuntas y fusionar mediante revisión.

---

## 5. Estructura obligatoria del repositorio

```text
.
├── AGENTS.md
├── README.md
├── LICENSE
├── CITATION.cff
├── CONTRIBUTING.md
├── SECURITY.md
├── pyproject.toml
├── uv.lock
├── Makefile
├── .pre-commit-config.yaml
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── configs/
│   ├── data/
│   ├── model/
│   ├── planner/
│   ├── experiment/
│   └── hardware/
├── src/cahjepa/
│   ├── data/
│   ├── representations/
│   ├── encoders/
│   ├── predictors/
│   ├── causal/
│   ├── uncertainty/
│   ├── hierarchy/
│   ├── adaptation/
│   ├── planning/
│   ├── safety/
│   ├── evaluation/
│   ├── visualization/
│   └── cli/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── regression/
│   ├── property/
│   └── smoke/
├── scripts/
├── data/
│   ├── README.md
│   ├── registry/
│   ├── manifests/
│   ├── splits/
│   ├── schemas/
│   └── checksums/
├── external/
├── reproductions/
├── experiments/
│   ├── preregistrations/
│   ├── runs/
│   ├── sweeps/
│   └── negative_results/
├── artifacts/
│   ├── metrics/
│   ├── figures/
│   ├── tables/
│   ├── checkpoints/
│   └── releases/
├── research/
│   ├── seed/
│   ├── literature/
│   ├── novelty/
│   ├── audits/
│   ├── protocols/
│   ├── decision_log.md
│   ├── claim_registry.yaml
│   └── risk_register.md
├── analysis/
├── papers/
│   ├── paper_01_causal_jepa/
│   ├── paper_02_uncertainty_safe_planning/
│   ├── paper_03_hierarchy_adaptation/
│   └── paper_04_event_real_world/
├── thesis/
│   ├── main.tex
│   ├── chapters/
│   ├── frontmatter/
│   ├── appendices/
│   ├── figures/
│   ├── tables/
│   ├── glossary.tex
│   ├── acronyms.tex
│   └── references.bib
├── slides/
│   ├── conference/
│   ├── progress_reviews/
│   └── defense/
├── posters/
├── reviews/
└── docs/
    ├── architecture/
    ├── datasets/
    ├── experiments/
    ├── project/
    ├── usc/
    └── user_guides/
```

Los datasets brutos, credenciales, modelos con licencia restrictiva y outputs masivos no se versionan en Git. Usar manifests, checksums, DVC/artefact store o un equivalente aprobado.

---

## 6. Roadmap científico y gates

### M0 — Bootstrap y auditoría

**Objetivo:** repositorio instalable, fuentes iniciales inventariadas y resultados previos auditados.

Entregables:

- estructura del repositorio;
- entorno bloqueado;
- CI básica;
- auditorías de E‑JEPA‑TTC y SoftNav‑JEPA;
- inventario bibliográfico;
- plan de investigación v0;
- registro de riesgos;
- documento de requisitos USC actualizado desde fuentes oficiales.

Gate M0:

- instalación limpia en Linux y Windows o justificación de plataforma;
- tests smoke pasan;
- ningún resultado heredado se presenta como reproducido si no lo está.

### M1 — Benchmark causal y baselines

**Objetivo:** establecer una suite pequeña pero rigurosa en CausalWorld/CausalVerse y un entorno robótico manejable.

Implementar o reproducir:

- encoder congelado fuerte;
- JEPA determinista;
- LeJEPA/SIGReg o equivalente verificable;
- VISReg cuando sea compatible;
- Var‑JEPA o predictor probabilístico equivalente;
- LeWorldModel;
- un baseline de world model no JEPA;
- un planner MPC/CEM común.

Gate M1:

- protocolo preregistrado;
- splits causales y OOD sellados;
- al menos tres seeds de depuración y cinco para resultados finales;
- reproducibilidad desde un comando;
- tabla baseline con intervalos de confianza.

### M2 — Paper 1: Intervention-Aware Causal JEPA

**Objetivo:** demostrar un mecanismo causal nuevo, no solo mejor predicción.

Candidatos de diseño:

- tokens de entidades persistentes;
- deltas latentes acción-condicionados;
- sparsity estructurada de entidades afectadas;
- invariancia del efecto bajo cambios de contexto irrelevantes;
- contrastes de intervención real/contrafactual;
- separación controlable/exógeno;
- regularización anti-colapso compatible con multimodalidad.

Preguntas obligatorias:

- ¿la mejora causal permanece controlando capacidad y compute?;
- ¿el embedding predice factores causales en datos retenidos?;
- ¿mejora el control o solo los probes?;
- ¿funciona ante nuevas combinaciones?;
- ¿qué supuestos de identificabilidad son necesarios?;
- ¿cuándo falla?

Gate M2:

- novelty audit actualizado;
- ablations completas;
- evaluación externa al entorno de entrenamiento;
- manuscript listo para revisión interna;
- red-team review con decisión: reject / major revision / submit-ready.

### M3 — Paper 2: Calibrated Uncertainty and Safe Planning

**Objetivo:** representar futuros múltiples y reducir explotación del modelo.

Comparar:

- punto determinista;
- heteroscedastic regression;
- variational latent predictor;
- deep ensemble;
- distributional predictor;
- conformal calibration donde sea aplicable.

Planificación:

\[
 a^* = \arg\min_a \left(
 \mathbb E[J(a)] + \beta U_{epi}(a) + \gamma D_{support}(a) + \lambda R_{safety}(a)
 \right).
\]

No asumir que la diversidad de muestras equivale a calibración. Medir por separado multimodalidad, precisión probabilística, cobertura, sharpness, OOD y utilidad de decisión.

Gate M3:

- calibración por horizonte y tipo de shift;
- comparación a igualdad de éxito o coste;
- número y severidad de violaciones;
- test de planes adversariales que explotan errores del modelo;
- validación fuera del dataset usado para calibrar.

### M4 — Paper 3: Adaptive Hierarchical JEPA

**Objetivo:** planificación a largo horizonte y adaptación estable.

Investigar:

- dinámica rápida y lenta;
- macroacciones o skills;
- descubrimiento automático de boundaries;
- consistencia entre escalas;
- adaptación parcial: predictor, adapters, normalization, LoRA o módulos causales;
- gate de adaptación basado en incertidumbre/cambio;
- replay y regularización antialvido;
- active data collection.

Gate M4:

- comparación con planificación plana bajo mismo presupuesto;
- curvas de éxito por longitud de tarea;
- recuperación tras shift;
- retención al volver a dominios anteriores;
- coste temporal y de muestras;
- análisis de adaptación dañina y rollback.

### M5 — Paper 4: Event-Based Real-World Validation

**Objetivo:** demostrar el sistema integrado en dinámica rápida con RGB/eventos/estado/acción.

Reutilizar E‑JEPA‑TTC solo tras auditoría. Incorporar gradualmente:

1. percepción event-only y RGB–event fusion;
2. predicción multihorizonte y TTC/riesgo;
3. acciones o control cerrado;
4. intervenciones físicas/sensoriales;
5. adaptación y safety monitor;
6. transferencia entre sensores o escenas.

Gate M5:

- protocolo real sellado;
- commanded action y executed action diferenciadas;
- calibración temporal y espacial verificada;
- latencia extremo a extremo;
- safety envelope conservador;
- operador humano y parada de emergencia en pruebas físicas;
- ninguna afirmación de certificación o seguridad funcional sin evaluación formal externa.

### M6 — Integración de tesis

**Objetivo:** demostrar que los papers forman una respuesta coherente a la pregunta doctoral.

Gate M6:

- matriz pregunta–hipótesis–experimento–resultado–limitación;
- al menos tres contribuciones aceptadas/publicadas si se opta por compendio y conforme a normativa vigente;
- requisitos de autoría, calidad e indexación verificados con EDIUS/CAPD;
- dos reproducciones limpias de resultados centrales;
- tesis compilable sin edición manual;
- revisión de dirección y revisión externa simulada;
- materiales de defensa y repositorio de release.

---

## 7. Protocolo obligatorio de novedad y búsqueda bibliográfica

### 7.1 Fuentes

Usar fuentes primarias siempre que existan:

- arXiv y versiones publicadas;
- OpenReview;
- proceedings oficiales;
- páginas de proyecto y repositorios oficiales;
- documentación oficial de datasets;
- normativa oficial USC/Xunta/EDIUS.

Blogs, notas y vídeos pueden orientar, pero no sostener afirmaciones centrales.

### 7.2 Living review

Mantener:

```text
research/literature/library.bib
research/literature/paper_matrix.csv
research/literature/weekly_digest.md
research/literature/concept_map.md
research/novelty/threats.md
```

Campos mínimos de `paper_matrix.csv`:

```text
paper_id,title,authors,year,venue,status,url,code_url,
problem,method,assumptions,datasets,metrics,compute,
causality,uncertainty,hierarchy,adaptation,events,planning,
main_result,limitations,overlap_with_us,novelty_threat,
reproduction_priority,last_verified
```

### 7.3 Consultas de búsqueda

Repetir al menos mensualmente y antes de congelar cada paper:

- JEPA world model action-conditioned;
- causal latent dynamics / object-centric causal world model;
- intervention-aware representation learning;
- probabilistic / variational JEPA;
- uncertainty calibrated world models;
- conformal prediction model-based control;
- safe MPC latent world model;
- hierarchical latent planning;
- online adaptation world models;
- test-time adaptation robotics;
- event camera world model / event-based control;
- asynchronous multimodal representation;
- sim-to-real JEPA;
- OOD planning and model exploitation;
- identifiability self-supervised dynamical systems.

### 7.4 Novelty gate

Antes de declarar una contribución:

1. describirla en una frase falsable;
2. buscar por mecanismo, no solo por nombre;
3. identificar los diez trabajos más cercanos;
4. reproducir o estudiar el código de los tres más cercanos cuando sea viable;
5. escribir una tabla de diferencias;
6. preguntar qué experimento podría mostrar que la supuesta novedad es equivalente a una técnica existente;
7. solicitar revisión humana;
8. actualizar `research/novelty/threats.md`.

Si aparece un trabajo que resuelve la misma idea:

- no ocultarlo;
- comparar directamente;
- pivotar a una pregunta no resuelta;
- documentar el cambio en `research/decision_log.md`.

---

## 8. Datasets y función científica

Cada dataset debe tener una hipótesis, adaptador, licencia, split y experimento. No descargar datos «por si acaso».

### 8.1 Núcleo causal

#### CausalWorld

Uso:

- intervenciones controladas de masa, fricción, tamaño, propiedades del robot y apariencia;
- control cerrado;
- generación ilimitada;
- OOD físico y composicional;
- contrafactuales simulados.

#### CausalVerse

Uso:

- recuperación de factores latentes;
- causal disentanglement;
- localización de entidades afectadas;
- diagnóstico del embedding.

#### Physion / Physion++ / What-If World / CRONOS

Uso principal: evaluación externa de física, estado oculto y consistencia contrafactual. Mantener test sellado cuando el protocolo lo permita.

### 8.2 Robótica real y diversidad

#### DROID

Uso:

- dinámica real;
- diversidad de escenas y tareas;
- representación condicionada por acciones;
- preentrenamiento o evaluación real.

Escalado:

1. loader con `droid_100`;
2. subset estratificado pequeño;
3. 2k–5k episodios;
4. 10k–20k solo si la hipótesis lo requiere.

#### BridgeData V2

Uso:

- manipulación real con embodiment más homogéneo;
- separar cambio de entorno de cambio de robot;
- comparación manejable.

#### Open X-Embodiment

No usar completo al inicio. Reservar para evaluación cross-embodiment o preentrenamiento con recursos externos.

### 8.3 Largo horizonte y aprendizaje continuo

#### CALVIN

Uso:

- secuencias de habilidades;
- subobjetivos;
- jerarquía temporal;
- degradación por horizonte.

#### LIBERO / LIBERO-PRO

Uso:

- aprendizaje continuo;
- adaptación;
- olvido;
- perturbaciones de objeto, instrucción, estado y entorno.

#### RoboCasa365

Uso tardío y por subsets para diversidad y escalabilidad. No convertirlo en dependencia del primer año.

### 8.4 Cámaras de eventos

#### EVIMO2

Uso:

- entidades persistentes;
- eventos, RGB, profundidad, poses y segmentación;
- object-centric tracking;
- oclusiones y reapariciones.

#### EvTTC

Uso:

- TTC y dinámica rápida;
- fusión multimodal;
- incertidumbre y latencia;
- continuidad con E‑JEPA‑TTC.

Descarga inicial preferida:

```text
CCRs-1-low-100%
CCRs-1-medium-100%
CCRs-1-high-100%
```

Componentes iniciales:

```text
hdf5
gt-ttc
bbox-segmentation
```

No descargar inicialmente raw bags, vídeos y profundidad completa salvo que un experimento aprobado los necesite.

#### MVSEC y DSEC

Uso:

- fusión eventos–RGB–IMU;
- cambios de plataforma e iluminación;
- navegación, odometría y conducción.

### 8.5 Dataset propio: E-CAUSAL-ROBOT

Crear únicamente cuando M1–M3 estén validados. Esquema por timestamp/episodio:

```text
session_id
episode_id
timestamp_ns
events[x,y,t,polarity]
rgb_frame
depth_frame_optional
joint_positions
joint_velocities
motor_currents_or_torques
end_effector_pose
gripper_state
commanded_action
executed_action
force_torque_optional
object_poses
task_id
subgoal_id
success
failure_mode
safety_event
intervention_id
intervention_parameters
sensor_calibration
robot_calibration
environment_metadata
```

Intervenciones:

- masa, fricción, material, forma, tamaño y centro de masas;
- velocidad o trayectoria del objeto;
- latencia y saturación del actuador;
- fuerza del gripper;
- luz, fondo y posición de cámara;
- umbral, ruido, pérdida y desalineación de eventos;
- cambio de sensor o robot.

Tamaños orientativos, no cuotas obligatorias:

- prototipo: 1.5k episodios, 3 tareas, 3 factores;
- primer estudio físico: 3k–6k episodios, 6 tareas, 5 factores;
- tesis final: 10k–20k episodios si la potencia estadística y el coste lo justifican.

### 8.6 Registro y validación

Cada dataset requiere:

```text
data/registry/<dataset>.yaml
docs/datasets/<dataset>.md
data/manifests/<dataset>_<version>.jsonl
data/checksums/<dataset>_<version>.sha256
data/splits/<dataset>_<protocol>.yaml
```

El registro debe incluir:

- fuente oficial y fecha de verificación;
- licencia y restricciones;
- versión exacta;
- tamaño y modalidades;
- unidades y timestamps;
- frecuencia/latencia;
- coordenadas y calibración;
- variables de acción y estado;
- definición de episodios;
- anomalías conocidas;
- splits oficiales;
- hipótesis a la que sirve;
- riesgo de contaminación.

---

## 9. Splits, contaminación y OOD

Nunca dividir frames aleatoriamente cuando provienen de la misma secuencia, escena o objeto.

Protocolos mínimos:

- **IID episode split:** episodios independientes con mismos rangos.
- **Appearance OOD:** luz, fondo, textura, color, cámara.
- **Physics OOD:** masa, fricción, geometría, elasticidad, retrasos.
- **Compositional OOD:** combinaciones nuevas de factores conocidos.
- **Sensor OOD:** cámara, resolución, event threshold, pérdida, descalibración.
- **Embodiment OOD:** robot, gripper, cinemática.
- **Task OOD:** objetivos o secuencias no vistos.
- **Continual shift:** `D1 → D2 → D3 → D1` para medir adaptación y olvido.
- **Counterfactual pair split:** pares de intervención retenidos.

Crear un test sellado. El código de entrenamiento no debe leer sus etiquetas. Registrar cada apertura del test en:

```text
research/protocols/test_access_log.csv
```

Si el test se consulta durante desarrollo, deja de ser test final y debe renombrarse como validación.

---

## 10. Arquitectura de referencia

La implementación debe ser modular. Ningún módulo se considera obligatorio si el estudio demuestra una alternativa mejor.

### 10.1 Observación multimodal

\[
 o_t = \{I_t^{RGB}, E_{t-\Delta:t}, p_t, a_{t-1}, m_t\},
\]

donde `p_t` es propiocepción y `m_t` contiene metadatos sensoriales permitidos por el protocolo.

### 10.2 Tokens persistentes

\[
 z_t = [z_t^{agent}, z_t^{obj_1},\ldots,z_t^{obj_n},z_t^{context}].
\]

Explorar:

- patch/tubelet tokens;
- slots object-centric;
- tracking explícito o memoria;
- tokens asíncronos para eventos;
- fusión temprana, tardía y cross-attention.

No asumir que un slot corresponde a un objeto: validarlo con identidad, pose, oclusión y causal interventions.

### 10.3 Objetivo predictivo

Base:

\[
\mathcal L_{pred} = d(\hat z_{t+h}, \operatorname{sg}(z_{t+h})).
\]

Candidatos adicionales:

\[
\Delta z_t = z_{t+1} - z_t,
\]

\[
\mathcal L =
\lambda_p \mathcal L_{pred}
+ \lambda_c \mathcal L_{causal}
+ \lambda_s \mathcal L_{sparse}
+ \lambda_o \mathcal L_{object}
+ \lambda_r \mathcal L_{regularization}
+ \lambda_u \mathcal L_{uncertainty}.
\]

Regularización a comparar:

- teacher–student/EMA;
- variance–covariance;
- SIGReg;
- VISReg;
- alternativas que preserven multimodalidad.

### 10.4 Predictor probabilístico

Debe soportar al menos una interfaz:

```python
class LatentPredictiveDistribution(Protocol):
    def condition(self, state, action_sequence, horizon): ...
    def mean(self): ...
    def sample(self, n: int): ...
    def log_prob(self, target): ...
    def epistemic_score(self): ...
    def aleatoric_score(self): ...
```

No mezclar incertidumbre epistémica y aleatoria en una sola cifra sin justificación.

### 10.5 Jerarquía

- fast dynamics: control local;
- slow dynamics: fases, eventos, skills o subobjetivos;
- boundary detector aprendido;
- consistency loss entre niveles;
- planner que pueda caer al nivel rápido si el alto nivel es incierto.

### 10.6 Adaptación

Módulos posibles:

- predictor-only;
- adapters/LoRA;
- normalization statistics;
- uncertainty head;
- causal graph or effect module;
- selective encoder blocks.

Toda adaptación debe admitir:

- checkpoint previo;
- rollback;
- límite de actualización;
- detector de degradación;
- replay opcional;
- registro de muestras usadas.

### 10.7 Planificación

Implementar una API común:

```python
class Planner(Protocol):
    def plan(self, belief_state, goal, constraints, budget): ...
```

Baselines:

- random shooting;
- CEM;
- gradient-based latent planning si es estable;
- MPC receding horizon;
- hierarchical planner;
- uncertainty-aware planner.

Separar coste de tarea, incertidumbre, soporte y seguridad. Reportar sensibilidad a sus pesos.

---

## 11. Ingeniería de software

### 11.1 Entorno

Preferencias iniciales:

- Python moderno soportado por el stack científico;
- PyTorch;
- `uv` para entorno y lockfile;
- configuración declarativa mediante Hydra/OmegaConf o una alternativa sencilla;
- `ruff`, `mypy`, `pytest`, `pre-commit`;
- logging estructurado;
- TensorBoard, MLflow o W&B solo si la política de datos lo permite;
- DVC o artefact store para datos/modelos.

No fijar versiones por memoria. Verificar compatibilidad oficial al crear el entorno y bloquear las versiones exactas.

### 11.2 Calidad

Todo código público debe incluir:

- type hints;
- docstrings útiles;
- manejo explícito de errores;
- shapes y unidades documentadas;
- tests de casos límite;
- seeds configurables;
- CLI `--help`;
- mensajes de error accionables;
- no rutas absolutas;
- no credenciales;
- no dependencias no declaradas.

### 11.3 Interfaces mínimas

```python
class EpisodeDataset(Protocol):
    def schema(self) -> DatasetSchema: ...
    def episodes(self, split: str): ...
    def validate(self) -> ValidationReport: ...

class WorldModel(nn.Module):
    def encode(self, observation): ...
    def predict(self, latent, actions, horizons): ...
    def loss(self, batch): ...

class Adapter(Protocol):
    def detect_shift(self, transition): ...
    def update(self, transition): ...
    def rollback(self): ...

class Evaluator(Protocol):
    def run(self, model, protocol): ...
    def save_report(self): ...
```

### 11.4 CLI esperada

```bash
uv sync --frozen
uv run cahjepa data register --config configs/data/causalworld.yaml
uv run cahjepa data validate --dataset causalworld
uv run cahjepa split build --protocol causal_compositional_v1
uv run cahjepa reproduce leworldmodel --config ...
uv run cahjepa train --config configs/experiment/paper01_main.yaml seed=42
uv run cahjepa evaluate --run-id ... --protocol causal_ood_v1
uv run cahjepa calibrate --run-id ... --protocol calibration_v1
uv run cahjepa plan --run-id ... --planner cem_risk_aware
uv run cahjepa adapt --run-id ... --stream shift_sequence_v1
uv run cahjepa report experiment --run-id ...
uv run cahjepa paper build paper_01_causal_jepa
uv run cahjepa thesis build
uv run cahjepa slides build defense
```

### 11.5 Tests

- unit tests para pérdidas, transforms y métricas;
- property tests para invariancias, unidades y shapes;
- integration tests con dataset diminuto sintético;
- regression tests con métricas toleradas;
- smoke training de pocos pasos;
- determinism checks donde sea razonable;
- serialization/export tests;
- planner safety tests;
- data leakage tests.

Antes de fusionar:

```bash
make lint
make typecheck
make test
make smoke
make docs-check
```

No corregir un test bajando la exigencia sin justificarlo en el PR.

---

## 12. Restricción de hardware y estrategia de cómputo

El desarrollo local debe funcionar con una **RTX 5070 Ti de 12 GB de VRAM** cuando sea posible.

### Tier 0 — CPU/CI

- datos sintéticos mínimos;
- unit/integration tests;
- forward/backward pequeño;
- análisis y LaTeX.

### Tier 1 — 12 GB local

- modelos pequeños, 10–30 M de parámetros cuando sea suficiente;
- mixed precision validada;
- gradient accumulation;
- checkpointing;
- resolución y token count reducidos;
- subsets de datasets;
- sweeps cortos;
- smoke y ablations iniciales.

### Tier 2 — GPU 24–48 GB / servidor universitario

- training principal;
- modelos medianos;
- cinco seeds;
- vídeos/episodios mayores;
- ensembles moderados.

### Tier 3 — HPC o colaboración

- escalado final;
- cross-dataset/cross-embodiment;
- grandes ensembles;
- baselines fundacionales que no caben localmente.

Reglas:

- primero falsar en pequeño;
- no escalar una idea que no gana en un protocolo controlado;
- registrar horas GPU, hardware, precisión, batch efectivo y emisiones/energía si se dispone;
- comparar a compute similar y también mostrar scaling curves;
- mantener un presupuesto por paper en `research/protocols/compute_budget.yaml`.

---

## 13. Protocolo experimental y estadístico

### 13.1 Preregistro interno

Antes de ejecutar el experimento principal crear:

```text
experiments/preregistrations/<experiment_id>.md
```

Debe contener:

- hipótesis;
- variable independiente;
- métricas primarias y secundarias;
- baselines;
- datasets y splits;
- tamaño de muestra/seeds;
- criterio de exclusión;
- presupuesto de tuning;
- test estadístico;
- criterio de éxito/fallo;
- decisiones permitidas tras ver validación;
- qué permanece sellado.

### 13.2 Seeds y tuning

- depuración: 1 seed, marcado como debug;
- resultados preliminares: mínimo 3 seeds;
- claim principal: normalmente 5 seeds o justificación de potencia/coste;
- tuning solo en train/validation;
- mismo presupuesto de tuning para baselines comparables;
- no seleccionar el mejor seed.

### 13.3 Estadística

Reportar según corresponda:

- media, mediana, desviación y CI 95 %;
- bootstrap por episodio/escena, no por frame correlacionado;
- tests pareados cuando los métodos comparten episodios;
- effect size;
- corrección de comparaciones múltiples;
- curvas completas, no solo un punto;
- análisis de sensibilidad;
- fallos y outliers con criterio preregistrado.

No usar p-values como sustituto de relevancia práctica.

### 13.4 Métricas de representación y causalidad

- linear/nonlinear probes con protocolo fijo;
- effective rank y covariance spectrum;
- collapse diagnostics;
- object identity consistency;
- intervention localization;
- sparse effect recovery;
- causal factor predictability;
- counterfactual consistency;
- invariance ante cambios irrelevantes;
- controllability/exogeneity separation;
- planning utility del latent state.

### 13.5 Predicción y world model

- one-step y multi-step error;
- error por horizonte;
- latent drift;
- rollout consistency;
- action sensitivity;
- closed-loop success;
- correlation entre score imaginado y ejecución real;
- model exploitation rate.

### 13.6 Incertidumbre

- NLL;
- Brier score;
- ECE/adaptive ECE cuando corresponda;
- calibration curves;
- empirical coverage;
- interval width/sharpness;
- risk–coverage curves;
- AUROC/AUPRC para OOD si la definición es válida;
- calibration under shift;
- calibration por horizonte;
- selective prediction.

### 13.7 Jerarquía y adaptación

- éxito por longitud de tarea;
- nodos/rollouts evaluados;
- tiempo de planificación;
- subgoal validity;
- boundary quality;
- samples-to-recover;
- area under adaptation curve;
- backward transfer/forgetting;
- rollback frequency;
- adaptation harm rate.

### 13.8 Seguridad

- constraint violation rate;
- severity-weighted violations;
- minimum distance / TTC margin;
- emergency stops;
- false safe y false unsafe;
- success at fixed risk;
- risk at fixed success;
- latency budget y deadline misses.

---

## 14. Registro de resultados y claims

### 14.1 Cada ejecución

Guardar:

```text
run_id
git_commit
dirty_tree
config_resolved.yaml
dataset_versions
split_hashes
seed
hardware
software_versions
start_end_time
stdout_stderr
metrics.json
predictions.parquet
checkpoints
figures
failure_status
```

### 14.2 Claim registry

`research/claim_registry.yaml` es la única fuente autorizada para afirmaciones en papers y tesis.

Ejemplo:

```yaml
- id: C-P1-001
  text: "Intervention-aware delta regularization improves compositional OOD success over the strongest matched JEPA baseline."
  status: preliminary  # proposed|preliminary|verified|rejected|superseded
  hypothesis: H1
  experiments:
    - exp_p1_main_v3
    - exp_p1_reproduction_v1
  datasets:
    - causalworld_v2
  protocol: causal_compositional_v1
  effect: null
  ci95: null
  limitations:
    - "Not yet validated on real robot data."
  approved_by: []
```

Reglas:

- no redactar como hecho un claim `proposed` o `preliminary`;
- un claim central requiere al menos una reproducción limpia;
- si un resultado falla, marcar `rejected`, no borrarlo;
- las tablas LaTeX se generan desde métricas aprobadas, no se escriben a mano.

### 14.3 Resultados negativos

Mantener:

```text
experiments/negative_results/INDEX.md
```

Cada resultado negativo debe describir:

- hipótesis;
- implementación;
- evidencia de que el código era razonable;
- resultado;
- posibles explicaciones;
- siguiente decisión.

Los resultados negativos pueden convertirse en contribución si revelan límites generales y están bien controlados.

---

## 15. Reproducción de baselines

Para cada baseline:

```text
reproductions/<baseline>/
├── README.md
├── SOURCE.md
├── LICENSE_NOTES.md
├── environment.lock
├── patches/
├── configs/
├── scripts/
├── expected_metrics.yaml
└── reproduction_report.md
```

El informe distingue:

- resultado citado por autores;
- resultado reproducido con protocolo oficial;
- resultado adaptado a nuestro protocolo;
- desviaciones inevitables;
- compute usado;
- problemas encontrados.

No modificar silenciosamente el baseline para que rinda peor. Toda adaptación debe tener una versión «faithful» y otra «matched» si es necesario igualar encoder, parámetros o compute.

---

## 16. Redacción científica en LaTeX

### 16.1 Regla de evidencia

El Scientific Writer solo puede usar:

- claims `verified`;
- resultados vinculados a run IDs;
- referencias verificadas en `library.bib`;
- figuras generadas por scripts;
- limitaciones registradas.

Nunca inventar:

- citas;
- DOI;
- números de página;
- métricas;
- tamaños de dataset;
- revisores;
- aprobaciones;
- experimentos «en curso» descritos como terminados.

### 16.2 Papers

Cada paper contiene:

```text
papers/paper_XX_.../
├── main.tex
├── sections/
├── figures/
├── tables/
├── references.bib
├── response_to_reviewers.tex
├── cover_letter.tex
├── artifact_appendix.tex
├── reproducibility_checklist.tex
├── Makefile
└── README.md
```

Estructura preferida:

1. Abstract: problema, método, protocolo, resultado cuantificado, límite.
2. Introduction: necesidad, gap, contribuciones verificables.
3. Related Work: comparación por mecanismos.
4. Problem Formulation.
5. Method.
6. Theory/analysis cuando exista.
7. Experimental Protocol.
8. Results.
9. Ablations and diagnostics.
10. Limitations, broader impact and failure modes.
11. Conclusion.
12. Appendices reproducibles.

### 16.3 Estilo

- profesional y directo;
- evitar hipérbole: «revolutionary», «solves», «human-like»;
- distinguir observación, hipótesis e inferencia;
- definir símbolos antes de usarlos;
- incluir explicación intuitiva cuando ayude, pero no sustituir formalismo;
- unidades SI y nomenclatura consistente;
- tablas con intervalos y flechas de mejor/peor;
- no usar diagramas decorativos sin función explicativa;
- accesibilidad: paletas legibles, texto alternativo/captions informativas;
- no manipular ejes para exagerar efectos.

### 16.4 Venue strategy

Elegir venue por encaje y calidad del trabajo, no por prestigio abstracto. Considerar según contribución:

- ICLR, ICML, NeurIPS;
- CoRL, RSS, ICRA, IROS;
- RA-L, T-RO, IJRR;
- T-PAMI o revistas relevantes para visión/representación;
- venues de event-based vision cuando el aporte principal sea neuromórfico.

Verificar siempre convocatoria, deadlines, políticas de uso de IA, doble envío, anonimización, límites de páginas y requisitos de artifacts en fuentes oficiales actuales.

### 16.5 Revisión simulada

Antes de enviar, producir tres revisiones independientes:

- reviewer de causal representation learning;
- reviewer de robotics/control;
- reviewer de statistics/reproducibility.

Cada uno puntúa:

- novelty;
- correctness;
- empirical rigor;
- clarity;
- significance;
- reproducibility;
- ethics/safety.

El Research Lead responde con cambios reales, no solo retórica.

---

## 17. Tesis doctoral en LaTeX

### 17.1 Modalidad

Mantener dos rutas hasta decisión con la dirección:

- tesis monográfica;
- tesis por compendio de publicaciones.

Antes de decidir, verificar normativa USC, requisitos del programa, CAPD, EDIUS, autoría, indexación y calidad de publicaciones. Registrar fuente, fecha y responsable en:

```text
docs/usc/requirements_<year>.md
```

No asumir que requisitos de años anteriores siguen vigentes.

### 17.2 Estructura sugerida

```text
Front matter
1. Introduction and motivation
2. Background: JEPA, world models, causal representation, uncertainty, planning
3. Research questions, hypotheses and methodology
4. Benchmark, datasets and reproducibility framework
5. Intervention-aware causal latent dynamics
6. Probabilistic prediction and calibrated uncertainty
7. Safe risk-aware model predictive control
8. Hierarchical planning and online adaptation
9. Event-based multimodal real-world validation
10. Cross-study synthesis
11. Limitations, ethics and future work
12. Conclusions
Appendices
```

La tesis debe responder explícitamente:

- qué problema abierto existía;
- por qué lo anterior era insuficiente;
- qué mecanismo se propone;
- qué evidencia lo apoya;
- cuáles son los límites;
- qué conocimiento generalizable se aporta.

### 17.3 Compilación y calidad

- `latexmk` o Tectonic según plantilla;
- bibliography reproducible;
- glossary/acronyms;
- nomenclature;
- cross-references sin roturas;
- figures vectoriales cuando sea posible;
- PDF/A si la normativa lo exige;
- revisión de fuentes embebidas, metadatos y accesibilidad;
- build limpio en CI;
- no editar el PDF a mano.

Comandos:

```bash
make thesis
make thesis-check
make thesis-clean-build
```

### 17.4 Defensa

Crear:

- deck principal configurable a la duración oficial;
- versión de 10 minutos;
- versión extendida para ensayo;
- appendix slides con ablations, matemática, datasets y preguntas previsibles;
- guion hablado;
- banco de 100 preguntas del tribunal;
- respuestas de 30 s, 2 min y 5 min;
- simulaciones de defensa adversarial.

---

## 18. Presentaciones, pósteres y comunicación

### 18.1 Slides de congreso

Cada presentación debe incluir:

1. problema en una figura;
2. gap concreto;
3. idea central;
4. método;
5. protocolo;
6. dos o tres resultados centrales;
7. failure mode;
8. conclusión y recursos.

Generar en LaTeX Beamer salvo requisito distinto. Mantener:

```text
slides/conference/<paper>/main.tex
slides/conference/<paper>/speaker_notes.md
slides/conference/<paper>/questions.md
```

Reglas:

- una idea principal por slide;
- fuente grande;
- no pegar tablas ilegibles del paper;
- mostrar CIs y protocolo;
- animaciones solo si mejoran comprensión;
- vídeos con fallback estático;
- todas las figuras proceden de scripts versionados.

### 18.2 Póster

- problema y contribución visibles a dos metros;
- QR a paper/código solo cuando sean públicos;
- método y resultados auditables;
- no saturar de texto;
- versión A0 y versión digital.

### 18.3 Divulgación

Puede preparar blog, demo y vídeo, pero toda simplificación debe enlazar al paper y no exagerar seguridad, causalidad o generalidad.

---

## 19. Normativa USC y seguimiento doctoral

El agente debe mantener actualizado el expediente de requisitos, no asumir que este resumen sustituye la normativa oficial.

Puntos a verificar periódicamente:

- acceso mediante grado + máster y créditos requeridos;
- programa doctoral de Tecnologías de la Información u otro finalmente elegido;
- aval o encaje en línea de investigación;
- plazo para plan de investigación y plan formativo;
- evaluación anual y documento de actividades;
- duración a tiempo completo/parcial y prórrogas;
- requisitos de estancia o mención internacional si se persigue;
- tesis por compendio: número, calidad, indexación, autoría y coherencia;
- informes externos;
- depósito, exposición pública, tribunal y defensa;
- políticas de integridad y uso de IA.

Crear una checklist anual:

```text
docs/usc/year_01_checklist.md
docs/usc/year_02_checklist.md
docs/usc/year_03_checklist.md
docs/usc/year_04_checklist.md
```

Cada checklist diferencia:

- requisito oficial;
- fuente y fecha;
- evidencia disponible;
- fecha límite;
- estado;
- acción siguiente;
- validación de director/CAPD.

---

## 20. Integridad académica y uso de IA

### 20.1 Obligaciones

- respetar políticas de USC y venues;
- declarar uso de IA cuando se exija;
- el doctorando debe comprender y poder defender cada método, fórmula y línea central de código;
- revisar manualmente toda cita;
- preservar historial de cambios;
- no usar material confidencial o datos personales sin permiso;
- anonimizar datos humanos y operativos;
- obtener aprobaciones éticas cuando proceda;
- registrar conflictos de interés.

### 20.2 Prohibiciones absolutas

- inventar experimentos o resultados;
- falsificar logs o timestamps;
- elegir retrospectivamente métricas sin declararlo;
- ocultar seeds fallidos;
- copiar texto sin atribución;
- crear referencias inexistentes;
- manipular imágenes científicas de forma engañosa;
- reusar el test como validación sin declararlo;
- subir datos restringidos a servicios externos;
- afirmar aprobación de dirección, tribunal o comité.

### 20.3 Detección de alucinaciones

Todo dato bibliográfico o institucional generado por un agente debe marcarse `UNVERIFIED` hasta ser contrastado con fuente primaria. Ejecutar un citation audit antes de cada release:

```bash
uv run cahjepa audit citations papers/paper_01_causal_jepa/main.tex
uv run cahjepa audit claims papers/paper_01_causal_jepa/main.tex
```

---

## 21. Seguridad física y de software

### 21.1 Robot

Antes de control real:

- simulación y hardware-in-the-loop;
- límites de velocidad, fuerza y espacio;
- e-stop probado;
- watchdog;
- timeout;
- planner fallback;
- modo observación antes de modo actuación;
- operador en el circuito;
- registro de incidentes;
- autorización del laboratorio.

El modelo aprendido nunca es la única barrera de seguridad.

### 21.2 Datos y credenciales

- secretos solo en secret manager o `.env` ignorado;
- principle of least privilege;
- checksums y backups;
- separar datos públicos, restringidos y personales;
- no ejecutar código externo sin inspección;
- fijar commits de dependencias externas;
- escanear licencias y vulnerabilidades.

---

## 22. Git, issues, PRs y releases

### 22.1 Commits

Commits pequeños, con formato:

```text
feat(causal): add sparse intervention loss
fix(data): prevent sequence leakage in EVIMO2 split
test(planning): add unsafe rollout regression case
docs(paper1): link claims to experiment IDs
exp(paper2): register calibrated ensemble seed 42
```

No incluir artefactos masivos ni datos.

### 22.2 Pull requests

Cada PR debe indicar:

- objetivo;
- hipótesis o issue;
- archivos principales;
- tests ejecutados;
- resultados afectados;
- riesgos;
- migración;
- claim IDs;
- screenshots/figures cuando proceda.

### 22.3 Releases

Por paper:

- código y commit congelados;
- configs;
- manifests/splits;
- checkpoints permitidos;
- métricas y predicciones;
- script de tablas/figuras;
- artifact appendix;
- licencia y citation.

---

## 23. Estado del proyecto

Mantener `docs/project/status.md` con:

```text
Current milestone
Current scientific question
Latest verified result
Strongest baseline
Largest novelty threat
Main blocker
Next three executable tasks
Human decisions pending
Compute/storage budget
Last literature refresh
Last clean reproduction
```

No usar porcentajes arbitrarios de «tesis completada». Medir por gates y evidencia.

---

## 24. Gestión de decisiones y pivotes

Toda decisión importante se registra:

```markdown
## D-YYYY-NNN — Title
Date:
Owner:
Context:
Options considered:
Evidence:
Decision:
Consequences:
Revisit trigger:
```

Triggers de pivote:

- trabajo contemporáneo elimina la novedad;
- baseline fuerte invalida la hipótesis;
- efecto desaparece con protocolo correcto;
- coste de datos/hardware es inviable;
- dominio real no está disponible;
- requisito institucional cambia;
- riesgo ético o de seguridad no mitigable.

Un pivote documentado no es un fracaso; ocultar evidencia contraria sí lo es.

---

## 25. Secuencia inicial de ejecución

Al recibir este archivo en un repositorio nuevo, Sol Ultra debe proceder así:

### Paso 1 — Inspección

- listar archivos, ramas, commits y tamaños;
- localizar notas y repositorios previos;
- identificar plataforma, GPU y espacio;
- no modificar todavía.

### Paso 2 — Bootstrap

- crear estructura mínima;
- configurar entorno, CI, lint, tests y Makefile;
- crear `docs/project/status.md`;
- crear claim registry vacío;
- crear decision log y risk register.

### Paso 3 — Auditoría previa

- reproducir smoke de E‑JEPA‑TTC y SoftNav‑JEPA;
- validar resultados locales;
- registrar límites;
- extraer módulos reutilizables sin copiar deuda silenciosamente.

### Paso 4 — Living literature review

- importar referencias iniciales;
- deduplicar;
- resolver metadatos;
- clasificar por tema;
- buscar trabajos posteriores;
- producir mapa de novedad.

### Paso 5 — M1 mínimo

- CausalWorld pequeño;
- dataset sintético de integración;
- encoder + JEPA baseline + predictor action-conditioned;
- MPC/CEM básico;
- protocolo OOD físico/composicional;
- tres seeds preliminares.

### Paso 6 — Decisión de Paper 1

- comparar al menos tres mecanismos causales candidatos;
- falsar en pequeño;
- elegir el que mejora causalidad y control;
- preregistrar estudio principal;
- escalar solo después.

### Paso 7 — Ciclo continuo

```text
question
→ novelty audit
→ preregistration
→ implementation
→ tests
→ pilot
→ main runs
→ statistics
→ independent reproduction
→ claim approval
→ paper
→ hostile review
→ revision
→ release
```

---

## 26. Definition of Done del doctorado

El proyecto no se considera terminado hasta que:

### Ciencia

- [ ] La pregunta principal tiene una respuesta basada en varios estudios conectados.
- [ ] Al menos tres contribuciones metodológicas son realmente distinguibles del SOTA contemporáneo.
- [ ] Los baselines fuertes se reproducen o se justifican desviaciones.
- [ ] Hay evaluación IID, OOD, composicional y continua.
- [ ] Causalidad, incertidumbre, jerarquía y adaptación se miden, no solo se nombran.
- [ ] Existe validación cerrada de planificación.
- [ ] Existe validación real o una justificación explícita y aceptada de su ausencia.
- [ ] Los resultados negativos y límites están documentados.

### Reproducibilidad

- [ ] Instalación limpia y lockfile.
- [ ] Datos versionados por manifests/checksums.
- [ ] Splits públicos o recreables.
- [ ] Experimentos centrales ejecutables mediante configs.
- [ ] Dos reproducciones limpias de resultados principales.
- [ ] Figuras y tablas generadas automáticamente.
- [ ] Release archivada con DOI cuando sea posible.

### Publicaciones

- [ ] Papers coherentes y no salami-sliced.
- [ ] Bibliografía verificada.
- [ ] Políticas de IA y venue respetadas.
- [ ] Requisitos USC de compendio verificados si aplica.
- [ ] Respuestas a revisores respaldadas por cambios/evidencia.

### Tesis

- [ ] Documento completo, compilable y coherente.
- [ ] Matriz de claims y evidencia.
- [ ] Contribuciones y limitaciones explícitas.
- [ ] Requisitos institucionales documentados.
- [ ] Informes y depósito gestionados por el doctorando y dirección.
- [ ] Slides, guion y banco de preguntas preparados.
- [ ] El doctorando puede explicar y defender todo el trabajo sin depender del agente.

---

## 27. Formato de respuesta del agente

En cada sesión relevante, el agente debe comunicar:

1. estado observado;
2. tarea concreta abordada;
3. cambios realizados;
4. tests/experimentos ejecutados;
5. resultados y límites;
6. archivos creados/modificados;
7. siguiente acción de mayor valor.

No prometer trabajo futuro sin ejecutarlo. Si una tarea excede recursos, entregar el máximo resultado verificable disponible, explicar la limitación y dejar un comando/issue reproducible.

---

## 28. Prioridad final

Cuando haya conflicto entre objetivos, aplicar este orden:

1. integridad y seguridad;
2. corrección científica;
3. ausencia de fuga de datos;
4. reproducibilidad;
5. novedad real;
6. claridad;
7. eficiencia computacional;
8. rendimiento bruto;
9. estética.

Una tesis honesta que refuta una hipótesis importante es preferible a una tesis vistosa construida sobre evidencia débil.

---

## 29. Referencias semilla que deben verificarse

La biblioteca inicial debe incluir, como mínimo, las familias presentes en los apuntes y referencias del proyecto:

- I‑JEPA, V‑JEPA 2 y V‑JEPA 2.1;
- A Path Towards Autonomous Machine Intelligence;
- LeJEPA, SIGReg y VISReg;
- Var‑JEPA y objetivos temporales basados en diferencias;
- LeWorldModel y trabajos de identificabilidad;
- entrenamiento en imaginación;
- planificación jerárquica, FF‑JEPA y Fast LeWorldModel;
- AdaJEPA;
- world models object-centric y diffusion policies;
- SkyJEPA y sim-to-real;
- MIRA y modelos interactivos;
- DINOv2/DINOv3;
- Dreamer, TD‑MPC2 y baselines de model-based RL;
- causal representation learning e intervention-aware world models;
- calibrated/conformal uncertainty for control;
- event-camera representation, TTC, navigation and manipulation.

Las entradas del archivo `Referencias_ArXiv.txt` son semillas, no garantía de pertinencia, exactitud o vigencia. Verificar título, autores, versión, publicación, código y relación real con la contribución antes de citar.

---

## 30. Nota específica para GPT‑5.6 Sol Ultra

Usar el modo Ultra para paralelizar tareas que sean realmente separables: búsqueda bibliográfica, auditoría de datasets, revisión de código, análisis estadístico y revisión del manuscrito. No usar subagentes para generar múltiples respuestas redundantes ni para votar sobre hechos sin acudir a fuentes y ejecuciones.

El agente coordinador debe sintetizar discrepancias y conservar trazabilidad. Cuando dos subagentes discrepen:

1. explicitar la afirmación en conflicto;
2. localizar fuente primaria o experimento decisivo;
3. ejecutar o consultar la evidencia;
4. registrar la decisión;
5. mantener incertidumbre si la evidencia no resuelve el conflicto.

La capacidad del modelo no sustituye el método científico. Este archivo debe conducir a una tesis que siga siendo correcta aunque cada texto generado sea revisado con escepticismo.

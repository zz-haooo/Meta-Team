# Meta-Team

Las implementaciones para el artículo *"Evolve as a Team: Collaborative Self-Evolution for LLM-based Multi-Agent Systems"*.

> Los sistemas multiagente basados en LLM (MAS) han emergido como un paradigma efectivo para tareas complejas y de horizonte largo. Sin embargo, en tareas del mundo real, los MAS suelen presentar diversas fallas durante la ejecución que son difíciles de eliminar durante el diseño. Para abordar este desafío, proponemos **Meta-Team**, un marco de evolución de MAS impulsado por la experiencia y basado en la autoevolución colaborativa. Meta-Team preserva el contexto de ejecución de cada agente y coordina la comunicación posterior a la tarea, permitiendo que los agentes intercambien evidencia distribuida para la evolución. Basándose en este diseño, Meta-Team realiza autoevolución multicanal, transformando la experiencia de ejecución en mejoras reutilizables para los comportamientos de los agentes, la coordinación entre agentes y la organización a nivel de equipo.

## Resumen

Meta-Team defiende un principio sencillo: **un MAS no solo debe ejecutar como un equipo, sino también evolucionar como un equipo**. Después de cada tarea, el equipo reflexiona colaborativamente en tres niveles:

| Nivel | Alcance | Qué Evoluciona |
|-------|---------|---------------|
| **L1** Nivel de Agente | Andamio del agente individual | Parches de prompts, adiciones de habilidades |
| **L2** Nivel de Interacción | Patrones de comunicación | Perfiles de compañeros, notas de colaboración |
| **L3** Nivel de Equipo | Andamio de equipo compartido | Constitución, organización, reglas de coordinación |


<p align="center">
  <img src="assets/overview.png" width="90%" alt="Meta-Team Overview"/>
</p>



## Instalación

```bash
cd Meta-Team
pip install -e .
cp .env.example .env
# Editar .env con su configuración de API de LLM
```

**Requisitos**: Python >= 3.10, Docker (para tareas SWE-bench / BeyondSWE)

## Configuración

Meta-Team utiliza cualquier API de LLM compatible con OpenAI. Edite `.env`:

```bash
# Puerta de enlace LLM (compatible con OpenAI)
DEV_API_BASE=https://api.anthropic.com/v1
DEV_API_KEY=sk-your-key-here
```

Todos los experimentos utilizan **Claude Sonnet 4.6** (`temperature=0.2, max_tokens=32768`). El nombre del modelo se configura en el `config.yaml` de cada grupo de agentes.

## Preparación de Datos

Descargue los datos de referencia en los directorios correspondientes antes de ejecutar experimentos:

| Benchmark | Ubicación | Fuente |
|-----------|------------|--------|
| SWE-bench Pro | `benchmarks/SWE-bench-Pro/` | [ScaleAI/SWE-bench_Pro](https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro) + imágenes Docker |
| BeyondSWE | `benchmarks/BeyondSWE/data/` | [BeyondSWE](https://github.com/AweAI-Team/BeyondSWE) + imágenes Docker |
| LOCA-Bench | `benchmarks/LOCA-bench/` | [LOCA-bench](https://github.com/hkust-nlp/LOCA-bench) |
| GAIA | `data/gaia/val_files/` | [GAIA](https://huggingface.co/datasets/gaia-benchmark/GAIA) (archivos adjuntos solo; las divisiones de tareas ya están incluidas) |
| LoCoBench | `benchmarks/LoCoBench/` | [LoCoBench](https://github.com/SalesforceAIResearch/LoCoBench) |
| ResearchRubrics | `data/researchrubrics/researchrubrics.jsonl` | [ResearchRubrics](https://huggingface.co/datasets/ScaleAI/researchrubrics) |

## Evolución y prueba

Cada benchmark sigue el mismo flujo de trabajo: **Evolve** (aproximadamente 20 casos) → **Freeze** (guardar el equipo evolucionado) → **Test** (conjunto de validación).
Todos los resultados se reportan como **avg@3** (ejecute la prueba 3 veces de forma independiente y promedia).

### SWE-bench Pro

```bash
# Ansible
bash scripts/run_swebench_pro_paper_experiment.sh evolve ansible
bash scripts/run_swebench_pro_paper_experiment.sh freeze <run_id> ansible
bash scripts/run_swebench_pro_paper_experiment.sh test ansible pool_SWE_Pro_evolved_ansible --rollout 3

# Qutebrowser
bash scripts/run_swebench_pro_paper_experiment.sh evolve qutebrowser
bash scripts/run_swebench_pro_paper_experiment.sh freeze <run_id> qutebrowser
bash scripts/run_swebench_pro_paper_experiment.sh test qutebrowser pool_SWE_Pro_evolved_qutebrowser --rollout 3
```

### BeyondSWE

```bash
# CrossRepo
bash scripts/run_beyondswe_paper_experiment.sh evolve crossrepo
bash scripts/run_beyondswe_paper_experiment.sh freeze <run_id> crossrepo
bash scripts/run_beyondswe_paper_experiment.sh test crossrepo pool_BeyondSWE_evolved_crossrepo --rollout 3

# DepMigrate
bash scripts/run_beyondswe_paper_experiment.sh evolve depmigrate
bash scripts/run_beyondswe_paper_experiment.sh freeze <run_id> depmigrate
bash scripts/run_beyondswe_paper_experiment.sh test depmigrate pool_BeyondSWE_evolved_depmigrate --rollout 3
```

### LOCA-Bench

```bash
bash scripts/run_locabench_paper_experiment.sh evolve-mt
bash scripts/run_locabench_paper_experiment.sh freeze <run_id> <version>
bash scripts/run_locabench_paper_experiment.sh eval-all pool_LOCAbench_evolved
```

LOCA-Bench utiliza 5 semillas por tarea; los resultados se promedian entre todas las semillas.

### GAIA

```bash
bash scripts/run_gaia_evolve_and_test.sh evolve
# Promover: cp -r runs/<run_id>_evolve/team/<latest_version> agents/pool_GAIA_MT_evolved
bash scripts/run_gaia_evolve_and_test.sh test pool_GAIA_MT_evolved --rollout 3
```

### LoCoBench

```bash
# Implementación de Funcionalidades
bash scripts/run_locobench_paper_experiment.sh evolve fi
bash scripts/run_locobench_paper_experiment.sh freeze <run_id> fi
bash scripts/run_locobench_paper_experiment.sh test fi pool_LoCoBench_evolved_fi --rollout 3

# Refactorización entre archivos
bash scripts/run_locobench_paper_experiment.sh evolve cr
bash scripts/run_locobench_paper_experiment.sh freeze <run_id> cr
bash scripts/run_locobench_paper_experiment.sh test cr pool_LoCoBench_evolved_cr --rollout 3
```

### ResearchRubrics

```bash
bash scripts/run_rr_paper_experiment.sh evolve
bash scripts/run_rr_paper_experiment.sh freeze <run_id>
bash scripts/run_rr_paper_experiment.sh test pool_DeepResearch_evolved --rollout 3
```

> **Nota**: Cada paso `evolve` imprime su `run_id` al completarse — utilícelo en el siguiente paso `freeze`.

## Estructura del Proyecto

```
Meta-Team/
├── core/                    # Motor del marco de trabajo
│   ├── agent.py             # Bucle de agente (LLM + herramientas)
│   ├── runner.py            # Ciclo de vida de ejecución de tareas
│   ├── reflection_runner.py # Orquestación de evolución en tres niveles
│   ├── llm.py              # API de LLM con reintentos
│   └── message_store.py    # Comunicación entre agentes
├── tools/                   # Capacidades de los agentes
│   ├── primitives.py       # Primitivas de equipo (reclutar, enviar_mensaje, terminar)
│   ├── docker_bash.py      # Ejecución de código en sandbox
│   └── reflection.py       # Herramientas de evolución (L1/L2/L3)
├── evaluation/              # Evaluación basada en rúbricas (ResearchRubrics)
├── agents/                  # Configuraciones de equipo (6 grupos base)
├── benchmarks/              # Adaptadores de benchmarks
├── scripts/                 # Tuberías de experimentos
├── prompts/                 # Plantillas de prompts de reflexión
├── data/                    # Divisiones de datos y marcadores de posición
└── assets/                  # Figuras
```

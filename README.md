# SynchroCity: Sombra Digital para el Control Semafórico Adaptativo en Cuenca, Ecuador

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Julia 1.10+](https://img.shields.io/badge/Julia-1.10%2B-9558B2.svg)](https://julialang.org/)
[![SUMO](https://img.shields.io/badge/Simulation-SUMO%20v1.18%2B-green)](https://eclipse.dev/sumo/)

**SynchroCity** es un framework de *Sombra Digital* disenado para monitorear, inferir y optimizar el flujo vehicular en la red vial urbana de Cuenca, Ecuador. El sistema integra flujos de datos heterogeneos en tiempo real mediante fusion bayesiana y redes neuronales de grafos (STGCN), permitiendo el despliegue de algoritmos de control semaforico adaptativo dentro de un entorno de co-simulacion microscopica (SUMO).

> **Autor:** Efrain Adolfo Alvarado Plasencia
> **Director:** Ph.D. Pablo Andres Barbecho Bautista
> **Institucion:** Universidad de Cuenca - Maestria en Ciencias de la Ingenieria Electrica
> **Ano:** 2026

---

## Arquitectura del Sistema

El proyecto se divide en 5 modulos metodologicos interconectados:

```
[ Mundo Fisico ] --> (Camaras / YOLOv8) --+
                 --> (APIs Externas)       +--> [ Pipeline ETL ] --> [ Fusion Bayesiana ]
                 --> (Historico EMOV-EP) --+                              |
                                                                          v
[ Evaluacion ] <-- [ Co-Simulacion SUMO ] <-- [ Agentes IA (DQN/PPO) ] <-- [ Red STGCN ]
```

### Algoritmos de Soporte (Caminos Minimos)

| Algoritmo | Tipo | Complejidad | Casos aplicados |
|-----------|------|-------------|-----------------|
| Dijkstra | SSSP (un origen) | O((V+E)logV) | C1, C2, C3, C4 tiempo real |
| Floyd-Warshall | APSP (todos los pares) | O(V3) | C4 (ideal), C1/C2 offline |
| Louvain | Deteccion de comunidades | O(n log n) | Clustering de la red vial |
| K-Means | Clustering | O(n.k.i) | Segmentacion de patrones |

---

## Estructura del Repositorio

```
synchrocity/
├── modulo-vision/
│   ├── config/
│   └── inference.py
├── pipeline-etl/
│   ├── fusion/
│   ├── models/
│   └── etl_main.py
├── co-simulacion/
│   ├── network/
│   ├── baselines/
│   └── traci_control.py
├── algoritmos/
│   ├── dijkstra_synchrocity.jl
│   ├── floyd_warshall.jl
│   ├── louvain_synchrocity.jl
│   └── kmeans_synchrocity.jl
├── data/
│   ├── dataset_caso1_congestion.csv
│   ├── dataset_caso2_temporal.csv
│   ├── dataset_caso3_morfologico.csv
│   └── dataset_caso4_redvial.csv
├── docs/
├── requirements.txt
└── README.md
```

---

## Requisitos e Instalacion

- **SO:** Ubuntu 22.04 LTS
- **Simulador:** Eclipse SUMO v1.18+ en SUMO_HOME
- **Python:** 3.10 o superior
- **Julia:** 1.10 o superior

```bash
git clone https://github.com/chino111160/synchrocity.git
cd synchrocity
pip install -r requirements.txt
```

```julia
using Pkg
Pkg.add(["CSV", "DataFrames", "Graphs", "SimpleWeightedGraphs", "DataStructures", "SparseArrays", "Statistics", "Plots"])
```

---

## Uso por Modulos

### 1. Inferencia de Vision (Modulo Edge)

```bash
python modulo-vision/inference.py --source /dev/video0 --weights weights/cuenca_its_yolov8.pt
```

### 2. Pipeline ETL + STGCN

```bash
python pipeline-etl/etl_main.py --run-fusion --predict-stgcn
```

### 3. Co-Simulacion SUMO

```bash
python co-simulacion/traci_control.py --mode adaptive_rl --gui
```

### 4. Algoritmos Julia

```julia
include("algoritmos/dijkstra_synchrocity.jl")
include("algoritmos/floyd_warshall.jl")
```

---

## Resultados Principales

| Caso | Dataset | Nodos | d_mean estatico | d_mean dinamico | Reduccion |
|------|---------|-------|-----------------|-----------------|-----------|
| C1 | Google Maps | 200 | 3.241 | 2.104 | -35.1% |
| C2 | EMOV-EP | 365 | 0.387 | 0.291 | -24.8% |
| C3 | Cuenca-ITS | 500 | 0.892 | 0.734 | -17.7% |
| C4 | Red Vial SUMO | 42 | 8.42 min | 6.31 min | -25.1% |

Caso 4 con Floyd-Warshall: tabla D[42x42] completa en menos de 1ms. 3 intersecciones criticas con BC > 0.45.

---

## Ciencia Abierta

Dataset Cuenca-ITS con tipologias vehiculares locales disponible para fines academicos bajo solicitud.

---

## Licencia

MIT License - ver archivo LICENSE.

---

## Referencias

- Dijkstra, E.W. (1959). A note on two problems in connexion with graphs. Numerische Mathematik.
- Floyd, R.W. (1962). Algorithm 97: Shortest Path. Communications of the ACM.
- Cormen et al. (2009). Introduction to Algorithms (3rd ed.). MIT Press.
- Silva et al. (2025). Sustainable ITS via Digital Twins. Smart Cities, MDPI.
- Zhou et al. (2025). Digital Twins for Urban Transportation Systems. IEEE Trans. ITS.

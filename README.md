# AUREUM CHEM-ENGINE
## Fertilizer Process Simulation & Chemical Systems Optimisation Platform

```
╔═══════════════════════════════════════════════════════╗
║         AUREUM CHEM-ENGINE  ·  v1.0.0                 ║
║   Fertilizer Process Simulation & Optimisation        ║
╚═══════════════════════════════════════════════════════╝
```

A production-grade computational platform for designing, analysing, and
optimising fertilizer production processes — from classical Haber-Bosch to
electrochemical nitrogen fixation and beyond.

---

## System Architecture

```
aureum_chem_engine/
├── chemistry/
│   ├── reaction.py            # Species, Reaction, stoichiometry, mass conservation
│   ├── reaction_network.py    # ReactionNetwork, stoichiometric matrix, rate computation
│   ├── kinetics.py            # Arrhenius, Temkin-Pyzhev, Langmuir-Hinshelwood, LHHW
│   ├── thermodynamics.py      # Equilibrium, Gibbs, Haber-Bosch Kp, PR EOS fugacity
│   └── catalyst.py            # Catalyst activity, sintering deactivation, poisoning
│
├── process/
│   ├── reactor.py             # Batch, CSTR, PFR, AdiabatiCatalyticBed
│   └── flow_system.py         # ProcessStream, HeatExchanger, Compressor, FlashSeparator
│
├── simulation/
│   └── simulation_engine.py   # ODE engine (scipy solve_ivp), SimulationResult, replay
│
├── optimization/
│   └── parameter_search.py    # GridSearch, GeneticAlgorithm, GradientOptimiser
│
├── economics/
│   └── cost_model.py          # OperatingCostModel, EnergyModel, CarbonModel
│
├── scenarios/
│   ├── haber_bosch.py         # Full Haber-Bosch process with recycle economics
│   └── electrochemical_fixation.py  # NRR, photocatalytic, plasma, biological pathways
│
├── api/
│   └── simulation_api.py      # FastAPI: /simulation/run, /optimization/run, /scenarios
│
├── ui/
│   └── dashboard.py           # Plotly Dash industrial control interface
│
├── utils/
│   └── config.py              # Configuration, logging
│
├── tests/
│   └── test_suite.py          # 69 unit + integration tests
│
└── main.py                    # CLI: simulate | optimise | api | dashboard | test
```

---

## Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run a simulation

```bash
# Haber-Bosch at 450°C, 200 bar, 85% catalyst efficiency
python main.py simulate \
    --scenario haber_bosch \
    --temperature 723.15 \
    --pressure 200 \
    --catalyst-efficiency 0.85 \
    --time 3600

# Electrochemical NRR
python main.py simulate \
    --scenario electrochemical_fixation \
    --catalyst-efficiency 0.30 \
    --time 1800

# All nitrogen fixation pathways compared
python main.py simulate --scenario experimental_pathways
```

### 3. Run optimisation

```bash
# Genetic algorithm — maximise yield
python main.py optimise --algorithm genetic --objective max_yield

# Grid search — minimise cost
python main.py optimise --algorithm grid --objective min_cost

# Gradient optimiser — minimise energy
python main.py optimise --algorithm gradient --objective min_energy

# Available objectives:
#   max_yield    — maximise equilibrium NH3 yield × catalyst efficiency
#   min_energy   — minimise net energy (kWh/tonne NH3)
#   min_cost     — minimise total production cost (USD/tonne)
#   min_carbon   — minimise CO2 equivalent emissions (tCO2eq/tonne)
```

### 4. Launch API server

```bash
python main.py api --port 8000
# Docs at: http://localhost:8000/docs
```

### 5. Launch dashboard

```bash
pip install dash dash-bootstrap-components
python main.py dashboard --port 8050
# UI at: http://localhost:8050
```

### 6. Run tests

```bash
python main.py test
# OR directly:
python tests/test_suite.py
```

---

## Core Simulation: Programmatic Usage

```python
from scenarios.haber_bosch import run_simulation, HaberBoschProcess

# Quick simulation
result = run_simulation(
    scenario="haber_bosch",
    temperature=723.15,       # K  (450°C)
    pressure=200.0,           # bar
    catalyst_efficiency=0.85,
    simulation_time=3600,     # seconds
)

print(result.summary())
print(f"Equilibrium NH3: {result.metadata['equilibrium_mole_fraction_NH3']:.3f}")
print(f"Final conversions: {result.final_conversion}")

# Full process object with economics
hbp = HaberBoschProcess(temperature=723.15, pressure=200.0, catalyst_efficiency=0.85)
econ = hbp.economics()
print(f"Production cost: ${econ['cost_usd_per_tonne']['total']:.2f}/tonne")
print(f"Net energy: {econ['energy_kwh_per_tonne']['net']:.0f} kWh/tonne")
print(f"CO2 intensity: {econ['carbon_tco2eq_per_tonne']['total_tco2eq_per_tonne_NH3']:.2f} tCO2eq/tonne")
```

---

## Optimisation Workflows

### Grid Search

```python
from optimization.parameter_search import ParameterRange, GridSearch
from chemistry.thermodynamics import HaberBoschThermodynamics

thermo = HaberBoschThermodynamics()

def objective(params):
    x_eq = thermo.equilibrium_mole_fraction_NH3(params["temperature"], params["pressure"])
    return -x_eq * params["catalyst_efficiency"]   # negate for minimisation

parameters = [
    ParameterRange("temperature", 620.0, 820.0, step=25.0),
    ParameterRange("pressure", 100.0, 300.0, step=25.0),
    ParameterRange("catalyst_efficiency", 0.6, 1.0, step=0.1),
]

result = GridSearch(objective, parameters).run(verbose=True)
print(result.summary())
print(result.top_n(5))
```

### Genetic Algorithm

```python
from optimization.parameter_search import (
    GeneticAlgorithm, GeneticAlgorithmConfig, ParameterRange
)

config = GeneticAlgorithmConfig(
    population_size=50,
    n_generations=100,
    crossover_rate=0.8,
    mutation_rate=0.1,
    elitism_fraction=0.1,
)

ga = GeneticAlgorithm(objective, parameters, config)
result = ga.run(verbose=True)
print(f"Best: T={result.best_params['temperature']:.1f}K  "
      f"P={result.best_params['pressure']:.0f}bar  "
      f"obj={result.best_objective:.4f}")
```

### Gradient-Based (L-BFGS-B)

```python
from optimization.parameter_search import GradientOptimiser

opt = GradientOptimiser(objective, parameters, method="L-BFGS-B")
result = opt.run(n_restarts=10)
print(result.summary())
```

### Sensitivity Analysis

```python
from optimization.parameter_search import sensitivity_sweep

base_params = {"temperature": 723.15, "pressure": 200.0, "catalyst_efficiency": 0.85}
T_vals, obj_vals = sensitivity_sweep(objective, base_params, "temperature", 600, 850, n_points=30)
# Plot T_vals vs obj_vals to see sensitivity curve
```

---

## Fertilizer Scenarios

### Haber-Bosch Process

| Parameter | Value |
|-----------|-------|
| Reaction | N₂ + 3H₂ ⇌ 2NH₃ |
| ΔH°298 | -92.22 kJ/mol |
| Temperature | 380–520°C (industrial) |
| Pressure | 100–300 bar |
| Catalyst | Fe/K₂O/Al₂O₃ or Ru/MgO |
| Single-pass conversion | 15–25% |
| Overall conversion (recycle) | 97–99% |
| Energy (modern plants) | 28–32 GJ/tonne NH₃ |
| CO₂ intensity | 1.8–2.4 tCO₂eq/tonne NH₃ |

```python
# Equilibrium surface (T, P) scan
hbp = HaberBoschProcess()
eq_data = hbp.equilibrium_analysis(
    T_range=list(range(600, 900, 25)),
    P_range=[100, 150, 200, 250, 300],
)
# Returns {P_100bar: {temperatures: [...], x_NH3_eq: [...]}, ...}
```

### Electrochemical Nitrogen Reduction (NRR)

```python
from scenarios.electrochemical_fixation import NRRParameters, run_electrochemical_simulation

nrr = NRRParameters(
    faradaic_efficiency=0.30,   # 30% selectivity vs HER
    cell_voltage=2.5,           # V
    current_density=0.010,      # A/cm²
)
print(f"NH3 production rate: {nrr.nh3_production_rate_mol_s:.3e} mol/s")
print(f"Energy intensity: {nrr.energy_per_tonne_NH3_kwh:.0f} kWh/tonne")

# Improvement scenario
scenario = nrr.selectivity_improvement_scenario(target_fe=0.90, target_cd=0.5)
print(f"Energy with 90% FE: {scenario['energy_improved_kwh_per_tonne']:.0f} kWh/tonne")
```

### Pathway Comparison

```python
from scenarios.electrochemical_fixation import pathway_comparison

comparison = pathway_comparison()
# Returns:
# {
#   "haber_bosch":          {energy: 550 kWh/t, co2: 2.4 t/t, TRL: 9},
#   "electrochemical_nrr":  {energy: ~78k kWh/t (FE=30%), co2: 0.0},
#   "photocatalytic":       {energy: solar, co2: 0.0, TRL: 2-3},
#   "plasma_activation":    {energy: high, co2: 0.5, TRL: 4-5},
#   "biological":           {energy: moderate, co2: -0.5 (C-capture)},
# }
```

---

## API Reference

Start the API: `python main.py api --port 8000`

Interactive docs: `http://localhost:8000/docs`

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`  | `/health` | System health check |
| `GET`  | `/scenarios/list` | List all available scenarios |
| `POST` | `/simulation/run` | Execute a simulation |
| `GET`  | `/simulation/results` | List all stored results |
| `GET`  | `/simulation/results/{id}` | Retrieve specific result |
| `POST` | `/optimization/run` | Run parameter optimisation |
| `GET`  | `/optimization/results` | List optimisation runs |
| `POST` | `/sensitivity/run` | 1D sensitivity sweep |

### POST /simulation/run

```json
{
  "scenario": "haber_bosch",
  "temperature": 723.15,
  "pressure": 200.0,
  "catalyst_efficiency": 0.85,
  "simulation_time": 3600.0,
  "isothermal": true,
  "feed_ratio": 3.0,
  "inert_fraction": 0.05,
  "compute_economics": true
}
```

### POST /optimization/run

```json
{
  "scenario": "haber_bosch",
  "algorithm": "genetic",
  "objective": "max_yield",
  "temperature_range": [620.0, 820.0],
  "pressure_range": [100.0, 300.0],
  "catalyst_efficiency_range": [0.5, 1.0],
  "max_evaluations": 200
}
```

---

## Chemistry Engine

### Reaction Definition

```python
from chemistry.reaction import Reaction, StoichiometricEntry, ReactionType, SPECIES_LIBRARY

sp = SPECIES_LIBRARY

rxn = Reaction(
    name="my_reaction",
    entries=[
        StoichiometricEntry(sp["N2"], coefficient=-1.0),
        StoichiometricEntry(sp["H2"], coefficient=-3.0),
        StoichiometricEntry(sp["NH3"], coefficient=2.0),
    ],
    reaction_type=ReactionType.REVERSIBLE,
    pre_exponential=8.85e4,       # Arrhenius A
    activation_energy=170.0,      # kJ/mol
    pre_exponential_rev=4.62e13,
    activation_energy_rev=213.0,
)

# Mass conservation is enforced automatically
print(rxn)
print(f"ΔH°298 = {rxn.delta_h_standard():.2f} kJ/mol")
print(f"k_f(723K) = {rxn.rate_constant_forward(723.15):.3e}")
```

### Reaction Network

```python
from chemistry.reaction_network import ReactionNetwork

network = ReactionNetwork("MyProcess")
network.add_reaction(rxn)

state = network.make_initial_state(
    {"N2": 0.03, "H2": 0.09, "NH3": 0.001},  # mol/L
    temperature=723.15,
    pressure=200.0,
)

# Stoichiometric matrix
S = network.build_stoichiometric_matrix()

# Reaction rates
rates = network.compute_reaction_rates(state)

# dC/dt
dC = network.compute_concentration_derivatives(state)

# Heat generation (kJ/L/s)
Q = network.compute_heat_generation(state, rates)
```

### Thermodynamics

```python
from chemistry.thermodynamics import HaberBoschThermodynamics

thermo = HaberBoschThermodynamics()

# Equilibrium constant (Gillespie-Beattie)
Kp = thermo.equilibrium_constant_Kp(773.15)   # 500°C

# Equilibrium NH3 mole fraction
x_NH3 = thermo.equilibrium_mole_fraction_NH3(723.15, 200.0)

# ΔH at operating temperature
dH = thermo.heat_of_reaction_at_T(723.15)     # kJ/mol

# ΔG at operating temperature
dG = thermo.gibbs_energy_at_T(723.15)         # kJ/mol
```

---

## Simulation Engine

```python
from simulation.simulation_engine import SimulationEngine, SimulationConfig, IntegrationMethod

config = SimulationConfig(
    scenario_name="haber_bosch",
    simulation_time=3600.0,
    timestep=10.0,             # output resolution
    temperature=723.15,
    pressure=200.0,
    catalyst_efficiency=0.85,
    integration_method=IntegrationMethod.RADAU,  # stiff solver
    isothermal=True,
    rtol=1e-6,
    atol=1e-9,
    seed=42,                   # reproducible
)

engine = SimulationEngine(network, initial_state, config, catalyst)
result = engine.run(verbose=True)

# Access results
print(result.summary())
print(result.time_points[:5])
print(result.concentration_history["NH3"][:5])
print(result.conversion_history["N2"][-1])
print(result.peak_temperature)
print(result.total_heat_generated)

# Serialise
import json
with open("result.json", "w") as f:
    json.dump(result.to_dict(), f, indent=2)

# Compare multiple runs
comparison = SimulationEngine.compare([result1, result2], metric="conversion", species="NH3")
```

---

## Economics

```python
from economics.cost_model import OperatingCostModel, EnergyModel, CarbonModel, FeedstockPrices

# Cost model
prices = FeedstockPrices(
    natural_gas_usd_per_mmbtu=4.50,
    electricity_usd_per_kwh=0.07,
)
model = OperatingCostModel(prices=prices)
breakdown = model.total_cost(annual_production=500_000)
# {feedstock: 92.89, electricity: 13.0, ..., total: 280.0}

# Energy model
em = EnergyModel()
print(f"Net energy: {em.net_energy:.0f} kWh/tonne")
print(em.energy_breakdown())

# Scale energy model for a given single-pass conversion
em_low = em.scale_with_conversion(0.15)  # 15% conversion → more recycle

# Carbon model
cm = CarbonModel()
print(f"Total CO2: {cm.total_co2_equiv:.2f} tCO2eq/tonne NH3")
print(cm.emissions_breakdown())

# Green ammonia
green_cm = CarbonModel.green_ammonia(electricity_tco2_per_kwh=0.0)
print(f"Green ammonia CO2: {green_cm.total_co2_equiv:.3f} tCO2eq/tonne")

# Abatement cost analysis
abatement_cost = cm.abatement_cost(
    reduction_fraction=0.50,
    abatement_capex_musd=200.0,
    annual_production=500_000,
)
print(f"Abatement cost: ${abatement_cost:.0f}/tCO2")
```

---

## Test Suite

69 tests covering all modules:

```bash
python tests/test_suite.py
```

| Module | Tests | Coverage |
|--------|-------|----------|
| Species & NIST library | 6 | MW, Hf°, Shomate Cp |
| Reaction | 7 | Mass balance, kinetics, Kp(T) |
| Reaction Network | 5 | Stoichiometric matrix, rates, dC/dt |
| Temkin Kinetics | 4 | Rate, equilibrium P/T dependence |
| Haber-Bosch Thermodynamics | 5 | Kp, x_NH3, monotonicity, ΔH sign |
| Catalyst | 5 | Activity, sintering, poisoning |
| Simulation Engine | 5 | ODE solve, positivity, serialisation |
| Reactors | 2 | Batch step, PFR steady-state |
| Optimisation | 5 | Grid, GA convergence, gradient, sweep |
| Economics | 7 | Cost, energy, carbon models |
| Scenario: Haber-Bosch | 5 | Integration, economics, equilibrium |
| Scenario: Electrochemical | 3 | NRR params, pathway comparison |
| Process Streams | 6 | Mix, split, compressor, HX |
| Scenario Comparison | 3 | P/T monotonicity, compare method |

---

## Design Philosophy

**Anglo-Futuristic Engineering Principles:**
- Clarity over complexity — explicit naming, no magic
- Deterministic simulation loops — seeded, reproducible
- Modular chemistry ↔ process separation — swap reactions without touching reactors
- Engineering-grade naming — `delta_h_at`, `rate_constant_forward`, not `calc` or `compute2`

**Core Invariants (enforced at construction):**
- All reactions conserve mass — `Reaction.__post_init__` raises on violation
- Energy flows are always accounted for
- Outputs are traceable to inputs via `SimulationResult.metadata`
- All simulations are reproducible with `seed` parameter

---

## Dependencies

```
numpy >= 1.24
scipy >= 1.10
fastapi >= 0.104
uvicorn
pydantic >= 2.0
plotly >= 5.18
dash >= 2.14                    # dashboard only
dash-bootstrap-components       # dashboard only
requests
```

---

*AUREUM CHEM-ENGINE — built for engineers who think in reactions.*

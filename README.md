# Distribution System Optimization with PV and D-STATCOM

This Julia-based optimization framework implements an AC optimal power flow (OPF) model for a 33-node radial distribution system (12.66 kV, 1000 kVA base) using **JuMP** with the **Ipopt** solver, determining the optimal sizing of photovoltaic (PV) systems and D-STATCOM devices at fixed locations (nodes 15, 30, 32 for PV; nodes 13, 25, 30 for D-STATCOM) over a 48-hour daily profile with 33 load nodes and 32 branches. The optimization minimizes a 20-year total cost comprising operational losses at the slack bus, PV installation and maintenance costs (1036.49 $/kW capital, 0.0019 $/kWh O&M), and a non-linear D-STATCOM cost function (0.30T³ - 305.10T² + 127380T), subject to AC power flow constraints, voltage limits (0.90-1.10 pu), line current limits, and maximum device capacities (2400 kVA for PV, 2000 kVAR for D-STATCOM). The model processes per-unit system data, constructs the admittance matrix (Ybus) from branch impedances, enforces device count limits (maximum 3 units each), and computes annualized costs using discount (10%) and inflation (2%) rates over a 20-year horizon, outputting the optimal objective value and maximum line currents converted back to Amperes.

## Dependencies
- DataFrames.jl
- LinearAlgebra.jl
- JuMP.jl
- Ipopt.jl
- AmplNLWriter.jl
- Bonmin_jll.jl

## Usage
Run the script directly in Julia to execute the optimization and display the objective value and line current results.

# ACORN

This organization holds open-source tools for studying how New York State's power grid operates under different
portfolios of generation and storage, in historical weather and in simulated future climates.

At the center is [ACORN.jl](https://github.com/acorn-model/ACORN.jl) (A Climate-informed Operational Reliability
Network), an hourly production-cost model. It simulates the least-cost operation of a given portfolio through a year of
weather, which can come from any observed dataset or climate model. It reports unserved energy, generation, trade with
the neighboring grids, emissions and, as an option, prices. Most of the other repositories prepare its inputs.

**Start with the [documentation](https://acorn-model.github.io/ACORN.jl/stable/)**. ACORN.jl includes an example with
all of its inputs, which runs without the other packages.

## How the packages fit together

```mermaid
flowchart LR
    weather["Weather<br/>(observed, or from<br/>any climate model)"]
    correction["temperature-correction<br/>(for climate simulations)"]
    load["NYLoadModel.jl"]
    cf["RenewableCF.jl"]
    genx["GenX portfolio"]
    genxtools["GenXTools.jl"]
    other["Portfolio from<br/>another model"]
    acorn["ACORN.jl"]
    results["Hourly results"]

    weather --> correction
    correction -- "temperature" --> load
    correction -- "temperature" --> acorn
    weather -- "wind, sunlight" --> cf
    load -- "load" --> acorn
    cf -- "wind and solar output" --> acorn
    genx --> genxtools
    genxtools -- "units, storage, limits" --> acorn
    other -. "ACORN's input tables" .-> acorn
    acorn --> results
```

| Repository | What it does | What it gives ACORN.jl |
|---|---|---|
| [ACORN.jl](https://github.com/acorn-model/ACORN.jl) | simulates the grid's operation, hour by hour | |
| [NYLoadModel.jl](https://github.com/acorn-model/NYLoadModel.jl) | predicts hourly load from temperature, for New York's zones, ISO-NE, PJM and Ontario | load, with separate parts for electric heating and vehicles |
| [RenewableCF.jl](https://github.com/acorn-model/RenewableCF.jl) | computes hourly wind and solar output at any list of sites, from hourly weather tables made from any gridded dataset | wind and solar output, as a share of capacity |
| [temperature-correction](https://github.com/acorn-model/temperature-correction) | corrects a climate product's temperatures to the ERA5 reanalysis | zone temperatures, for the load model and, once converted, for ACORN.jl's options for outages and capacity by temperature |
| [GenXTools.jl](https://github.com/acorn-model/GenXTools.jl) | turns a portfolio from the GenX capacity-expansion model into units at ACORN.jl's buses | generators, storage and transmission limits |
| [ny-energy-transition](https://github.com/acorn-model/ny-energy-transition) | a study that runs GenX portfolios for 2040 through historical and future weather | |

ACORN.jl depends on none of the other packages. It reads its inputs from CSV files, so you can replace any package with
your own data or another tool. Hydro output and fuel prices come from outside these packages.
[Inputs](https://acorn-model.github.io/ACORN.jl/stable/inputs/) describes each file.

## Portfolios from other models

ACORN.jl does not choose what to build. A portfolio comes from another model, or from tables that you write.

| Source | Status |
|---|---|
| [GenX](https://github.com/GenXProject/GenX.jl) | available, with GenXTools.jl |
| [C4](https://github.com/NatLabRockies/C4.jl) | planned |
| Any other model, or your own portfolio | write ACORN.jl's tables of units and storage |

The GenX portfolios are for eight New York zones, and ACORN.jl's network has 46 buses, so GenXTools.jl chooses a bus for
each new plant. A package for another model has to make the same choice.

## Status

The tools are under development, and results can change between versions. A comparison of ACORN.jl's results with
historical operations is not published yet.

Please report problems in the issues of the repository concerned.

# MicroModelica model annotations

Put run settings inside `annotation(experiment(...))` in the model, before its closing `end`. The compiler uses them to generate the model and its `.ini` file.

```modelica
annotation(experiment(
  MMO_Solver=LIQSS2,
  StartTime=0,
  StopTime=10,
  Tolerance={1e-3},
  AbsTolerance={1e-6},
  MMO_Output={x},
  MMO_OutputType=CI_Sampled,
  MMO_Period={0.1}
));
```

## Integration and output

| Setting | Purpose |
| --- | --- |
| `MMO_Description` | Text description shown in simulation settings |
| `MMO_Solver` | Integration method. See the [solver identifiers](Home#integration-methods). |
| `StartTime`, `StopTime` | Start and end of the simulation interval |
| `Tolerance`, `AbsTolerance` | Relative and absolute tolerance lists, such as `{1e-3}` and `{1e-6}` |
| `MMO_Output` | Variables or array ranges to record, such as `{x, y[1:3]}` |
| `MMO_OutputType` | Output communication interval. The compiler recognizes `CI_Step`, `CI_Sampled`, and `CI_Dense`. |
| `MMO_Period` | Sampling period list for sampled output, such as `{0.1}` |
| `MMO_Scheduler` | QSS scheduling strategy. Values include `ST_Binary`, `ST_Linear`, and `ST_Random`. |
| `MMO_SymDiff` | Enables symbolic differentiation when true |
| `MMO_MinStep` | Minimum step setting |
| `MMO_ZCHyst` | Zero-crossing hysteresis |
| `MMO_DerDelta` | Increment used for numerical differentiation in QSS |
| `MMO_NodeSize` | Number of output values held in one memory-list node |
| `MMO_RandomSeed` | Integer seed for random number generation |
| `Jacobian` | Jacobian format, `Dense` or `Sparse` |
| `MMO_CVODEMaxOrder` | Maximum integration order passed to CVODE |
| `MMO_XOutput` | Set to `1` to write continuous-state values for QSS state outputs |

## Parallel QSS

| Setting | Purpose |
| --- | --- |
| `MMO_Parallel` | Enable parallel QSS with `true` |
| `MMO_LPS` | Number of logical processes |
| `MMO_PartitionMethod` | Partitioner. Values include `Metis`, `HMetis`, `Scotch`, `Patoh`, and `Manual`. |
| `MMO_DT_Synch` | Synchronization strategy, `SD_DT_Fixed` or `SD_DT_Asynchronous` |
| `MMO_DT_Min` | Synchronization interval in fixed mode or tolerance in asynchronous mode |
| `MMO_MetisSettings`, `MMO_PatohSettings`, `MMO_ScotchSettings` | Configuration lists for the corresponding partitioner |

See the [parallel air-conditioner model](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/parallel/airconds/airconds.mo) for a complete experiment block.

## Mixed QSS/BDF

| Setting | Purpose |
| --- | --- |
| `MMO_BDF_Part` | States or ranges used to select the BDF partition |
| `MMO_BDF_PDepth` | Depth used to expand the BDF partition through dependencies |
| `MMO_BDF_Max_Step` | Maximum BDF step setting |

See the [mixed-mode advection–diffusion–reaction model](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/mixed-mode/adr.mo) for an example with `MMO_Solver=LIQSS_BDF`.

## User-defined dependencies

Advanced models can supply dependency information using statement or equation annotations. Event annotations include `MMO_Event_Id`, `MMO_HD`, `MMO_HZ`, `MMO_HH`, `MMO_LHS_ST`, `MMO_LHS_DSC`, and `MMO_RHS_ST`. Equation annotations include `MMO_SD` and `MMO_SZ`. The compiler reads these annotations at their corresponding statements or equations. See the [annotated air-conditioner model](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/parallel/airconds_cont/airconds_cont.mo) and the [annotation parser](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/src/mmoc/ir/annotation.cpp).

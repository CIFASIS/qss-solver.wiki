# QSS Solver

QSS Solver simulates continuous and hybrid systems described in μ-Modelica (MicroModelica), a subset of Modelica. The MicroModelica compiler (`mmoc`) generates C code, a makefile, and simulation settings. The QSS engine runs the compiled model. You can work from the desktop GUI, VS Code, the command line, or Python.

- [Installation](#installation)
- [Quick Start](#quick-start)
- [MicroModelica Language](#micromodelica-language)
- [Integration Methods](#integration-methods)
- [Using the GUI](#using-the-gui)
- [VS Code](#vs-code)
- [Python Module](#python-module)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)
- [Examples](#examples)

## Installation

Ubuntu 24.04 and 26.04 are supported by the 6.3 source tree. For release packages, Windows 11 with WSL2, or a CMake build, see [How to install](How-to-install).

## Quick Start

Save this model as `decay.mo`. It starts at `x = 1`, integrates for 10 time units, and records `x`.

```modelica
model decay
  Real x(start = 1);
  parameter Real k = 0.1;
equation
  der(x) = -k * x;
  annotation(experiment(
    MMO_Solver=LIQSS2,
    MMO_Output={x},
    StartTime=0,
    StopTime=10,
    Tolerance={1e-3},
    AbsTolerance={1e-6}
  ));
end decay;
```

In the desktop GUI, load the file and choose **Model → Compile and Run** (F5). After the simulation, select `x` in **Plot Variables** and choose **Model → Graphics** (F8). [QSS Solver GUI](QSS-Solver-GUI)

From a shell with the [QSS Solver environment configured](Using-MMOC-from-command-line.#environment-variables), run these commands in the directory containing `decay.mo`.

```bash
"$MMOC_BIN/mmoc" decay.mo
make -f decay.makefile
./decay
```

This writes `x.dat` and `decay.log` in the current directory. The output file has time and value columns. The GUI and the repository's simulation wrapper write results under `$MMOC_OUTPUT/<model>`.

## MicroModelica Language

Models describe continuous states with `der(x)` equations, algebraic expressions with equations, and discrete changes with `when` statements in an `algorithm` section. Use `reinit` in an event handler to reset a continuous state. The bouncing-ball example shows discrete event assignments. The parallel air-conditioner model includes state resets with `reinit`. [Language specification (PDF)](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/doc/specification/mmospec.pdf) · [Bouncing-ball model](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/bball/bball_downstairs.mo) · [State reset example](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/parallel/airconds_cont/airconds_cont.mo)

Set the integration method, time range, tolerances, and recorded variables in `annotation(experiment(...))`. [Model Annotations](Model-Annotations)

## Integration Methods

Set `MMO_Solver` using the identifiers below. The compiler defaults to `LIQSS2` when the annotation is omitted.

| Family | `MMO_Solver` values |
| --- | --- |
| Quantized State Systems | `QSS1`, `QSS2`, `QSS3`, `QSS4` |
| Linearly implicit and modified linearly implicit QSS | `LIQSS1`, `LIQSS2`, `LIQSS3`, `mLIQSS1`, `mLIQSS2` |
| Mixed QSS/BDF | `LIQSS_BDF` |
| Other quantized methods | `CQSS1`–`CQSS3`, `CHEQSS1`–`CHEQSS3`, `EQSS1`–`EQSS3` |
| Classic time-stepping | `DASSL`, `DOPRI`, `CVODE_AM`, `CVODE_BDF`, `IDA` |

Compare methods on the same model using its output trajectories and simulation log. See the [solver annotation implementation](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/src/mmoc/ir/annotation.cpp).

## Using the GUI

The Qt desktop GUI edits μ-Modelica files, imports SBML, configures runs, displays compiler messages and simulation logs, and plots recorded trajectories. [QSS Solver GUI](QSS-Solver-GUI)

## VS Code

The extension uses the repository's command-line tools to compile and run models. Use **QSS Solver: Run...** to set experiment options and start a simulation, then choose variables in **Simulation Results** and run **QSS Solver: Plot Results**.

Build and install the extension from its source directory. Packaging requires Node.js 20 or newer.

```bash
cd src/vscode-extension
npm install
npx @vscode/vsce package --allow-missing-repository
```

In VS Code, choose **Extensions → … → Install from VSIX...**, select the generated file, and reload the window. The extension's directory settings default to paths relative to the workspace root. Open the solver checkout as your workspace or configure `qssSolver.dirs.*` to point to the solver's directories. [Extension setup and settings](https://github.com/CIFASIS/qss-solver/tree/qss-solver-dev/src/vscode-extension#readme)

## Python Module

The repository includes `qss_solver` under `src/python`. The GUI and VS Code provide Python consoles. For a standalone script, configure the [solver environment](Using-MMOC-from-command-line.#environment-variables), install `libconf` in a Python virtual environment, and add `$MMOC_SRC/python` to `PYTHONPATH`.

```python
from qss_solver import results, simulate

if simulate.compile_model("lotka_volterra") and simulate.execute_model("lotka_volterra"):
    print(results.output_files("lotka_volterra"))
```

`qss_solver.model` provides helpers for experiment annotations, model parameters, and generated configuration files. Its setters write to disk. Pass the model's basename to `results.output_files` so it can locate `$MMOC_OUTPUT/<model>`. [Python API reference](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/src/python/qss_solver/PYTHON_API_DOCUMENTATION.md)

## Advanced Features

- **Parallel QSS.** Set `MMO_Parallel=true`, `MMO_LPS`, and `MMO_PartitionMethod` in the model. The parallel air-conditioner example shows partitioning and synchronization settings. [Model Annotations](Model-Annotations#parallel-qss) · [Parallel examples](https://github.com/CIFASIS/qss-solver/tree/qss-solver-dev/models/parallel)
- **External C functions.** Declare an `external "C"` function and use function annotations such as `Library`, `LibraryDirectory`, `Include`, and `IncludeDirectory` as needed. The bundled packages show how to expose C helpers. [MicroModelica packages](https://github.com/CIFASIS/qss-solver/tree/qss-solver-dev/packages)
- **retQSS.** The optional 6.3 library adds geometry queries and particle tracking to sequential QSS simulations. [Build and run retQSS models](How-to-install#optional-retqss-support)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `mmoc` reports a model error | Check the reported source location and compare the construct with the μ-Modelica language specification. For imported packages, check `MMOC_PACKAGES` and any `--include` directories. |
| `make` cannot find headers or libraries | Verify `MMOC_ENGINE`, `MMOC_INCLUDE`, and `MMOC_LIBS` point to the same solver installation. With 6.3, generated makefiles link against BLAS and LAPACK. |
| No trajectory files appear | Check the simulation log, the time range, and `MMO_Output`. Look in the run directory for a direct launch or `$MMOC_OUTPUT/<model>` for a GUI or wrapper run. |
| The packaged GUI cannot load `libqtermwidget5.so.0` | Launch it through the package's `run.sh`, which sets the path for the bundled library. [Installation instructions](How-to-install#ubuntu-release-package) |

For a reproducible issue, include the solver version, model, command or GUI action, and compiler or simulation log. [Report an issue](https://github.com/CIFASIS/qss-solver/issues)

## Examples

| Model | What it demonstrates |
| --- | --- |
| [Lotka–Volterra](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/lotka_volterra/lotka_volterra.mo) | Array-valued states and an output range |
| [Bouncing ball](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/bball/bball_downstairs.mo) | Event-driven switching between contact and free flight |
| [Advection](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/advection/advection.mo) | A spatially discretized equation with indexed states |
| [Buck converter](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/converters/buck.mo) | Switching events in a power circuit |
| [Parallel air conditioners](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/parallel/airconds/airconds.mo) | Logical processes and synchronization settings |
| [Mixed-mode advection–diffusion–reaction](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/models/mixed-mode/adr.mo) | Selecting states for a BDF partition |

[Model directory](https://github.com/CIFASIS/qss-solver/tree/qss-solver-dev/models) · [Publications and changelog](https://github.com/CIFASIS/qss-solver#readme)

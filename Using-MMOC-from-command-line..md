# Using MMOC from the command line

## Environment variables

For the package's working copy, or a source checkout at `~/qss-solver`, load the provided settings from its `bin/` directory.

```bash
cd ~/qss-solver/bin
source ./exportvars.sh
```

For a checkout in another location, run this from its root. Keep these variables in the same shell as the build and simulation commands.

```bash
export MMOC_PATH="$PWD"
export MMOC_SRC="$MMOC_PATH/src"
export MMOC_BIN="$MMOC_PATH/bin"
export MMOC_LIBS="$MMOC_PATH/lib"
export MMOC_LIBRARIES="$MMOC_LIBS"
export MMOC_ENGINE="$MMOC_SRC/engine"
export MMOC_INCLUDE="$MMOC_SRC/usr/include"
export MMOC_PACKAGES="$MMOC_PATH/packages"
export MMOC_MODELS="$MMOC_PATH/models"
export MMOC_BUILD="$MMOC_PATH/build"
export MMOC_OUTPUT="$MMOC_PATH/output"
```

`MMOC_PACKAGES` locates imported μ-Modelica packages. The generated makefile uses `MMOC_PATH`, `MMOC_ENGINE`, `MMOC_INCLUDE`, and `MMOC_LIBS` to find the solver sources, headers, and libraries. The wrappers also use `MMOC_BIN`, `MMOC_BUILD`, and `MMOC_OUTPUT`. [Environment script](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/bin/exportvars.sh)

## Compile and run directly

From a writable directory containing `model.mo`, generate the simulation sources and settings, build the executable, and run it.

```bash
"$MMOC_BIN/mmoc" model.mo
make -f model.makefile
./model
```

The executable uses `model.ini` in the working directory and writes trajectories and its log there. Supply a separate output directory with `-o` by passing a file stem, such as `-o build/model`, after creating `build/`. Build and run the generated model from that directory.

## Use the build and output directories

The repository wrappers compile into `$MMOC_BUILD/<model>` and simulate in `$MMOC_OUTPUT/<model>`. Pass the model's basename without `.mo` as the first argument. The second argument to `compile.sh` is the directory containing the source file.

```bash
"$MMOC_BIN/compile.sh" lotka_volterra "$MMOC_MODELS/lotka_volterra"
"$MMOC_BIN/simulate.sh" lotka_volterra false
```

`false` selects sequential output handling in the wrapper. For parallel QSS, configure the model's [parallel annotations](Model-Annotations#parallel-qss) before compilation and use `true` in the simulation wrapper so it can combine discrete outputs.

## Compiler flags

Run `"$MMOC_BIN/mmoc" --help` to see the available options in your build.

| Option | Purpose |
| --- | --- |
| `-o <stem>`, `--output <stem>` | Set the generated files' base path |
| `-s`, `--settings-only` | Generate only the `.ini` settings file |
| `-i <path>`, `--include <path>` | Add a directory to the compiler's package search |
| `-f`, `--force` | Force external packages to be recompiled |
| `-r`, `--replace-algs` | Replace algebraic variables in scalar models |
| `-d <flag>`, `--debug <flag>` | Add simulation logging for the named debug option |

## Debugging

Repeat `-d` to enable multiple debug options. Build and run the simulation to produce the debug log.

```bash
"$MMOC_BIN/mmoc" -d SD_DBG_InitValues -d SD_DBG_StepInfo model.mo
make -f model.makefile
./model
```

| Debug option | Information written |
| --- | --- |
| `SD_DBG_InitValues` | Initial state and derivative values |
| `SD_DBG_StepInfo` | Simulation step times and changed variables or events |
| `SD_DBG_VarChanges` | State changes and event-handler execution counts |
| `SD_DBG_Memory` | Memory footprint |
| `SD_DBG_Dt`, `SD_DBG_ExternalEvent`, `SD_DBG_Synchronize`, `SD_DBG_WaitFor` | Parallel simulation timing, external events, and synchronization |
| `SD_DBG_Weights` | Weight data for semi-static partitioning. Also enables `SD_DBG_VarChanges`. |

[Compiler option handling](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/src/mmoc/main.cpp) · [Debug flag implementation](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/src/mmoc/util/compile_flags.cpp)

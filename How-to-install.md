# How to install QSS Solver

## Ubuntu release package

Download the amd64 package for your Ubuntu version from [GitHub Releases](https://github.com/CIFASIS/qss-solver/releases). The 6.3 packaging configuration uses these filenames.

| Ubuntu | Package filename |
| --- | --- |
| 24.04 | `qss-solver-X.Y.Z.deb` |
| 26.04 | `qss-solver-X.Y.Z-u26.deb` |

If your release has no matching package, use the source build below. From the directory containing the downloaded package, replace `X.Y.Z` with the version you downloaded and use the matching filename with `apt`, which resolves package dependencies.

```bash
sudo apt install ./qss-solver-X.Y.Z.deb
cd /opt/CIFASIS-CONICET/qss-solver/bin
./run.sh
```

Run `run.sh` from its own directory. On first launch it creates a working copy in `~/qss-solver`. A new terminal can pick up the environment configured by the launcher. [Command-line environment](Using-MMOC-from-command-line.#environment-variables)

## Windows 11 with WSL2

Install the Linux package inside Ubuntu under WSL2. Run `wsl -l -v` in PowerShell to check that Ubuntu uses version 2. If the GUI does not appear, run `wsl --update` and `wsl --shutdown` in PowerShell, then reopen Ubuntu and try the launcher again.

Copy the downloaded package into your Ubuntu home directory and follow the Ubuntu package instructions there. Keep builds and models on the Linux filesystem, for example under `~/qss-solver/models`. To open that directory from Windows, use `\\wsl$\Ubuntu\home\<linux-user>\qss-solver\models` in File Explorer, substituting your Ubuntu distribution name if needed.

## Build from source

The following instructions target the repository's 6.3 source tree on Ubuntu 24.04 or 26.04. Run them from the checkout root.

```bash
sudo apt update
sudo apt install build-essential bison++ cmake gfortran gnuplot \
  libblas-dev liblapack-dev libboost-dev libcln-dev libconfig-dev \
  libginac-dev libgsl-dev libmetis-dev libsbml5-dev libscotch-dev \
  libsuitesparse-dev pkgconf python3 python3-venv qtbase5-dev \
  qtbase5-dev-tools rapidjson-dev
sudo apt install ./src/mmoc/3rd-party/flex/flex-old.deb
```

On Ubuntu 24.04, the build workflow also installs `libatlas-base-dev`. Ubuntu 26.04 uses the BLAS and LAPACK development packages above.

```bash
cmake -S src -B src/build
cmake --build src/build
cmake --install src/build
```

The install places the executables in the checkout's `bin/` and static libraries in `lib/`. See the [command-line setup](Using-MMOC-from-command-line.#environment-variables) to point the tools at this checkout. For the source-built GUI, follow the [launch instructions](QSS-Solver-GUI#launch).

## Optional retQSS support

retQSS is a geometry and particle-tracking library for sequential QSS simulations. Install CGAL 5.0 or later, GMP, and MPFR to build the library and its domain helpers.

```bash
sudo apt install libcgal-dev libgmp-dev libmpfr-dev
cmake -S src -B src/build -DQSS_ENABLE_RETQSS=ON
cmake --build src/build
cmake --install src/build
```

| `QSS_ENABLE_RETQSS` | Behavior |
| --- | --- |
| `AUTO` (default) | Builds retQSS when all three dependencies are found |
| `ON` | Requires all three dependencies and fails if one is missing |
| `OFF` | Skips retQSS |

Set `-DQSS_RETQSS_DEBUG=ON` when configuring to enable retQSS debug traces. The build installs `libretqss.a` and the domain helper libraries. Their μ-Modelica packages, including `retQSS.mo`, are in `packages/`.

To run a retQSS model that loads `geom/<file>.vtk`, compile and launch it from the directory containing its geometry. For example, if your distribution includes the `bouncing_ball` example, run the following from its directory after loading the [solver environment](Using-MMOC-from-command-line.#environment-variables).

```bash
"$MMOC_BIN/mmoc" bouncing_ball.mo
make -f bouncing_ball.makefile
./bouncing_ball
```

For the GUI, copy the model's `geom/` directory to `$MMOC_OUTPUT/<model>/geom` before running. [Repository installation notes](https://github.com/CIFASIS/qss-solver/blob/qss-solver-dev/README.md#retqss-optional)

# Using QSS Solver GUI

## Launch

For a package installation, start with the [package launcher](How-to-install#ubuntu-release-package).

After a source build, load the [solver environment](Using-MMOC-from-command-line.#environment-variables). The desktop runner uses the bundled `khmetis` helper and Qt terminal widget library. From the checkout root, set up the helper and launch the built executable.

```bash
install -m 755 src/engine/3rd-party/partitioners/hmetis/khmetis "$MMOC_BIN/khmetis"
mkdir -p "$MMOC_BUILD" "$MMOC_OUTPUT"
export LD_LIBRARY_PATH="$MMOC_SRC/gui/3rd-party/qtermwidget-1-0.14.1/usr/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
cd "$MMOC_BIN"
./qss-solver
```

The `khmetis` setup also applies to source builds that use `simulate.sh` through Python or VS Code.

## Load or create a model

Use **File → Load** to open a `.mo` file, or **File → New** to create one. Save new models with the `.mo` extension. For an SBML XML file, choose **File → Import SBML file**. The translator places the generated model under the configured models directory.

![Model editor with a loaded MicroModelica model](https://github.com/user-attachments/assets/2e548f6b-6f56-4e0f-9085-46b4da983c2f)

## Compile and run models

1. Select the model and choose **Model → Compile and Run** (F5).
2. In **Simulation Settings**, choose the integration method, start and stop times, relative and absolute tolerances, and output variables. These settings are written to the model's [experiment annotation](Model-Annotations).
3. Confirm the settings to generate and build the model and start the simulation. Follow the **Messages** pane for compiler and runtime diagnostics. **Model → Abort** (F6) stops the current operation.

**Model → Run** (F9) can update settings and reuse an existing build. Use **Compile and Run** after changes to equations, event handlers, or code-generation settings such as the solver or output variable list.

![Simulation Settings dialog](https://github.com/user-attachments/assets/6ed5a5b2-6647-48bd-8246-95b0fc2a4814)

## View simulation logs and plot results

- **Model → Log** (F7) opens the simulation log. Use **File → Settings** to configure debug flags and enable debug in the **Simulation Settings** dialog for a diagnostic run.
- In **Plot Variables**, check the trajectories you want to see and choose **Model → Graphics** (F8). The GUI can launch Gnuplot or use the configured Python plotting script.
- With default directory settings, results are in `$MMOC_OUTPUT/<model>`. The `.dat` files contain trajectories and the `.log` files contain simulation statistics and diagnostic output.

## Application settings

Use **File → Settings** to configure model, build, and output directories, tool commands, and compiler or debug flags. The **Help** menu links to the language specification and component documentation.

![QSS Solver application settings](https://github.com/CIFASIS/qss-solver/assets/23533162/37b86c9b-2305-4531-9a35-44e99f7c694c)

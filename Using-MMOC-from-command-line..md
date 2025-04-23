# Compiler Flags
## Environment Variables

Both the GUI and MicroModelica compiler use environment variables for the 

# Commands
## Debugging Options
  * Enable All: Enable all the debug flags.
  * Dt: Log dt parameter changes in parallel simulations.
  * External Events: Log step information for each external event in parallel simulations.
  * Initial Values: Log the simulation initialization, including initial state and state derivatives values.
  * Memory: Log memory footprint.
  * Sinchronize: Output synchronization information in parallel simulations.
  * Step Information: Log for each simulation step:
                       ** The step time
                       ** The type and index of the variable that changes
  * Variable Changes: Log the model's state variable changes and the number of handler executions for each event defined in the model.
  * Waiting Time: Log synchronization information in parallel simulations.
  * Generate Weights File: Save all the variables changes information into a binary file, useful for semi-static partitioning of parallel simulations. This option implies Variable Changes.

## Additional Compiler Options:
  * -e, --external-structure-file <file> Read model incidence matrices from <file>.
  * -f, --force Force external package compilation.
  *-i <path>, --include <path> Include <path> in the library path search.          
  * -o <file>, --output <file> Sets the output to <file>
  * -s, --settings-only Generate only the settings (.ini) file.



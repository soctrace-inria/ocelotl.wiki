## Installation

### Dependancies

Compile and install following libraries:

lpaggreg (https://github.com/dosimont/lpaggreg)

lpaggregjni (https://github.com/dosimont/lpaggregjni)

For lpaggregjni, you must set `configuration` variables `TARGET_PACKAGE` and `OUTPUT_DIRECTORY` with these values:

`TARGET_PACKAGE=fr.inria.soctrace.tools.ocelotl.core.lpaggreg.jni`
`OUTPUT_DIRECTORY=[...]/ocelotl/fr.inria.soctrace.tools.ocelotl.core/src/fr/inria/soctrace/tools/ocelotl/core/lpaggreg/jni/`

### FrameSoC Framework

FrameSoC framework is not released yet. You should contact the responsibles of the SoC-Trace project to obtain a pre-release version.
http://www.minalogic.org/TPL_CODE/TPL_PROJET/PAR_TPL_IDENTIFIANT/2717/99-embedded-electronics-nanoelectronics-technology.htm#.Uoz8RJzuIic

### Import Ocelotl Project in Eclipse

We describe the protocol for Eclipse Kepler Release. For other releases, adaptation may be necessary.

Once you have configured Eclipse with FrameSoC (or get a stand-alone version of FrameSoC), you have to import all the projects contained in Ocelotl repository:
_File > Import > Existing Projects into Workspace_

## Initialization

1. Launch the FrameSoC perspective: _Windows > Open Perspective > FrameSoC_
2. Initialize the system: _FrameSoC > Management > Initialize System_ and follow the instructions.
3. Add the analysis tools: _FrameSoC > Management > Manage Tools_ and actualize tool list.

## Launch Ocelotl

After importing at least one trace in FrameSoC (see PajeTraceManager Wiki for an example with Pajé traces), launch Ocelotl analysis tool:
_FrameSoC > Trace Analysis > Launch Analysis Tool_ and select Ocelotl. No argument is required.

## How to Analyze a Trace with Ocelotl

### Trace Format Compatibility

For the moment, only Pajé trace files are compatible with Ocelotl. An Pajé trace importer is provided in the Ocelotl project (see the related Wiki). A generic module will be available soon for basic analysis of other trace formats. It will be also possible to add its own analysis modules for extern trace formats and other analysis types.

### Configure Analysis Parameters

1. **Select a trace** with the dedicated combo box. If a trace has been imported after Ocelotl is launched, you can actualize trace list with button refresh. Next combos will be available after trace selection.
2. **Select a Time Aggregation Operator**. This operator will compute a microscopic model of the trace by a time slicing operation. Several operators are available:
    * Pajé format compatible operators:
        1. **State Sum**: this operator computes a two dimensional matrix where metric is the activity time of each EventProducer by time slice. It is only compatible with PajeSetState events. Once selected, a _settings_ window opens. You need to specify these event types in _State Event Types_ list of this dialog box, and what states are considered as _inactive_ by setting related value in _IDLE states_ list.
        2. **State Sum (normalized)**: same than State Sum, but values are normalized
        3. **State Sum Type**: same than State Sum, but this time, generated matrix is tri-dimensional and state different values forms this new dimension. Specifify _inactive_ states is not mandatory anymore, but stays possible to remove event values that does not interest the analyst. Careful: microscopic model size depends of state value number, and can increase much computation time and memory utilization if they are too numerous. In the case where computation is too long, you should decrease EventProducer or time slice number (tuning of these parameters is explained in following steps)
        4. **State Sum Type (PushPop)**: same than State Sum Type, but compatible with PajePushState and PajePopState events. Should be used if the user does not know trace contents.
3. Select a Space Aggregation Operator. This operator enable to choose different kind of representations of the trace. Their availability depends of which Time Aggregation Operator is selected.
    1. No aggregation: represents the trace with aggregated parts, without displaying information inside each aggregate
    2. State distribution: shows, for each aggregate, the state proportion: this metric is calculated by summing state values of all EventProducers involve in the aggregation, and represented with an area chart.
Values that are too weak to be represented are aggregated. Content of each area is shown with a tool tip by hovering the mouse over it.
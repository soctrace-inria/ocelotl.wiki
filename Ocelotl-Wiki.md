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


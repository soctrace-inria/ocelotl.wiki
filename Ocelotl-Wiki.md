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

FrameSoC provides an Eclipse perspective.

### Import Ocelotl Project in Eclipse

We describe the protocol for Eclipse Kepler Release. For other releases, adaptation may be necessary.

Once you have configured Eclipse with FrameSoC, you have to import Ocelotl Project:
_File > Import > Existing Projects into Workspace_

## Initialization

Launch the FrameSoC perspective 
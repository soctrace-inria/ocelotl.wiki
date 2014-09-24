### Dependencies

Compile and install following libraries:

lpaggreg (https://github.com/dosimont/lpaggreg)

lpaggregjni (https://github.com/dosimont/lpaggregjni)

For lpaggregjni, you must set variable `TARGET_PACKAGE` in `configuration` file with this value:

`TARGET_PACKAGE=fr.inria.soctrace.tools.ocelotl.core.timeaggregmanager.jni`

### Framesoc Framework

For information about how to configure a Framesoc working environment, visit the [Framesoc](https://github.com/generoso/framesoc/) project page.

### Import Ocelotl Project in Eclipse

We describe the protocol for Eclipse Kepler Release. For other releases, adaptation may be necessary.

Once you have configured Eclipse with Framesoc (or get a stand-alone version of Framecoc), you have to import all the projects contained in Ocelotl repository:
_File > Import > Existing Projects into Workspace_

### Initialization

1. Launch the Framesoc perspective: _Windows > Open Perspective > Framesoc_
2. Initialize the system: _Framesoc > Management > Initialize System_ and follow the instructions.
3. Add the analysis tools: _Framesoc > Management > Manage Tools_ and actualize tool list.

### Launch Ocelotl

After importing at least one trace in Framesoc (see PajeTraceManager Wiki for an example with Pajé traces), launch Ocelotl analysis tool:
_Framesoc > Trace Analysis > Launch Analysis Tool_ and select Ocelotl. No argument is required.

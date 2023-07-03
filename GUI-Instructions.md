# Graphical User Interface Usage

![image](https://github.com/eduece99/CheMCS_Suite/assets/37003581/99f10576-fcf7-47b3-8360-8f3b6818fa3b)

## Overview

In contrast to the Command Line Interface (CLI), the GUI can be used to load a small number of molecules you wish to calculate MCSs for, and display in a tabular format for convenient eye comparisons.

Standard mode of usage, is to specify on the **Input** tab the paths to your reference and database molecules.  Choose your preferred MCS settings on the **MCS** tab (if you do not wish to use default), then go back to the **Input** tab and click **load molecules.**  


### Outputs

The GUI allows users to output their data either as a table, or as images.  

For image output, all the MCS pairs computed are outputted as one image, in contrast to the CLI which outputs each MCS molecule pair as a separate image.  Specify the output location path and click **Render to...** to export.  Currently, only PNG format has been tested.

Table output exports all pairwise comparisons in a comma separated value format (CSV).  Reference and Database molecule names (if provided) are exported, along with MCS SMARTS and a series of similarity and MCS statistics.


### MCS Settings

Please read the CLI instructions for more detailed information.


## Limitations

* Windows Look and Feel currently defaults to Java Metal
* Not currently parallel process-compatible
* Capped at 5 reference molecules, and 100 database molecules, though these can of course be changed in the source code.   
* Only comma-separated tabular outputs are currently supported, not .xls or other spreadsheet formats
* No support for streaming input, thus not memory optimised.

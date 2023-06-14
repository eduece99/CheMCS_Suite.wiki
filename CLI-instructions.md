# About

Seeing as not everyone would wish to use the source code, an executable jar was created to showcase the algorithms and their basic usage.  

The CLI jar (Command Line Interface) is intended to be used to cross-compare two files - "reference" and "database" molecules.   


## Installation

Easiest thing to do is to download a .jar file release and execute it via the command line/shell.  Releases are here:

https://github.com/eduece99/CheMCS_Suite/releases/tag/CLI

Alternatively you can compile from the source.  The project was built in maven, which is recommended to make building easier and to manage dependencies.


## Example

Navigate to the directory where the jar file in question has been created (via Maven) and execute

```
java -jar Java_MCS_algorithms-1.0.0-jar-with-dependencies.jar  reference_molecules_file database_molecules_file 
```

Where the molecule files are either .smi (SMILES) or .sdf formats.


This produces an about which looks like

```
C(Cc)NC.N(C)CC.cn[c][c]n
MCS calculation time (ms): 137

C(CN(c)C)N.CCc1[c][c][c][c][c]1
MCS calculation time (ms): 50

CCNcn[cH].C(Cc1[c][c][c][c][c]1)NCC.[cH][c][c][c]c.c(nC)c
MCS calculation time (ms): 82

```

Yielding for each comparison an MCS (in SMARTS format) and the time taken to calculate.  Additional outputs can be calculated per comparison.


## CLI options

### Algorithm 
`-a` - algorithm name.  Defaults to `Depolli_dMCES`, which for calculating the dMCES is the fastest algorithm available.  By contrast, if one wants the cMCES then `fMCS` is the recommended option.  Both of these are fast exact algorithms which when ran to completion are guaranteed to find a maximal solution.  The term "maximal" is chosen here as there can be multiple MCSs for a given comparison, though the "best" one is subjective depending on the use case and is not covered in the scope of this project.

Rarely will one require settings other than these.  However, for reference all options are these:

* CDKMCS,
* VFLibMCS,
* MCSPlus,
* consR_dMCES,
* BK_dMCES,
* BK_cMCES,
* CP_dMCES,
* RASCAL_dMCES,
* Depolli_dMCES,
* kCombu_dMCES,
* kCombu_cMCES,
* fMCS

There were options for using the ChemAxon MCS algorithm, though these are currently disabled. 


### Image Output

`-i` - Image output.  Specify a path to a .png file. This will output a .png file with the rX_dY suffix, where X and Y are the respective indices of the molecules in the reference and database files respectively.   

For example - `java -jar Java_MCS_algorithms-1.0.0-jar-with-dependencies.jar  ../data/input/chembl751606.smi ../data/input/aid466_decoys_5.smi -i ../data/output/chembl751606_aid466_decoys.png `

This option uses CDKDepict to represent the MCS between the pair of molecules, where the edges are highlighted in red like so:

![chembl751606_aid466_decoys_r1_d3](https://github.com/eduece99/MCS_Suite/assets/37003581/71b2944e-cc9d-4bfc-91e0-70bcefcfa389)


### Topological Distance Limit

`-d` - maximum number of bonds allowed between two pairs of bonds, between the pair of molecules.  A smaller value will simplify the calculation and yield an MCS which is more relevant for a geometric alignment. For "flexible" molecules (few ring systems and mainly single bonds) this is less appropriate, and less relevant for symmetric molecules which are connected by a flexible core.  

To show an example, consider the example above from the image option output under default settings, with a distance constraint of 2 bonds:

![chembl751606_aid466_decoys_r1_d3](https://github.com/eduece99/MCS_Suite/assets/37003581/71b2944e-cc9d-4bfc-91e0-70bcefcfa389)

On using a constraint of 99 (to yield a non topologically constrained MCS), the result is so:

![chembl751606_aid466_decoys_t99_r1_d3](https://github.com/eduece99/MCS_Suite/assets/37003581/0d3866cf-a69c-43ac-a332-88a51d6aa256)

A bigger MCS is not always better.  Knowledge of the compounds being compared (especially when concerning virtual screening) should be considered.


Consider a more detailed example to show how the constraint works:

<!-- ![image](https://github.com/eduece99/MCS_Suite/assets/37003581/c8fc928c-31ae-4149-bcb5-82301dc69862) -->

![image](https://github.com/eduece99/CheMCS_Suite/assets/37003581/421e4762-2927-4f35-afaa-a152326f4b38)


This figure depicts a MCS with no topological constraints.  Between the two molecules, the scarlet bonds correspond to each other within the MCS, as do the red bonds respectively.  In the first molecule, the topological distance between the red and scarlet bonds is 3, whereas in the second it is 1.  Thus, the topological distance difference is 2.  If the distance constraints were less than 2, then these bonds would not be allowed to match in this MCS.  

With the same molecules, here is an MCS with a topological distance difference constraint of 0:

<!-- ![image](https://github.com/eduece99/MCS_Suite/assets/37003581/d2a023d3-3486-4263-a261-958081ced15d) -->
![image](https://github.com/eduece99/CheMCS_Suite/assets/37003581/20e2fde7-e0ea-4c74-93d3-21365efa336e)
  



### Time Limit

`-t` - Maximum time allocated to a pair of molecules for MCS calculation, in milliseconds.  Defaults to 10 000 ms.

### Help

`-h` - Use to yield condensed instructions for how to use the jar file




## Future additions

* Allowing piping of database molecules into the jar
* direct input of SMILES as opposed to just files
* tabular formatting of results
* Threading support
* Similarity coefficients
* GUI to display MCS across multiple compounds
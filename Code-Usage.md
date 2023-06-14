## SimilarityComparator

This class is a convenience interface provided to access MCS and MCS-similarity calculations.  Import as so:
```java
import org.cisrg.mapping.SimilarityComparator;
import org.cisrg.mapping.ExtendedAlgorithm;
```

### Setup

To set up for MCS calculation, execute this code:

```java
boolean bondWeightFlag = false;  // assign weights to matched bonds in MCS
boolean bondTypeFlag = true;  // set True to make bond labels match, otherwise bond labels are ignored
boolean ghostSubstructures = false;  // not currently used
boolean detailedGhostInfo = false;  // not currently used
boolean raymondHeuristics = false;  // set true to enable Raymond heuristics to reduce search space
boolean ringHeuristics = false;  // set true to enable ring matching constraints, also to reduce search space
int topologicalDistanceLimit = 4;  // see CLI instructions -d option for info
int timeLimit = 10000;  // milliseconds
ExtendedAlgorithm algorithm = ExtendedAlgorithm.Depolli_dMCES;

SimilarityComparator simHub = new SimilarityComparator(
				null, bondWeightFlag, ghostSubstructures, algorithm, 
				raymondHeuristics, ringHeuristics, topologicalDistanceLimit, timeLimit, detailedGhostInfo
);
```

### Execution

This can then be used to trigger an MCS calculation between two predefined molecules (CDK IAtomContainer) : 

```java
simHub.calculateSimilarity(refMol, dbMol );
```

The MCS can be extracted in SMARTS format with `simHub.mcsSMARTS` and the time (in milliseconds) with `simHub.mcsExecTime`

The Tanimoto similarity can be accessed with `simHub.tanimoto` .  The Tversky similarity can be accessed with `simHub.tversky` though with a substructure weighting of 0.9 and a superstructure weighting of 0.1.

### Bond maps

If you wish to access the bonds in the first reference molecule  

``` java
sh.bondMaps.get(0).keySet()
```

Likewise for the first database molecule

```java
sh.bondMaps.get(0).values()
```
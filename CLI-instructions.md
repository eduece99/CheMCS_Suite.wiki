# About

Seeing as not everyone would wish to use the source code, an executable jar was created to showcase the algorithms and their basic usage.  

The CLI jar (Command Line Interface) is intended to be used to cross-compare two files - "reference" and "database" molecules.   


## Example

Navigate to the directory where the jar file in question has been created (via Maven)

```
java -jar Java_MCS_algorithms-1.0.0-jar-with-dependencies.jar  reference_molecules_file database_molecules_file 
```



## Future additions

* Allowing piping of database molecules into the jar
* direct input of SMILES as opposed to just files
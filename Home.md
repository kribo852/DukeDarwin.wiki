Welcome to the GeneticFramework wiki!


## To run an existing project:

Compile $javac Main.java Lifeform.java Habitat.java (and maybe HighEndHabitat.java) and a selected Lifeform "X".

Run $"java Main "X""

To run a Kotlin Lifeform:

Compile $kotlinc Starter.kt Main.java Lifeform.java Habitat.java "X"

Run $kotlin StarterKt KotlinLife

## Common mistakes creating a Lifeform:
Shallow copying of genes between organisms. A shallow copy of a gene to a new genome, then mutating it destroys the gene in the original organism. This makes the evolution process impossible. 


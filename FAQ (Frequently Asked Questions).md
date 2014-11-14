# FAQ for ADAM

Outlining some questions here, that we've heard people ask before -- feel free to add an answer, or add more questions.

## High-level Questions

### What is ADAM? 

ADAM is a project to rewrite common or useful bioinformatics methods, algorithms, and tools as transformations that can be run efficiently on Apache Spark.  

It also contains definitions of data models for standard bioinformatics and genomics data types (reads, variants, genotypes, genome annotations) in a language called Avro; these data models are used in ADAM, but can also be used to generate serialization and de-serialization methods and classes in other programming languages, making it easy to exchange genomic data and rendering the definition of new file formats unnecessary.

### How do I install ADAM? 

If you're using ADAM as a library, probably the easiest way to "install ADAM" is by referencing the [artifacts in Maven Central](http://search.maven.org/#browse%7C1316433577) and importing them using a Maven-compatible dependency management mechanism (e.g. Maven or Ivy). 

If you want to extend or incorporate ADAM into a custom project, or write a new ADAM module or transformation, you should start by cloning the [primary ADAM repository](https://github.com/bigdatagenomics/adam).

### Do I need a Spark cluster to run ADAM commands? 

### Do I need to run HDFS with ADAM? 

### What file formats can ADAM read? 

### Where are the ADAM data models? 

### What is Parquet? How is it related to [bioinformatics file format]? 

### How do I convert a file to Parquet? 

### What's the relationship between ADAM and Avocado? 

### What coordinate conventions does ADAM assume? 

## Technical Questions

### What is ```ReferenceMapping```? Why is it there? 

### What's the difference between a 'model' class and a schema defined in Avro? 

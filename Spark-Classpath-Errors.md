<a name="avro_generic_record" />
# Avro GenericData ClassCastException

This error indicates that the type was not referenced from the classpath provided for the JVM. In this case, the Avro deserializer returns a GenericData$Record instead of the specific type that was provided. An example of this error:
    java.lang.ClassCastException: org.apache.avro.generic.GenericData$Record cannot be cast to edu.berkeley.cs.amplab.adam.avro.ADAMRecord

If this is occurring on the Spark cluster, the ```SPARK_CLASSPATH``` variable may not be set properly in the environment. This should be set to a location that is known to contain the jar on all of the nodes in the cluster.
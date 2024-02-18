# Csv compiler user manual

This is a programmers guide for using the csv compiler in client applications.

# Philosophy

Csv-compiler is designed to convert delimited data into pojos for processing with the minimum of effort and code. Each
record from the source will be converted into a pojo instance, client applications consume the instances as a stream of
events. Clients access the stream of pojos via an iterator, Consumer or java.util.stream.Stream. A pojo is a plain old
java object the user defines.

Class level annotations mark the pojo class as requiring a marshaller, the Csv-compiler annotation processor generates
marshallers at build time. Moving the marshaller generation to a build time operation decreases runtime resource 
consumption and latency. An added benefit is Cvs-compiler applications are compatible with ahead of time compilation 
tools as all the code is statically generated.

To reduce code bloat lombok is supported.

# Getting started

A simple example to demonstrate the use of csv compiler in applications requires the following steps

1. Add CVS compiler dependencies to you project.
2. Create a java bean with getters and setter for persistent properties
3. Add a `@CSVMarshaller` annotation to the java bean source file
4. Load marshaller using `RowMarshaller.load([Bean.class])`
5. Stream from a reader or a String into the loaded RowMarshaller, add stream logic to process marshalled instances
   `.stream([Reader|String])`

## JavaBean to csv


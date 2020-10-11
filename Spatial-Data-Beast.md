Around 60% of all the publicly available data has a geospatial component. It is hard to think of any big data science project without dealing with geospatial data in one form or another. This tutorial explains how to load and process big spatial data in Spark using [Beast](http://bitbucket.org/eldawy/beast). Beast is a Spark add-on for Big Exploratory Analytics on Spatio-temporal data.

## Prerequisites
Before starting this tutorial, make sure that you have the [big-data development setup ready](Development-Setup) and that you can create a Spark project either in [Java](Spark-Project-Setup-in-Java) or [Scala](Spark-Project-Setup-in-Scala).

## Steps
To start using Beast, add its dependency to your `pom.xml` file.
```xml
<!-- https://mvnrepository.com/artifact/edu.ucr.cs.bdlab/beast-spark -->
<dependency>
    <groupId>edu.ucr.cs.bdlab</groupId>
    <artifactId>beast-spark</artifactId>
    <version>0.8.2</version>
</dependency>
```
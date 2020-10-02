This tutorial describes how to run your Spark applications from the command-line. This is the primary method of running a Spark application in production and on a real distributed cluster. As a prerequisite, you need to have a project, either in Java or Scala, that you can run from IntelliJ. This is further explained in two previous tutorials for [Java](Spark-Project-Setup-in-Java) and [Scala](Spark-Project-Setup-in-Scala).

The first step is to package your project in a JAR file. To do that, from the command line and at your project directory, type `mvn package`. This command will compile your code and produce a JAR file under the target directory. After getting the success message, double check that the JAR file is now under the target directory.

Now, let's try to run this JAR file using this `java` command. Do not forget to replace `ucrnetid` with yours.
```shell
java -cp target/...jar edu.ucr.cs.cs226.App nasa.tar
```
It will fail because your program depends on Spark libraries that are not part of your JAR file.

To solve this problem, we need to install Spark binaries and run the JAR file inside the Spark environment.

Navigate to [https://spark.apache.org] and navigate to download. Choose the latest binary package. Download the compressed package and extract it in your `Applications` directory.

To properly configure Spark, we will set two environment variables, `SPARK_HOME` and `PATH`. Set `SPARK_HOME` to the extracted Spark directory and extend the `PATH` environment variable to include `$SPARK_HOME/bin`.

To make sure that Spark is correctly configured, open a new terminal window and type `spark-submit -version`. It should print out the version of the installed Spark.

Now, open a new terminal window at your project directory. If you use IntelliJ, you can open a terminal window right inside IntelliJ. If you do not see this option, right-click at the root of your project and choose `Open Terminal Here`.

In the terminal window, run your program using the following command.
```shell
spark-submit --class edu.ucr.cs.cs226.ucrnetid.App target/...jar nasa.tsv
```
The class option allows you to choose the main class that you want to run. If your application contains only one main class, you can set it to run by default so that you do not have to type the class name every time you run your application. To do that, edit your `pom.xml` file and add the following section.
```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-jar-plugin</artifactId>
      <configuration>
        <archive>
          <manifest>
            <mainClass>edu.ucr.cs.cs226.ucrnetid.App</mainClass>
          </manifest>
        </archive>
      </configuration>
    </plugin>
  </plugins>
</build>
```
Make sure that you specify the full name of your class with the package and replace `ucrnetid` with yours.
Next, create a new JAR file by running the same command `mvn clean package`. Now, you can run your program using the following command.
```shell
spark-submit target/...jar nasa.tsv
```

Note: For Windows users, you might get the following error message when you run `spark-submit`.
```
```
To resolve this problem, download the binary `winutils.exe` from [this page](https://github.com/steveloughran/winutils). Then, place this file under `Applications/hadoop/bin/`. After that, add a new environment variable `HADOOP_HOME` that points to `Applications/hadoop`. Now, start a new terminal window to apply the changes and it should work correctly. If you run from IntelliJ, you might need to restart IntelliJ to reflect the new environment variable.
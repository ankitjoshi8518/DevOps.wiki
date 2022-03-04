Application basics

Programming languages types:

1) Compiled - Java, C, C++

Developed > Compiled to machine code > Executed

myclass.java > javac myclass.java - creates myclass.class > java myclass.class



2) Interpreted - Python, NodeJS, Ruby

Developed > Executed

Develop > Run it using Python interpreter. It is compiled into byte code (kind of assembly language) and then run. In case of python, byte code is
saved as .pyc file. Python interpreter converts this byte code to machine code and executes the program. 


In java, the application is written, then compiled manually using javac and then run on JVM's. 
JAR file - Compiled files, libraries, assets, dependencies are packaged/archived/combined as .jar
WAR file - JAR file contents + images + html files

Running the below command creates myapp.jar file with all required compiled files, assets, libraries etc
jar cf myapp.jar 1.class 2.class 3.class  

While creating jar file, java also creates a manifest file at META-INF/MANIFEST.MF which includes the information about the files packaged in jar along with some other information:

Manifest-version: 1.0
Created-by: 1.8.0.2 (Private Build)
Main Class: 1.class           -- this defines the entry point of the application which file should run first.

Run the application using
java -jar myapp.jar

javadoc -d doc myclass.java    -- this creates html documentation for the application

Build process gets complex when multiple developers are developing the application. Build tools are used to simplify the process. Maven, Gradle, ANT can help automate (compile, document, package). Below is the configuration file for ANT.

![image](https://user-images.githubusercontent.com/51059319/156701835-9c65130f-3370-4f38-8d7b-c21b82469768.png)
 



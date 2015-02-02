### Prerequisites

* JDK 7
* Maven 3.2.3
* MongoDB 2.6 (optional)

On the root of the sources, run the following command

`mvn clean install`

### Trouble shooting

In my Eclipse IDE I had the problem that NativeObject was not found by the Eclipse 
compiler.  The solution was to remove and re-add the JRE library in the Build path.
Source: http://stackoverflow.com/questions/860187/access-restriction-on-class-due-to-restriction-on-required-library-rt-jar
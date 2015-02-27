### Prerequisites

* JDK 7
* Maven 3.2.3
* MongoDB 2.6 (optional)

In the source code root directory, run the command:

    mvn clean install

### Troubleshooting

The Eclipse IDE may have the problem that `NativeObject` is not found by the Eclipse 
compiler.  The solution is to remove and re-add the JRE library to the Build path.
Source: [Stack Overflow](http://stackoverflow.com/questions/860187/access-restriction-on-class-due-to-restriction-on-required-library-rt-jar).
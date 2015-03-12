### Prerequisites

* JDK 7
* Maven 3.2.3
* MongoDB 2.6 (optional)

## Running MongoDB

The `effektif-mongo` tests require a running MongoDB database. First create an empty database directory:

    mkdir -p $HOME/.effektif/databases/dev
    echo setParameter=textSearchEnabled=true > $HOME/.effektif/databases/dev/mongodb.conf

Then you can start MongoDB:

    mongod --fork \
      --dbpath ~/.effektif/databases/dev \
      --config $HOME/.effektif/databases/dev/mongodb.conf \
      --logpath ~/.effektif/databases/dev/mongodb.log

## Building sources

In the source code root directory, run the command:

    mvn clean install

### Troubleshooting

The Eclipse IDE may have the problem that `NativeObject` is not found by the Eclipse 
compiler.  The solution is to remove and re-add the JRE library to the Build path.
Source: [Stack Overflow](http://stackoverflow.com/questions/860187/access-restriction-on-class-due-to-restriction-on-required-library-rt-jar).
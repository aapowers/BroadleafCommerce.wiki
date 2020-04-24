# Introduction

## BroadleafCommerce
According to their [GitHub README](https://github.com/BroadleafCommerce/BroadleafCommerce), 
> BroadleafCommerce is an e-commerce framework written entirely in Java and leveraging the Spring framework. 
It is targeted at facilitating the development of enterprise-class, commerce-driven sites by providing a 
robust data model, services and specialized tooling that take care of most of the "heavy lifting" work. 

BroadleafCommerce provided the e-commerce platform for the Container Store, O'Reilly Auto Parts, and more. 
Because e-commerce platforms handle money, financial information, and personal client information, 
it is important that they are well tested.

As of release broadleaf-5.2.15.2-GA, BroadleafCommerce contains over 184,000 lines of code 
and has over 1.1k forks and 1.4k stars on GitHub.

For more information, please see the [BroadleafCommerce website](https://www.broadleafcommerce.com/).

# Set Up

## Steps to get BroadleafCommerce up and running

### Get the source code
Fork and clone the [BroadleafCommerce repository](https://github.com/BroadleafCommerce/BroadleafCommerce) on GitHub.

### Open in IntelliJ IDEA and compile
Open the project in IntelliJ IDEA. When you first open the project, `mvn install` may run automatically for you.
If not, run `mvn install` in the root directory of the project in order to compile. 
It should say `BUILD SUCCESS` towards the end of the output.

![build success image](./images/BuildSuccess.png)

## Existing Tests

As of release broadleaf-5.2.15.2-GA, there are 488 existing jUnit test cases. Many modules have 100% code coverage,
and many of the missed lines are when logs should be generated in certain modes. However, there are
some modules that could benefit from additional testing.

### Running tests
Running `mvn install` is supposed to run the tests, but it may display that no tests ran. 
Running `mvn integration-test` displays a more accurate number of tests.
For a nice interface to view the status of tests as they are run, set up a Maven Configuration in IntelliJ.

Configuration:
![maven configuration image](./images/MavenConfigurationRun.png)
Watch the tests pass (or fail):
![maven test outout image](./images/MavenBuildOutput.png)

Running the tests also generates the code coverage for the modules, which can be found under 
`path-to-module/target/site/jacobo/jacobo-sessions.html` for most modules. 
Opening the `jacobo-sessions.html` file in a browser provides a simple interface for viewing the 
code coverage for the module.

The code coverage is shown in percentages by class or file with aditional data:
![code coverage summary image](./images/CodeCoverageSummary.png)

Clicking on one of the classes or files shows the code coverage with colorful highlighting
in a line-by-line view:
![code coverage line by line image](./images/CodeCoverageLines.png)

# Partitioning
## Systematic Functional Testing and Partition Testing

**Functional testing** means creating and running tests based on the specified functionality for a program.
**Systematic functional testing** means that as we do this, we specifically try to choose valuable inputs for those tests. 
This might include choosing cases that are likely to fail.
  
**Systematic partition testing** is a way of helping us choose those valuable inputs. 
This is done by identifying groups, or partitions, of possible inputs that should all result in a similar output. 
By choosing an input from each partition, our tests are more likely to find errors.

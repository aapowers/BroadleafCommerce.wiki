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
It should say `BUILD SUCCESS` towards the end of the output:
![build success image](./images/BuildSuccess.png)

## Existing Tests

As of release broadleaf-5.2.15.2-GA, there are 488 existing jUnit test cases in the integration test suite, and numerous
other jUnit tests that are not part of the integration test suite. Many modules have 100% code coverage. 
However, there are some modules that could benefit from additional testing, particiularly with individual unit tests
(outside of the integration test suite).

### Running tests
#### All tests
Running `mvn install` runs all of the tests, but does not give detailed output.

#### Integration tests
Running `mvn integration-test` runs all the tests in the integration suite and outputs the total number of tests.
For a nice interface to view the status of tests as they are run, set up a Maven Configuration in IntelliJ.

Configuration:
![maven configuration image](./images/MavenConfigurationRun.png)


After setting up the Configuration, click `run` and watch the tests pass (or fail):
![maven test output image](./images/MavenBuildOutput.png)

Running the tests also generates the code coverage for the modules, which can be found under 
`path-to-module/target/site/jacobo/jacobo-sessions.html` for most modules. 
Opening the `jacobo-sessions.html` file in a browser provides a simple interface for viewing the 
code coverage for the module.

The code coverage is shown in percentages by class or file with aditional data:
![code coverage summary image](./images/CodeCoverageSummary.png)

Clicking on one of the classes or files shows the code coverage with colorful highlighting
in a line-by-line view:
![code coverage line by line image](./images/CodeCoverageLines.png)

#### Individual unit tests
To run individual unit tests or all the unit tests in one specific class, right click on the test or class function
name and select `Run <name>`:
![run unit test image](./images/RunUnitTest.png)

# Partitioning
## Systematic Functional Testing and Partition Testing

**Functional testing** refers to creating and running tests based on the specified functionality for a program.
**Systematic functional testing** means that as we do this, we specifically try to choose valuable inputs for those tests. 
This might include choosing cases that are likely to fail.
  
**Systematic partition testing** is a way of helping us choose those valuable inputs. 
This is done by identifying groups, or partitions, of possible inputs that should all result in a similar output. 
By choosing an input from each partition, our tests are more likely to find errors.

## Populate ISO Feature
The feature that I will focus on partition testing is the population of the ISO code for a given address. 

ISO codes, published by the International Organization for Standardization, identify countries and subdivisions. 
According to the [ISO website](https://www.iso.org/iso-3166-country-codes.html),

> ISO 3166 has three parts: codes for countries, codes for subdivisions and formerly used codes 
> (codes that were once used to describe countries but are no longer in use).
>
> The country codes can be represented either as a two-letter code (alpha-2) which is recommended as the general-purpose code, 
> a three-letter code (alpha-3) which is more closely related to the country name 
> and a three-digit numeric code (numeric-3) which can be useful if you need to avoid using Latin script.
>
> The codes for subdivisions are represented as the alpha-2 code for the country, followed by up to three characters. 
> For example ID-RI is the Riau province of Indonesia and NG-RI is the Rivers province in Nigeria. 

However, the ISO code population feature for BroadleafCommerce simplifies the country code to always use the alpha-2 
(two-letter) code.

The feature could be written as:
> As developer implementing an e-commerce site, 
> I want to get the ISO code for an address, 
> so that I can easily determine if the address is in a region that I ship to.
> 
> Conditions of Satisfaction:
> - Given an address with a valid country and a valid state, province, or region, the address should have an ISO code.
> - Given an address with an invalid country or state/province/region, the address should not have an ISO code.

### Partitions

There are two large partitions for this feature: valid input and invalid input. 
Valid input should result in the ISO code getting set for the address 
and invalid input should result in no ISO code getting set for the address.
Both partitions have sub-partitions that can be found in the tables below.

#### Valid Input

| Partition                    | Example            | Expected ISO |
| ---------------------------- |:------------------:| ------------:|
| Country with a State         | California, US     | US-CA        |
| Country with a Province      | Quebec, CA         | CA-QC        |
| Country with a Region        | Normandie, France  | FR-NOR       |
| Subdivision with 2 letters   | California, US     | US-CA        |
| Subdivision with 3 letters   | Normandie, France  | FR-NOR       |
| Subdivision with numbers     | Seoul, South Korea | KR-11        |

#### Invalid Input

| Partition                                  | Example              | Expectation |
| ------------------------------------------ |:--------------------:| -----------:|
| No country                                 |    --                | no ISO code |
| No state/region/province                   |    --                | no ISO code |
| Country does not exist                     | California, Codeland | no ISO code |
| State/region/province does not exist       | 999, US              | no ISO code |
| Country + state is not a valid combination | California, France   | no ISO code |

Note: Some of the partitions have overlapping input and can be condesed into one test. For example,
`US-CA` falls into the `Country with a State` partition and the `Subdivision with 2 letters` partition.
Therefore, both partitions are covered by the same test.

### Unit Tests 
In `AddressServiceImplTest.java`, I wrote two unit tests to cover the two broad partitions.
Both tests handle every partition from their corresponding table above.

#### Valid Input Test
The valid input test fetches a data set of valid addresses from the partitions listed in
Valid Input table above. It then loops over each address, calls the function to populate the ISO code, and asserts
that the address has the expected ISO code.
#### Invalid Input Test
The invalid input test fetches a data set of invalid addresses from the partitions
listed in the Invalid Input table above. It then loops over each address, calls the function to populate the ISO code, 
and asserts that the address does not have an associated ISO code.

#### Running the tests
The test code is available on [GitHub.](https://github.com/aapowers/BroadleafCommerce/commit/6fc50fc0460407435077800c768814cabe035064)

To run the tests, open the file `AddressServiceImplTest.java`, right click on the class name, 
and click `Run AddressServiceImplTest`:
![run parition test image](./images/RunPartitionTest.png)

The test output will look similar to the following:
![partition test output image](./images/PartitionTestOutput.png)

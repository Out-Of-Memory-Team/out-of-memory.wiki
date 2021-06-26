# Test Plan
## Table of contents
- [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Scope](#12-scope)
  * [1.3 Intended Audience](#13-intended-audience)
  * [1.4 Document Terminology and Acronyms](#14-document-terminology-and-acronyms)
  * [1.5  References](#15--references)
  * [1.6 Document Structure](#16-document-structure)
- [2. Evaluation Mission and Test Motivation](#2-evaluation-mission-and-test-motivation)
  * [2.1 Background](#21-background)
  * [2.2 Evaluation Mission](#22-evaluation-mission)
  * [2.3 Test Motivators](#23-test-motivators)
- [3. Target Test Items](#3-target-test-items)
- [4. Outline of Planned Tests](#4-outline-of-planned-tests)
  * [4.1 Outline of Test Inclusions](#41-outline-of-test-inclusions)
  * [4.2 Outline of Other Candidates for Potential Inclusion](#42-outline-of-other-candidates-for-potential-inclusion)
  * [4.3 Outline of Test Exclusions](#43-outline-of-test-exclusions)
- [5. Test Approach](#5-test-approach)
  * [5.1 Initial Test-Idea Catalogs and Other Reference Sources](#51-initial-test-idea-catalogs-and-other-reference-sources)
  * [5.2 Testing Techniques and Types](#52-testing-techniques-and-types)
    + [5.2.1 Data and Database Integrity Testing](#521-data-and-database-integrity-testing)
    + [5.2.2 Functional Testing](#522-functional-testing)
    + [5.2.3 Business Cycle Testing](#523-business-cycle-testing)
    + [5.2.4 User Interface Testing](#524-user-interface-testing)
    + [5.2.5 Performance Profiling](#525-performance-profiling)
    + [5.2.6 Load Testing](#526-load-testing)
    + [5.2.7 Stress Testing](#527-stress-testing)
    + [5.2.8 Volume Testing](#528-volume-testing)
    + [5.2.9 Security and Access Control Testing](#529-security-and-access-control-testing)
    + [5.2.10 Failover and Recovery Testing](#5210-failover-and-recovery-testing)
    + [5.2.11 Configuration Testing](#5211-configuration-testing)
    + [5.2.12 Installation Testing](#5212-installation-testing)
- [6. Entry and Exit Criteria](#6-entry-and-exit-criteria)
  * [6.1 Test Plan](#61-test-plan)
    + [6.1.1 Test Plan Entry Criteria](#611-test-plan-entry-criteria)
    + [6.1.2 Test Plan Exit Criteria](#612-test-plan-exit-criteria)
    + [6.1.3 Suspension and Resumption Criteria](#613-suspension-and-resumption-criteria)
  * [6.2 Test Cycles](#62-test-cycles)
      - [6.2.1 Test Cycle Entry Criteria](#621-test-cycle-entry-criteria)
      - [6.2.2 Test Cycle Exit Criteria](#622-test-cycle-exit-criteria)
      - [6.2.3 Test Cycle Abnormal Termination](#623-test-cycle-abnormal-termination)
- [7. Deliverables](#7-deliverables)
- [7.1 Test Evaluation Summaries](#71-test-evaluation-summaries)
- [7.2 Reporting on Test Coverage](#72-reporting-on-test-coverage)
- [7.3 Perceived Quality Reports](#73-perceived-quality-reports)
- [7.4 Incident Logs and Change Requests](#74-incident-logs-and-change-requests)
- [7.5 Smoke Test Suite and Supporting Test Scripts](#75-smoke-test-suite-and-supporting-test-scripts)
- [7.6      Additional Work Products](#76------additional-work-products)
  * [7.6.1     Detailed Test Results](#761-----detailed-test-results)
  * [7.6.2     Additional Automated Functional Test Scripts](#762-----additional-automated-functional-test-scripts)
  * [7.6.3     Test Guidelines](#763-----test-guidelines)
  * [7.6.4     Traceability Matrices](#764-----traceability-matrices)
- [8. Testing Workflow](#8-testing-workflow)
- [9. Environmental Needs](#9-environmental-needs)
  * [9.1 Base System Hardware](#91-base-system-hardware)
  * [9.2 Base Software Elements in the Test Environment](#92-base-software-elements-in-the-test-environment)
  * [9.3 Productivity and Support Tools](#93-productivity-and-support-tools)
  * [9.4 Test Environment Configurations](#94-test-environment-configurations)
- [10. Responsibilities, Staffing, and Training Needs](#10-responsibilities--staffing--and-training-needs)
  * [10.1 People and Roles](#101-people-and-roles)
  * [10.2 Staffing and Training Needs](#102-staffing-and-training-needs)
- [11. Iteration Milestones](#11-iteration-milestones)
- [12. Risks, Dependencies, Assumptions, and Constraints](#12-risks--dependencies--assumptions--and-constraints)
- [13. Management Process and Procedures](#13-management-process-and-procedures)

## 1. Introduction

### 1.1 Purpose

The purpose of the Iteration Test Plan is to gather all of the information necessary to plan and control the test effort for a given iteration. It describes the approach to testing the software.
This Test Plan for Vaultionizer supports the following objectives:

- Identifies the items that should be targeted by the tests.
- Identifies the motivation for and ideas behind the test areas to be covered.
- Outlines the testing approach that will be used.
- Identifies the required resources and provides an estimate of the test efforts.

### 1.2 Scope
In our application we have integrated 3 different types of tests. 
- Unit tests (Via JUnit5)
- Integration tests (Via Selenium)
- Functional tests (Via Cucumber)

### 1.3 Intended Audience
This document was written for future incoming developers, customers and contributors, all types of stakeholders.  

### 1.4 Document Terminology and Acronyms

| Abbr | Abbreviation                        |
|------|-------------------------------------|
| API  | Application Programmable Interface  |
| CI   | Continuous Integration              |
| CD   | Continuous Delivery/Deployment      |
| n/a  | not applicable                      |
| SRS  | Software Requirements Specification |
| tbd  | to be determined                    |
| UI   | User Interface                      |
| VC   | Version Control                     |
| TDD  | Test Driven Development             |

### 1.5  References

[This subsection provides a list of the documents referenced elsewhere within the Test Plan. Identify each document by title, version (or report number if applicable), date, and publishing organization or original author. Avoid listing documents that are influential but not directly referenced. Specify the sources from which the "official versions" of the references can be obtained, such as intranet UNC names or document reference codes. This information may be provided by reference to an appendix or to another document.]

| Title                                                                   | Date       | Publishing organization   |
| ------------------------------------------------------------------------|:----------:| ------------------------- |
| [Blog](https://blog.oom.butane.dev/index.php/category/dev-blog/)        | 09.10.2020  | Team Out-Of-Memory  |
| [GitHub Repository](https://github.com/Out-Of-Memory-Team/out-of-memory) | Oct. 2020  | Team Out-Of-Memory |
| [UC Documentation](https://github.com/Out-Of-Memory-Team/out-of-memory/tree/master/documentation/UC) | 26.06.2021  |  Team Out-Of-Memory |
| [SRS](https://github.com/Out-Of-Memory-Team/out-of-memory/wiki/Software-Requirements-Specification) | 26.06.2021  | Team Out-Of-Memory   |
| [SAD](https://github.com/Out-Of-Memory-Team/out-of-memory/wiki/Software-Architecture-Document) | 26.06.2021  | Team Out-Of-Memory |

## 2. Evaluation Mission and Test Motivation
We want to ensure with our test plan that no deviations in the main functionality can occur. For this reason, we take a detailed look at the test cases of our system here, in order to have an application with the highest possible test coverage.

### 2.1 Background

Testing serves to ensure that the written code does what it is intended to do. It also prevents future code changes to break existing functionality unnoticed. In the context of integration it can also prevent broken software states to be merged into secured VC branches

### 2.2 Evaluation Mission

- find as many bugs as possible
- find important problems
- assess perceived quality risks
- advise about perceived project risks
- certify to a standard
- verify a specification (requirements, design or claims)
- advise about product quality
- satisfy stakeholders
- advise about testing
- fulfill process mandates
- and so forth

### 2.3 Test Motivators
- quality risks
- technical risks
- project risks
- use cases
- functional requirements
- nonfunctional requirements
- design elements

## 3. Target Test Items

The listing below identifies those test items software, hardware, and supporting product elements ¾that have been identified as targets for testing. This list represents what items will be tested.

- Backend
- Frontend
- Database Consistency
- Communication between all of the named components

## 4. Outline of Planned Tests
### 4.1 Outline of Test Inclusions

Frontend: Angular:
- UI/Integration testing via Selenium

Backend: Spring Boot Application:
- Unit testing
- Integration testing
- Api testing

Use-Cases:
- Functional testing via Cucumber

The tests themself will not be tested and will not account into code coverage.

### 4.2 Outline of Other Candidates for Potential Inclusion
Testing the reliability is not yet possible for us, but would be interesting as soon as the hardware is available. 

### 4.3 Outline of Test Exclusions
We consider the complete testing of the functions or methods of the Spring Boot framework to be superfluous. We are guaranteed by the documentation that, for example, the consistency of the JPA data objects is guaranteed. For this reason, we refrain from a large part of the unit tests for the functional area that concerns Spring Boot.

## 5. Test Approach
n/a

### 5.1 Initial Test-Idea Catalogs and Other Reference Sources
n/a

### 5.2 Testing Techniques and Types

#### 5.2.1 Data and Database Integrity Testing
The database testing is mainly already realized via Maven in connection with the Flyway Migration Tool. Every time the application is started, the consistency of the database is checked by Flyway. 

|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    | PostgreSQL Consistency Check       |
|Technique              | Every time the application is started, the consistency of the database is checked by Flyway. Maven can't build if database is not correct   |
|Oracles                | You can write Unit-Tests for every database object |
|Required Tools         | Flyway, pgadmin, maven |
|Success Criteria       | No abort of the build process |
|Special Considerations | n/a |

#### 5.2.2 Functional Testing
JUnit-Tests
|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    |  The App should be build correctly by maven and start. Every test case has to be passed. |
|Technique              |  All tests are executed by the JUnit Framework. Tests that need Data will be given Mock-Data. |
|Oracles                |  The Application reacts as described in the predefined Tests. |
|Required Tools         |  JUnit 5  |
|Success Criteria       |  Framework considers all Tests as Passed |
|Special Considerations |  n/a  |

#### 5.2.3 Business Cycle Testing
n/a

#### 5.2.4 User Interface Testing
Integration-Tests with Selenium

|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    |  The frontend must behave correctly according to the functionalities.   |
|Technique              |  Written tests with selenium. Tests should be executed as a CI/CD step.  |
|Oracles                |  The frontend behaves as intented  |
|Required Tools         |  Selenium Framework  |
|Success Criteria       |  Selenium CI/CD step should be passed |
|Special Considerations |  n/a  |

#### 5.2.5 Performance Profiling
n/a


#### 5.2.6 Load Testing
n/a

#### 5.2.7 Stress Testing
n/a

#### 5.2.8 Volume Testing
n/a

#### 5.2.9 Security and Access Control Testing
n/a


#### 5.2.10 Failover and Recovery Testing
n/a

#### 5.2.11 Configuration Testing
n/a

#### 5.2.12 Installation Testing
|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    |   Install all components of the software without problems. |
|Technique              |   Follow the instructions in the README.md on the master branch  |
|Oracles                |   Trouble-free installation of the software |
|Required Tools         |   Docker |
|Success Criteria       |   The software has been started and can be managed for operation. |
|Special Considerations |   n/a  |


## 6. Entry and Exit Criteria

### 6.1 Test Plan
#### 6.1.1 Test Plan Entry Criteria
New Pullrequests to the protected branches "master"/"main" and "develop" or changes in open Pullrequests trigger the GitHub-Actions CI/CD pipeline that contains UnitTests.

#### 6.1.2 Test Plan Exit Criteria
After executing every given Tests the Testing is complete. All UnitTests and the Build has to pass to allow Contributers to accept the PR.

#### 6.1.3 Suspension and Resumption Criteria
n/a

### 6.2 Test Cycles

##### 6.2.1 Test Cycle Entry Criteria

n/a

##### 6.2.2 Test Cycle Exit Criteria

n/a

##### 6.2.3 Test Cycle Abnormal Termination

n/a


## 7. Deliverables

## 7.1 Test Evaluation Summaries
Test results can be viewed in the logs on GitHub actions: https://github.com/Out-Of-Memory-Team/out-of-memory/actions

## 7.2 Reporting on Test Coverage
Test coverage is controlled internally via Jacoco in combination with maven surefire reports.

## 7.3 Perceived Quality Reports

n/a

## 7.4 Incident Logs and Change Requests
n/a

## 7.5 Smoke Test Suite and Supporting Test Scripts

n/a

## 7.6      Additional Work Products
n/a

### 7.6.1     Detailed Test Results
n/a

### 7.6.2     Additional Automated Functional Test Scripts
[These will be either a collection of the source code files for automated test scripts, or the repository of both source code and compiled executables for test scripts maintained by the test automation product.]

### 7.6.3     Test Guidelines
n/a

### 7.6.4     Traceability Matrices
n/a



## 8. Testing Workflow
When new functionality is implenmented that can be meaningfully tested, this should be done. First tests are written locally and when local tests pass the new functionality with the corresponing tests can be pushed. The new Tests will automatically run before the Pullrequest can be merged.

## 9. Environmental Needs
GitHub Actions.

### 9.1 Base System Hardware
Any machine using docker.

### 9.2 Base Software Elements in the Test Environment

The following base software elements are required in the test environment for this Test Plan.

| Software Element Name |  Type and Other Notes                        |
|-----------------------|----------------------------------------------|
| IntelliJ              | Test Runner / IDE                            |
| JUnit 5               | Unit testing library                         |
| Selenium              | UI testing library                           |
| Cucumber              | human readable test definitions              |

### 9.3 Productivity and Support Tools

The following tools will be employed to support the test process for this Test Plan.

| Tool Category or Type             | Tool Brand Name | Vendor or In-house | Version |
|-----------------------------------|-----------------|--------------------|---------|
| Version Control Tool              |  Git + GitHub   |  Software Freedom Conservancy  | latest        |
| Test Coverate Monitor or Profiler |  Jacoco         |  Mountainminds GmbH & Co. KG  | latest    |
| Project Management                |  YouTrack               |   Jetbrains            |   latest      |
| DBMS tools                        |  PostgreSQL, pgadmin  |  PostgreSQL Global Development Group                  |    latest    |

### 9.4 Test Environment Configurations
n/a

## 10. Responsibilities, Staffing, and Training Needs
n/a
### 10.1 People and Roles
See the staffing assumptions for the test effort.
https://blog.oom.butane.dev/index.php/2020/10/09/devblog-1-roles-and-technology/

### 10.2 Staffing and Training Needs
n/a

## 11. Iteration Milestones
We want to keep over [20]% code coverage.

## 12. Risks, Dependencies, Assumptions, and Constraints

| Risk                                    | Mitigation Strategy                                           | Contingency (Risk is realized)                                                                              |
|-----------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Unexpected failures| Especially cover edge-cases and Calculation | Check are shown as failures at PR. No merge to productive system | 

## 13. Management Process and Procedures
n/a

## 14. Metrics Analysis
We link here to our blogpost on this topic: https://blog.oom.butane.dev/index.php/2021/05/31/devblog-17-metrics/
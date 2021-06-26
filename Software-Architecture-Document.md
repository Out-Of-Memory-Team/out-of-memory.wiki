# Out-Of-Memory

# Software Architecture Document

Version <1.0>

Revision History
|Date|Version|Description|Author|
|---|---|---|---|
|23.11.2020|1.0|Initial Document Version|Justin Gottfried|
 	 	 	 
 	 	 	 
## Table of Contents

- [Introduction](#1-introduction)
- [Purpose](#11-purpose)
- [Scope](#12-scope)
- [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
- [References](#14-references)
- [Overview](#15-overview)
- [Architectural Representation](#2-architectural-representation)
- [Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
- [Use-Case View](#4-use-case-view)
- [Use-Case Realizations](#41-use-case-realizations)
- [Logical View](#5-logical-view)
- [Overview](#51-overview)
- [Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)
- [Process View](#6-process-view)
- [Deployment View](#7-deployment-view)
- [Implementation View](#8-implementation-view)
- [Overview](#81-overview)
- [Layers](#82-layers)
- [Data View (optional)](#9-data-view-optional)
- [Size and Performance](#10-size-and-performance)
- [Quality](#11-quality)     

# Software Architecture Document

## 1. Introduction
The introduction of the **Software Architecture Document** should provide an overview of the entire **Software Architecture Document**. It should include the purpose, scope, definitions, acronyms, abbreviations, references, and overview of the **Software Architecture Document**.

### 1.1 Purpose
The purpose of this document is to describe our used software architecture for this project. This document is intended to give software developers and all interested parties (stakeholders) an understanding of the functionality and structure of the final product. In this document we consider all architectural layers, views and their structure and usage.

### 1.2 Scope
This document is limited to all information regarding the structure and implementation of the codebase based on our architectural decisions.

### 1.3 Definitions, Acronyms and Abbreviations
|Abbrevation|Description|
|-----------|-----------|

### 1.4 References
| References | Date |
| ---------- | ---- |
| [SRS](https://github.com/Out-Of-Memory-Team/out-of-memory/wiki/Software-Requirements-Specification) | 26.06.2021 |

### 1.5 Overview
We start by looking at the architectural representation, followed by the goals and constraints, the different views of the project (like Use-Case view, logical view, etc.), size, performance and quality.

## 2. Architectural Representation
The following picture shows the Architectural Representation of our project. We're using the Spring MVC Framework:
![architectural design](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/oom-architecture.jpg)

## 3. Architectural Goals and Constraints
Our project is based on the MVC (Model, View, Controller) principle. The view part or the frontend is done by the Angular Framework, which communicates with our backend via so-called services. In addition, we implement the authentication and authorization in the backend as default and then the frontend can access the data and services via a so-called "JWT" (JSON Web Token). Spring lets us implement models that are represented as JPA objects (Java Persistence API) and can thus be mapped 1 to 1 to database entities. By the way the repositories work, we can access these database entities with CRUD based calls. The controllers are communicating with the frontend by REST calls, so they can change and create objects of the models which then can be displayed in the frontend again.

## 4. Use-Case View
![Use-Case Diagram](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/use-case-diagram.jpg)

### 4.1 Use-Case Realizations
Our use-case specifications can be found here:
[Use-Case Specifications](https://github.com/Out-Of-Memory-Team/out-of-memory/tree/master/documentation/UC)

## 5. Logical View

### 5.1 Overview
The following diagram shows our software packages and backend design in UML format.

### 5.2 Architecturally Significant Design Packages
![UML Class Diagram](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/oom-uml.png)

## 6. Process View
n/a

## 7. Deployment View
The application is divided into frontend and backend. In the end, both parts exist as Docker images that can be downloaded. The bottom line is that anyone can deploy it as a web server on their machine. All you have to do is follow the instructions and you have a persistent database, the frontend and the backend.

## 8. Implementation View
n/a

### 8.1 Overview
n/a

### 8.2 Layers
n/a

## 9. Data View (optional)

### 9.1 Database Diagram
![Database-Diagram](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/oom-db.png)

## 10. Size and Performance
See [SRS](https://github.com/Out-Of-Memory-Team/out-of-memory/wiki/Software-Requirements-Specification).

## 11. Quality
n/a
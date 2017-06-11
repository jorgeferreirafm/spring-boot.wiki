Welcome to my spring boot samples wiki a.k.a. ANother Spring Boot Sample Project (ANSBSP)

In this wiki page, I'm gonna share a few examples how to configure and integrate the spring boot framework with other projects/libs. 

So, let's start...

Do you still remember the issues when deploying a web or enterprise java application? Probably you will... When you start adding more modules (e.g. hibernate, log4j,..) you start noticing the dependencies across your application. This could be a nightmare... Especially when features are deprecated between versions... So, what can we do? First of all, we should use a tool to manage the build process (e.g. Maven, Gradle). Then we need start thinking about the deployment process. To accomplish the deployment of an application, and because of tools like Docker, your life became easier. You will spend some time to set up the infrastructure and deployment process, but you will see the results in the early phase of the project. 

Having the build and deployment process defined is just the start of this journey...

Creating an application

The process of creating and application/project/modules is always an iterative process. Usually, we start thinking about the structure of your project, components and all of that, but after a while, when we have a different perspective about what we are doing we will feel the need of "refactoring" the project structure. Offsource, this has different degrees and complexity that will decrease with your experience. 

When starting defining a project structure and following a maven approach, we start separating the modules in 3 or 4 categories:
* Commons - contains APIs and other functionalities that are reusable across components, usually shared libs;
* Support - Contains the list of modules to support other components, they can be deployed separately, and usually, they are a runtime dependency for other modules;
* Functional - This contains the list of modules with some logical meaning.

What is wrong with this approach?

Hmm... Probably we should start by defining the architecture first...

So, what architecture should I use? This question has a simple answer, "Depends". Depends on what? Well, depends on what are trying to build... I know is a vague answer, but I'm not planning to give you the answer to this question. 

Let's analyze this using a different perspective, what are my options?

High-level we can consider several approaches, Monolithic architectures, Microservices or different programming models (e.g. Actor Programming Languages, Lambda functions...). What is the ideal world? well, for me it would be developing and application as a monolithic application, but being able to manage and escalate as the microservices architecture. So, why isn't this model possible? First, because of the data dependencies and transactions and then because coupled components are hard to escalate. Well, there are more reasons for that, but I don't want to write a thesis on this. 

Lately, I have been playing a role of a solution architect when I became more familiar with the Microservices architecture and tools built to support all of this concept. Although there are different frameworks to build microservices, because of my background and also because of the number of Java resources available, I start looking into the Spring Boot framework to develop microservices. 

As part of this on-going exercise, I have been developing a few POCs that I want to share and improve. basically, this is the motto for this page and GIT project.



Cool Java libs references

`https://github.com/akullpp/awesome-java`

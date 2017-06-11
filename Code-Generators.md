# Bytecode manipulation and Code Generators

## Bytecode Manipulation

Libraries to manipulate bytecode programmatically.

* ASM - All-purpose, low-level bytecode manipulation and analysis.
* Byte Buddy - Further simplifies bytecode generation with a fluent API.
* Byteman - Manipulate bytecode at runtime via DSL (rules); mainly for testing/troubleshooting.
* cglib - Bytecode generation library.
* Javassist - Tries to simplify bytecode editing.

## Code Generators

Tools that generate patterns for repetitive code in order to reduce verbosity and error-proneness.

* ADT4J - JSR-269 code generator for algebraic data types.
* Auto - Generates factory, service, and value classes.
* FreeBuilder - Automatically generates the Builder pattern.
* Immutables - Annotation processors to generate simple, safe and consistent value objects.
* JHipster - Yeoman source code generator for Spring Boot and AngularJS.
* Joda-Beans - Small framework that adds queryable properties to Java, enhancing JavaBeans.
* Lombok - Code generator that aims to reduce verbosity.




###  Lombok

Why not more annotations? ;) 

When deloping a Spring Application (not only Spring Boot), we keep adding annotations (or XML configurations) to the code. personally, I prefer the annotation logic because allows as to have some context around we are trying to do. But, yes the code becomes less clear. If you prefer adding annotation than code, you can include the Lombok dependency to your code, this dependency generates a few methods (getters, setters, logs,...). Although the code is not visible to the developer, it is created during the compilation time and attached to class byte-code. 


Note: In addition to the jar dependency, additional configurations are required on the IDE. For more information visit `https://projectlombok.org/`

**Dependency**

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>


Example


    package io.github.jffm.springboot.samples.utils;
    
    import lombok.AllArgsConstructor;
    import lombok.Builder;
    import lombok.EqualsAndHashCode;
    import lombok.Getter;
    import lombok.Setter;
    import lombok.ToString;
    
    @ToString
    @AllArgsConstructor
    @EqualsAndHashCode
    @Builder
    @Getter
    @Setter
    public class LombokSample {
    	
            private String value1;
        
    	    private String value2;
    	
    }





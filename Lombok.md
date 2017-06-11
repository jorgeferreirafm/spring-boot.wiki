# Spring Boot Utils

##  Lombok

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





The @ConditionalOnProperty annotation in Spring Boot is used to conditionally include or exclude a configuration class or bean definition based on the value of a Spring Boot property. It allows you to control the bean instantiation and configuration based on the presence or absence of a specified property in the application's configuration.

Usage of @ConditionalOnProperty Annotation
To use @ConditionalOnProperty, you specify one or more property names and their expected values. The annotation checks if the specified property exists in the Spring environment and matches the expected value(s). If the condition is met, the annotated bean or configuration class is loaded; otherwise, it is skipped.

Example:
Let's create an example to demonstrate how @ConditionalOnProperty can be used to conditionally load a bean based on the presence and value of a configuration property.

1. Configure Application Properties
Define application properties in application.properties or application.yml:

properties
Copy code
# application.properties
myapp.feature.enabled=true
2. Use @ConditionalOnProperty Annotation
Apply @ConditionalOnProperty to a configuration class or a bean definition:

java
Copy code
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyConfiguration {

    @Bean
    @ConditionalOnProperty(name = "myapp.feature.enabled", havingValue = "true")
    public MyBean myBean() {
        return new MyBean();
    }
}
In this example:

MyConfiguration class is annotated with @Configuration.
myBean() method is annotated with @ConditionalOnProperty, specifying name as "myapp.feature.enabled" and havingValue as "true".
This means MyBean will only be registered as a bean if the property myapp.feature.enabled is set to "true" in the application's configuration (e.g., application.properties).
3. Conditional Usage Scenario
At runtime, Spring Boot will evaluate the property myapp.feature.enabled. If the property exists and its value is "true", then MyBean will be registered as a bean; otherwise, it will not be registered.

Key Points:
Property Conditions: @ConditionalOnProperty allows you to conditionally configure beans based on the presence and value of Spring Boot properties.

Multiple Properties: You can specify multiple properties and their expected values using value or name attributes.

Prefix and Defaults: You can use prefix to specify a common prefix for property names and havingValue to specify the expected value of the property. You can also use matchIfMissing to indicate whether the bean should be registered if the property is missing.

Summary:
@ConditionalOnProperty annotation in Spring Boot provides a flexible mechanism to conditionally register beans based on the presence and value of Spring Boot properties.

It facilitates dynamic and adaptable configurations by selectively enabling or disabling bean definitions based on runtime configuration properties.
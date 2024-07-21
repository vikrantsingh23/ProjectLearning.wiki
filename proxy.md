Proxy
A proxy in Java is an object that acts as an intermediary or placeholder for another object. It is used to control access to the real object or to add additional behavior at runtime, such as logging, security checks, lazy initialization, etc. Proxies are often used in AOP (Aspect-Oriented Programming) frameworks like Spring AOP.

Example:
Suppose you have an interface Calculator and you want to create a proxy to log method calls.

java
Copy code
public interface Calculator {
    int add(int a, int b);
    int subtract(int a, int b);
}

public class BasicCalculator implements Calculator {

    @Override
    public int add(int a, int b) {
        return a + b;
    }

    @Override
    public int subtract(int a, int b) {
        return a - b;
    }
}

public class LoggingHandler implements InvocationHandler {

    private Object target;

    public LoggingHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("Calling method: " + method.getName());
        Object result = method.invoke(target, args);
        System.out.println("Method execution result: " + result);
        return result;
    }
}
Using Proxy class, you can create a dynamic proxy object for Calculator interface to log method calls.

java
Copy code
import java.lang.reflect.Proxy;

public class ProxyExample {

    public static void main(String[] args) {
        Calculator calculator = new BasicCalculator();

        Calculator proxyCalculator = (Calculator) Proxy.newProxyInstance(
                Calculator.class.getClassLoader(),
                new Class[]{Calculator.class},
                new LoggingHandler(calculator)
        );

        proxyCalculator.add(5, 3);
        proxyCalculator.subtract(10, 5);
    }
}
In this example:

LoggingHandler implements InvocationHandler to intercept method calls on the proxy object.
Proxy.newProxyInstance(...) creates a dynamic proxy instance for Calculator interface using LoggingHandler.
Method calls on proxyCalculator are intercepted by LoggingHandler, which logs method names and their execution results.
Differences:
Purpose: Mockito is primarily used for testing and creating mock objects to simulate behavior in unit tests.
Usage: Mockito is used in testing frameworks like JUnit for creating mocks and verifying interactions.
Proxy: Proxies are used at runtime to intercept method calls and add additional behavior, such as logging, caching, security checks, etc.
Dynamic vs Static: Proxies are created dynamically at runtime using Proxy.newProxyInstance(...), whereas Mockito mocks are created statically in test setup.
In summary, Mockito is used in unit testing for creating mock objects, while Proxy is used at runtime to intercept method calls and add behavior dynamically. They serve different purposes but both leverage Java's reflection capabilities for dynamic behavior.


otuput of code
ChatGPT
Sure, let's go through the example code where we create a proxy for the Calculator interface using Proxy.newProxyInstance() and InvocationHandler. We'll see how method calls are intercepted and logged by the proxy.

Example Code
First, let's define the Calculator interface and a basic implementation:

java
Copy code
public interface Calculator {
    int add(int a, int b);
    int subtract(int a, int b);
}

public class BasicCalculator implements Calculator {

    @Override
    public int add(int a, int b) {
        return a + b;
    }

    @Override
    public int subtract(int a, int b) {
        return a - b;
    }
}
Next, we'll create an InvocationHandler implementation named LoggingHandler to intercept method calls on our proxy:

java
Copy code
import java.lang.reflect.*;

public class LoggingHandler implements InvocationHandler {

    private Object target;

    public LoggingHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("Calling method: " + method.getName());
        Object result = method.invoke(target, args);
        System.out.println("Method execution result: " + result);
        return result;
    }
}
Now, we'll create a main class ProxyExample to demonstrate the dynamic proxy usage:

java
Copy code
import java.lang.reflect.Proxy;

public class ProxyExample {

    public static void main(String[] args) {
        Calculator calculator = new BasicCalculator();

        // Create a proxy instance for Calculator interface
        Calculator proxyCalculator = (Calculator) Proxy.newProxyInstance(
                Calculator.class.getClassLoader(),
                new Class[]{Calculator.class},
                new LoggingHandler(calculator)
        );

        // Call methods on proxyCalculator
        int result1 = proxyCalculator.add(5, 3);
        System.out.println("Result of add operation: " + result1);

        int result2 = proxyCalculator.subtract(10, 5);
        System.out.println("Result of subtract operation: " + result2);
    }
}
Explanation
In this example:

Calculator is the interface that defines two methods: add and subtract.
BasicCalculator is a concrete implementation of Calculator.
LoggingHandler implements InvocationHandler to intercept method calls on the proxy object.
In ProxyExample, we create an instance of BasicCalculator.
We then create a dynamic proxy instance for Calculator using Proxy.newProxyInstance(), passing LoggingHandler as the InvocationHandler.
Method calls (add and subtract) on proxyCalculator are intercepted by LoggingHandler, which logs method names before delegating the call to BasicCalculator.
Output
When you run ProxyExample, you will see the following output:

sql
Copy code
Calling method: add
Method execution result: 8
Result of add operation: 8
Calling method: subtract
Method execution result: 5
Result of subtract operation: 5
Summary
InvocationHandler: LoggingHandler intercepts method calls on the proxy object (proxyCalculator) and logs method names before delegating to the real object (BasicCalculator).
Proxy.newProxyInstance(): Creates a dynamic proxy instance for the Calculator interface, allowing us to add additional behavior (logging in this case) around method invocations.
Dynamic Behavior: This dynamic proxy approach is useful for scenarios where you want to intercept method calls at runtime and add cross-cutting concerns such as logging, security, caching, etc.
This example demonstrates how to use Proxy and InvocationHandler in Java to create a proxy object that intercepts and logs method calls on a real object implementing an interface.



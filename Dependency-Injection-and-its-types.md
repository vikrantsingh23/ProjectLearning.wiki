Dependency Injection can be categorized into three main types based on how dependencies are provided to a class:

Constructor Injection:

Dependencies are injected through the class constructor.
This ensures that all required dependencies are provided when creating an instance of the class.
Example:
java
Copy code
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
Setter Injection (or Method Injection):

Dependencies are injected through setter methods or other public methods of the class.
Allows for optional dependencies or dynamic changes to dependencies after the object is created.
Example:
java
Copy code
public class UserService {
    private UserRepository userRepository;

    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
Field Injection:

Dependencies are directly assigned to fields in the class.
Least preferred method due to reduced visibility and potential issues with testing and maintainability.
Example:
java
Copy code
public class UserService {
    @Autowired
    private UserRepository userRepository;
}
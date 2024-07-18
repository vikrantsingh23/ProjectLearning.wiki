In the context of Java Persistence API (JPA), @Embedded and @Embeddable are annotations used to define and map embedded objects within entities. Here's an explanation of each annotation and how they are used:

@Embeddable Annotation:
Purpose: @Embeddable is used to annotate a class whose instances are stored as part of an owning entity (@Entity). It indicates that instances of this class should be embedded into the database table of the owning entity rather than being stored in a separate table.

Usage: You annotate a class with @Embeddable to indicate that it represents a component or a value type that will be embedded within another entity.

Example: Suppose you have an Address class that you want to embed within an Employee entity.

java
Copy code
import javax.persistence.Embeddable;

@Embeddable
public class Address {
    private String street;
    private String city;
    private String zipCode;

    // Getters and setters
    // Constructors
    // Other methods
}
@Embedded Annotation:
Purpose: @Embedded is used within an @Entity class to specify that an instance of an @Embeddable class (like Address) should be stored as part of the entity's table in the database.

Usage: You use @Embedded on a field or property within an entity to indicate that the fields of the embeddable class should be mapped as columns of the owning entity's table.

Example: In your Employee entity, you can embed the Address class using @Embedded.

java
Copy code
import javax.persistence.Embedded;
import javax.persistence.Entity;
import javax.persistence.Id;

@Entity
public class Employee {
    @Id
    private Long id;
    private String name;

    @Embedded
    private Address address;

    // Getters and setters
    // Constructors
    // Other methods
}
Summary:
@Embeddable: Annotates a class whose instances are embedded as part of an owning entity.

@Embedded: Annotates a field or property within an entity to specify that it should be mapped as an embedded object using the fields of an @Embeddable class.

Together, @Embeddable and @Embedded facilitate the composition of entities by allowing you to create reusable components (@Embeddable classes) and embed them within entities (@Embedded fields), avoiding the need for separate tables and enhancing data structure organization in relational databases.


full exaple with table data
ChatGPT
Certainly! Let's create a full example using JPA (Java Persistence API) with Hibernate as the implementation. We'll define two entities: Employee and Address, where Address will be embedded within Employee. We'll also include example data and demonstrate how they would be mapped to database tables.

Example Entities and Database Mapping
1. Address Entity (Embeddable)
java
Copy code
import javax.persistence.Embeddable;

@Embeddable
public class Address {
    private String street;
    private String city;
    private String zipCode;

    // Constructors
    public Address() {
    }

    public Address(String street, String city, String zipCode) {
        this.street = street;
        this.city = city;
        this.zipCode = zipCode;
    }

    // Getters and Setters
    public String getStreet() {
        return street;
    }

    public void setStreet(String street) {
        this.street = street;
    }

    public String getCity() {
        return city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    public String getZipCode() {
        return zipCode;
    }

    public void setZipCode(String zipCode) {
        this.zipCode = zipCode;
    }
}
2. Employee Entity (Entity with Embedded Address)
java
Copy code
import javax.persistence.*;

@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Embedded
    private Address address;

    // Constructors
    public Employee() {
    }

    public Employee(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    // Getters and Setters
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Address getAddress() {
        return address;
    }

    public void setAddress(Address address) {
        this.address = address;
    }
}
Setting Up Database Tables
Assuming we are using MySQL, here are the SQL statements to create the necessary tables:

SQL for Employee Table
sql
Copy code
CREATE TABLE employee (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);
SQL for Address (Embedded within Employee)
Since Address will be embedded within Employee, its fields (street, city, zipCode) will become columns in the employee table. Therefore, we do not need a separate table for Address.

Example Usage in Main Class
Let's demonstrate how to use these entities in a Java application:

java
Copy code
import javax.persistence.EntityManager;
import javax.persistence.EntityManagerFactory;
import javax.persistence.EntityTransaction;
import javax.persistence.Persistence;

public class Main {

    private static EntityManagerFactory emf = Persistence.createEntityManagerFactory("example-unit");

    public static void main(String[] args) {
        EntityManager em = emf.createEntityManager();
        EntityTransaction tx = em.getTransaction();

        try {
            tx.begin();

            // Create an Employee with embedded Address
            Address address = new Address("123 Main St", "Anytown", "12345");
            Employee employee = new Employee("John Doe", address);

            // Persist the Employee entity
            em.persist(employee);

            tx.commit();
        } catch (Exception e) {
            if (tx.isActive()) {
                tx.rollback();
            }
            e.printStackTrace();
        } finally {
            em.close();
        }

        emf.close();
    }
}
Explanation:
Address Class (@Embeddable): Represents a value type (street, city, zipCode) that will be embedded within Employee.

Employee Class (@Entity with @Embedded): Represents an entity (Employee) with a name and an embedded Address. The Address fields (street, city, zipCode) will be mapped as columns in the employee table.

Database Setup: The Employee entity is mapped to the employee table, and the Address fields are mapped as columns within this table. There is no separate table for Address, as it is embedded within Employee.

Example Usage: In the Main class, we demonstrate persisting an Employee entity with an embedded Address into the database using JPA and Hibernate.

This example illustrates how to use @Embeddable and @Embedded annotations in JPA to create a structured and relational database schema where components (Address) are embedded within entities (Employee). Adjust the persistence unit (example-unit) in persistence.xml according to your database configuration.
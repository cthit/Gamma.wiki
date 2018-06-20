An entity represents a Table. The entity class represents the layout of the table and an object of the entity may represent a row in the table. (Why may? Because you can create an entity but never save it to the database). Here's an easy example on what an entity is:

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy=GenerationType.AUTO)
    private Long id;
    private String firstName;
    private String lastName;

    protected Customer() {}

    public Customer(String firstName, String lastName) {
        this.firstName = firstName;
        this.lastName = lastName;
    }
    
    //Getters and setters

}
```
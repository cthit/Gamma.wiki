A repository is usually a class that only defines what the key in an entity is and what entity that JPA should work with. For example: 

```java
@Repository
public interface WhitelistRepository extends JpaRepository<Whitelist, UUID> {
}

```

What if you want to define another function, which is not supported in JpaRepository? You can define a function in a special way, and Spring will define for you automatically! Like magic! Here's multiple examples which should give you a clue on how it works:

```java
public interface PersonRepository extends Repository<User, Long> {

  List<Person> findByEmailAddressAndLastname(EmailAddress emailAddress, String lastname);

  // Enables the distinct flag for the query
  List<Person> findDistinctPeopleByLastnameOrFirstname(String lastname, String firstname);
  List<Person> findPeopleDistinctByLastnameOrFirstname(String lastname, String firstname);

  // Enabling ignoring case for an individual property
  List<Person> findByLastnameIgnoreCase(String lastname);
  // Enabling ignoring case for all suitable properties
  List<Person> findByLastnameAndFirstnameAllIgnoreCase(String lastname, String firstname);

  // Enabling static ORDER BY for a query
  List<Person> findByLastnameOrderByFirstnameAsc(String lastname);
  List<Person> findByLastnameOrderByFirstnameDesc(String lastname);
}
```
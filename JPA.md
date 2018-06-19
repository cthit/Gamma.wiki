JPA is a interface specification that describes the management of relation data in Java. Spring has a implementation of JPA called Spring Data JPA which is used in Gamma. Springs version support CRUD operations as well as the convenient execution of database queries. 

JPA is very handy when you don't want to write SQL queries to either get data or set it. Spring Data JPA handles the communication between Java and the database, which in this case is [[Postgres]]. 

## Example

### [[Entity]]
Here is a table for Whitelist. Which is basically a table representing all whitelisted cids who are able to create an IT account. 

```sql
create table whitelist (
  id  uuid constraint whitelist_pk primary key,
  cid varchar(10) not null constraint whitelist_cid_unique unique
);
```

This [[Entity]] class represents the table, but as a Java class. 

```java
@Entity
@Table(name = "whitelist")
public class Whitelist {
    @Id
    @Column(updatable = false, unique = true)
    private UUID id;

    @Column(name = "cid", unique = true, length = 10, nullable = false)
    private String cid;

    protected Whitelist(){}

    public Whitelist(String cid){
        id = UUID.randomUUID();
        this.cid = cid;
    }

    public UUID getId() {return id;}

    public void setId(UUID id) {this.id = id;}

    public String getCid() {return cid;}

    public void setCid(String cid) {this.cid = cid;}
}
```

If you want to create entities, and talk to the database, you'll have to use a [[Repository]].

### [[Repository]]
It's super easy Spring Data JPA [[Repository]] which support paging, sorting and CRUD operations. 

```java
@Repository
public interface WhitelistRepository extends JpaRepository<Whitelist, UUID> {
    Whitelist findByCid(String cid);
}
```

Read more about [[Repository]] for a more in depth explanation and more examples.  
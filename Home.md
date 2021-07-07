Welcome to the cifojava2021-javase-4 wiki!

# cifojava2021-javase-4
JPA and REST API @OneToMany, @ManyToOne, @ManyToMany and @JoinColumn, @JoinTable and @RestController
- Spring Boot JPA without @Controller, View and Thymeleaf
- Applications.properties
- Classes: JPA @Entity Employee and CrudRepository Interface
- Database: H2 (local or in Memory) and ddl.auto
- Rest Controller (Postman and Swagger)


## amazonDeliver (java-EE spring)

- amazonDeliver : `n:m` with `1:n` `n:1` @Entity as TA (_OrderService_) 
   - **Employee <> OrderService <> Shop**
- amazonDeliver2 : `n:m` with `1:n` `n:1` add another @Entity to OrderService (_Vehicle_)
   - Employee <> OrderService <> Shop 
   - **OrderService <> Vehicle**
- amazonDeliver3 : `n:m` without @Entity as TA (_Product_)
   - Employee <> OrderService <> **Shop <> Product**
   - OrderService <> Vehicle
- amazonDeliver4 : `n:m` 
   - Employee <> OrderService <> Shop <> Product
   - OrderService <> Vehicle
   - Postman and Swagger to @RestController (@EmployeeRestController)
 


## employeeExpenses (java-EE spring)

- employeeExpenses: `1:m` uniderctional 
- employeeExpenses2: `n:m` bidectioanl
- employeeExpenses3: `n:m` TA without @Entity
- employeeExpenses4: `n:m` TA as @Entity and `1:n` `n:1`
- employeeExpenses4: `n:m` TA as two @Entity and `1:n` `n:1`



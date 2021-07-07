Welcome to the cifojava2021-javase-4 wiki!

# cifojava2021-javase-4
JPA and REST API @OneToMany, @ManyToOne, @ManyToMany and @JoinColumn, @JoinTable and @RestController
- Spring Boot JPA without @Controller, View and Thymeleaf
- Applications.properties
- Classes: JPA @Entity Employee and CrudRepository Interface
- Database: H2 (local or in Memory) and ddl.auto
- Rest Controller (Postman and Swagger)


## amazonDeliver (java-EE spring)

- amazonDeliver : `n:m` with @Entity as TA (_OrderService_)
   - **Employee <> OrderService <> Shop**
- amazonDeliver2 : `n:m` add another @Entity to OrderService (_Vehicle_)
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

- employeeExpenses 
- employeeExpenses2
- employeeExpenses3
- employeeExpenses4
- employeeExpenses4



## Welcome to the springboot wiki!

Working through a great book to get up to speed with latest Spring Boot:

[Spring Boot: How To Get Started and Build a Microservice - Second Edition](https://www.amazon.com/Spring-Boot-Started-Microservice-developers/dp/1978163142/ref=sr_1_10?s=books&ie=UTF8&qid=1520331754&sr=1-10&keywords=Spring+boot)

***
**Build Issues**

When attempting to build using Spring Boot RELEASE version e.g.

`<version>2.0.0.RELEASE</version>`

instead of:

`<version>2.0.0.M3</version>`

We see a build failure:

`APPLICATION FAILED TO START`
`Description:`

`Field commentRepository in de.codeboje.springbootbook.commentstore.service.CommentServiceImpl required a bean of type 'de.codeboje.springbootbook.commentstore.service.CommentRepository' that could not be found.`


`Action:`

`Consider defining a bean of type 'de.codeboje.springbootbook.commentstore.service.CommentRepository' in your configuration.`

Or:

`Consider defining a bean of type 'EntityManagerFactory' in your configuration.`

**See:** [StackOverflow Related to Stale Hibernate Libraries](https://stackoverflow.com/questions/46190317/spring-boot-mysql-with-jpa-no-bean-named-entitymanagerfactory-available)

It seems my Hibernate libraries under:

`.m2\repository\org\hibernate`

.. were corrupt. Delete the org\hibernate dir and then perform:

`mvn clean install`
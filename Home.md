# **BLOG**
The main aim of this blog is to create a web application implementing a platform to publish and manage a users content.

## **Current Working**
A user can register into the database using a RegisterService layer in java. We can test it using TestRegisterService available at /BLOG-core/src/test/java/com/aynna/service/TestRegisterService.java

It will validate for valid user and will either throw exception or will add the user to database depending on its validation.

I have assumed that the emailid is unique.
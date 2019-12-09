Welcome to the EA-LAB6 wiki!<br/>
Lab 6 - Java Persistence Query Language (JPQL) Exercise JPQL.1 <br/>
**The Setup: **<br/>
In this exercise, you will write several JPQL queries against a given data set. Start this exercise by downloading the provided Lab6-JPQL project from Sakai, and adding the Hibernate, MySQL and log4j dependencies to it. 
The Application: The provided application uses the following flight scheduling problem domain.
![](https://github.com/Davaabayar/EA-LAB6/blob/master/task1.png)
<br/>Currently, the application simply retrieves and prints all the flight info stored in the database. Running the application should produce output that contains something like:<br/>

![](https://github.com/Davaabayar/EA-LAB6/blob/master/task1output.png)<br/>
**The Exercise**
Look through the application code, and once you feel comfortable with what it does update the JPQL queries in Application.java to retrieve the following data:
1. All flights leaving the USA with a capacity > 500
2. All airlines that use A380 (model) airplanes
3. All fights using 747 planes that don’t belong to ‘Star Alliance’
4. All flights leaving before 12pm on 08/07/2009

**Hint:** you cannot use an implicit join to traverse a One-To-Many relationship, and when you use an explicit join you should also use select in your query.
**Hint:** just like most SQL dialects JPQL expects dates to be formatted according to the ISO 8601 standard which is 'yyyy-mm-dd', not the US mm/dd/yyyy format. Times should be formatted in the 24 hour 'hh:mm:ss' format.

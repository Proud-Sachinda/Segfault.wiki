# Welcome to the Segfault wiki!
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/Logo.PNG)

Our application is a question bank  which will be used by lectures to create question papers.
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/logo1.PNG)

Our application is web based and will be able to allow lecturers to drag and drop questions onto a canvas and once completed, export that to pdf. Lecturers will also be able to create questions, categorize questions as easy, medium or hard, edit existing questions to create a variant of that question as a new question, keep track of when last and how many times a question or its variant was asked and lastly leave space for an answer and record that answer. There will be three type of questions namely multiple choice, written questions and programming questions. Lecturers will be able to create courses too.

## Below is a draft of how the application should be
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/IMG-20190223-WA0000.jpg)



### Types of questions
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/MockUp1.JPG)
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/MockUp2.JPG)
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/mockup3.png)

### A question pool
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/mockup4.JPG)

## Architecture
Our application will use a Layered Architexture model where our presentation layer is utilised by the Vaadin framework. In our Business layer we have the logic of the system itself which is also tied to external components (Latex and pdf) which will be used by the system to generate and edit test papers. In our persistance layer we have the JDBC driver which connects our application to our database which is being hosted on Heroku Postgres. Lastly is our database layer which consists of our Postgres database which stores all our data.

## Development View
### Component Diagram
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/Component%20diagram.jpg)
### Package Diagram
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/package%20diagram.jpg)

## Physical View
### Deployment Diagram
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/DeploymentDiagram.jpg)

## Logical View
### Communication Diagram
![](https://github.com/Proud-Sachinda/Segfault/blob/4f172653a517d012a6937a969593d15a59ff3320/Extra%20Resources/images/Untitled%20Diagram.jpg)



## Use Case Diagram
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/Use%20Case%20Diagram.jpg)

## Activity Diagrams
### Create Question
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/createquestion.jpg)

### Create Course
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/Untitled%20Diagram.jpg)

### Updating Question/ Create Variant
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/UpdateOrCreateVariant.jpg)

### Export Test
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/ActivityDiagramExport.jpg)

## Database Schema
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/ERD.jpg)


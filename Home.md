# Welcome to the Segfault wiki!

Our application is a question bank  which will be used by lectures to create question papers.

Our application is web based and will be able to allow lecturers to drag and drop questions onto a canvas and once completed, export that to pdf. Lecturers will also be able to create questions, categorize questions as easy, medium or hard, edit existing questions to create a variant of that question as a new question, keep track of when last and how many times a question or its variant was asked and lastly leave space for an answer and record that answer. There will be three type of questions namely multiple choice, written questions and programming questions. Lecturers will be able to create courses too.

## Below is a draft of how the application should be
### Create a new question page
![Create a new question images here](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/1.PNG)

### Types of questions
![Types of question image here](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/2.PNG)

### A question pool
![Question pool image here](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/0.PNG)

## Architecture
Our application will use a Client-Server model where the server will hold our website and database. Our database will store all the questions created, courses and  lecturer credentials which will be linked to the Wits Sakai System. On our start page lecturers will be prompted for their credentials and upon validation directed to a page where they have a choice of either creating or selecting a course. If they choose to create a course they will be redirected to the create course page and prompted for the details of the course and from there the course is entered onto the database. When creating a question the same process of redirecting to a specific page and asking for question information is repeated. When creating a variant of a question the lecturer can select the desired question and choose to edit it. Once editing is done the lecturer has two buttons which will either update the current question or create variant which will be stored onto the database as a new question. Question papers will also be stored once created on the system.





## Activity Diagrams
### Create Question
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/createquestion.jpg)

### Create Course
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/Untitled%20Diagram.jpg)

### Updating Question/ Create Variant
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/UpdateOrCreateVariant.jpg)

## Database Schema
![](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/images/ERD.jpg)
## Overall architecture of the application
![Architecture diagram](https://github.com/Proud-Sachinda/Segfault/blob/master/Extra%20Resources/IMG_20190311_140033.jpg)
# Welcome to the Segfault wiki!

Our application is a question bank  which will be used by lectures to create question papers.

Our application is web based and will be able to allow lecturers to drag and drop questions onto a canvas and once completed, export that to pdf. Lecturers will also be able to create questions, categorize questions as easy, medium or hard, edit existing questions to create a variant of that question as a new question, keep track of when last and how many times a question or its variant was asked and lastly leave space for an answer and record that answer. There will be three type of questions namely multiple choice, written questions and programming questions. Lecturers will be able to create courses too.

## Below is a draft of how the application should be
### Create a new question page
![](https://github.com/Proud-Sachinda/Segfault/blob/master/draft/images/qs1.PNG)

### Types of questions
![](https://github.com/Proud-Sachinda/Segfault/blob/master/draft/images/qs2.PNG)

### A question pool
![](https://github.com/Proud-Sachinda/Segfault/blob/master/draft/images/qs.PNG)

## Architecture
Our application will use a Client-Server model where the server will hold our website and database. Our database will store all the questions created, courses and  lecturer credentials which will be linked to the Wits Sakai System. On our start page lecturers will be prompted for their credentials and upon validation directed to a page where they have a choice of either creating or selected a course.

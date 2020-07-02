# Welcome to the WebMobile-2020Summer Web ICP7 wiki by:

 _Mounika Rachamadugu_

 _Student ID: 16297401_

 _Class ID: 30_

### Software Requirements:

**IDE:** _VisualStudioCode_

**Version Control:** _Github_

**Framework:** _Angular_

**Database:** _mongoDB_

### Lesson Overview: 

   MongoDB, Express.js, Node.js and MEAN stack

### Task: 

    Build a mean stack Library Management System Application.

### Implementation:

DB Connection: Set up MongoDB Database connection in the project to access MongoDB database using MongoDB package.

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/appjs.PNG]]


Routes : Create RESTful APIs with Express js Routes in the Project.

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/routejs.PNG]]


Schema : Define Data model schema using Mongoose package

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/schemajs.PNG]]


API Service : Here, we define the HTTP GET, PUT, POST and DELETE functionality for the respective components to consume the services. 

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/apiservicets.PNG]]

App Module TS: Import all the necassary components to use in the project in app.module.ts file

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/appmodulets.PNG]]

Command Prompt Execution : Below image shows the execution of the application.

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/cmdnpmrunstart.PNG]]

### Components created: 

As part of the project Library Management system, We should be able to add, edit, delete and view books.
For this to be implemented, created 4 Components Book Component, Book Create Component, Book Details Component, and Book Edit Component.

In Book Component, this contains a home page with button to add book and display list of books added.
In Book Create Component, the add button clicked from book component will re-direct to create form where all the details of the book can be filled and saved. 
In Book Details Component, the details of the individual book is displayed when we click on the corresponding book from List of Books in Book Component and also recently created book will also be redirected to this page. Here Delete functionality is also implemented that is when we click on the delete button in the page , book will be deleted and the list of books will be updated.
In Book Edit Component, a update form is displayed for the corresponding book clicked from the list of books in book component and here when any object is updated it is reflected in the list of books.

All this components consume respective http methods get, get by id, put, post and delete defined the in the app.service.ts file and display corresponding output in the user interface.

#### Book Component:

##### Code:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookhtml.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookcss.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookts.PNG]]

##### Output:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/home.PNG]]

#### Book Create Component:

##### Code:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookcreatehtml.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookcreatecss.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookcreatets.PNG]]

##### Output:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/createform.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/createformsave.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/updatedhome.PNG]]

#### Book Details Component:

##### Code:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookdetailshtml.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookdetailscss.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookdetailsts.PNG]]

##### Output:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/bookdetails.PNG]]

Deleted book with title Book1 from this page and below is the home page change with no Book1 in the list

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/homeafterdelete.PNG]]

#### Book Edit Component:

##### Code:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookedithtml.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookeditcss.PNG]]

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/InputCode_Images/bookeditts.PNG]]

##### Output:

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/updateform.PNG]]

Updated ISBN number for book with title Book123 and below is the home page with the updated field for the corresponding book.

[[https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/blob/master/Web_ICP7/Documentation/Output_Images/homeafterupdate.PNG]]



### [Click here for ICP Source Code](https://github.com/MounikaRachamadugu01/WebMobile-2020Summer/tree/master/Web_ICP7/Source/LibraryManagementSystem)

### [Click here for ICP Video](https://www.loom.com/share/7cec409237d242e286588920ee4149ac)


**Backend API Endpoints:**

**1. User Login:**
***


* **New User Login** (First time login):  


**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/login?user_email=test@gatech.edu
**Sample Response**: {"msg": "New User created. Login successful! Check your email to complete registration.", "success": true}  




* **Regular User Login** (Already registered):  


**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/login?user_email=test@gatech.edu
**Sample Response**: {"msg": "Login successful!", "success": true}  




* **Login with Incorrect Email Domain**:  


**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/login?user_email=test@gmail.com
**Sample Response**: {"msg": "You need to provide a gatech.edu domain!", "success": false}  




* **Login with Incorrect Credentials (Dummy for now)**:  


**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/login?user_email=test@gatech.edu
**Sample Response**: {"msg": "Either the email or the password is incorrect!", "success": false}  




  
  
  
  
  
  

**2. Get List of Classes**
***

* **Adding a New Class**:

**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/add_class?user_email=test@gatech.edu&cid=1&title=CS-7641&term=Spring2016&userRole=Student
  
**Sample Response**: {"msg": "Request Submitted for approval!", "success": true}
  


* **Trying to Add an Existing Class**:  
  
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/add_class?user_email=test@gatech.edu&cid=1&title=CS-7641&term=Spring2016&userRole=Student
  
**Sample Response**: {"msg": "Class already exists!", "success": true}
  

  
* **Adding a Class without Authentication**:
  
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/add_class?user_email=test@gmail.com&cid=1&title=CS-7641&term=Spring2016&userRole=Student
  
**Sample Response**: {"msg": "Please login to continue!", "success": false}
  
  


* **Getting a list of classes**:

**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/get_classes_?user_email=test@gatech.edu
  
**Sample Response**: {"classes": [{"isStudent": true, "name": "CS-7641", "id": "1"}, {"isStudent": true, "name": "CS-6674", "id": "3"}, {"isStudent": true, "name": "CS-7650", "id": "4"}], "success": true}
  
  

  
  



3. Get List of Quizzes
4. Get a Quiz 
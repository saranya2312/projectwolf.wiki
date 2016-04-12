**Backend API Endpoints:**

**1. User Login:**
***

    
    
* **Updated login API (11th April 2016)** *:

**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/isLoggedIn?user_email=dmistry7@gatech.edu

**Sample Response** : {"msg": "User is logged into the system.", "success": true}
   
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/isLoggedIn?user_email=dmistry7@gatech.edu

**Sample Response** : {"msg": "User is not logged in. Please turn on your bluetooth and wait for your name to show up on the screen!", "success": false}
    
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/isLoggedIn?user_email=dmistry7@gatech.edu

**Sample Response** : {"msg": "User not registered on the system!", "success": false}

    
* **First time registration** *:
    
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/verify_user?user_email=dmistry7@gatech.edu&btId=7A:3B:5C:4D:2N:9N

**Sample Response**: {"msg": "Check your email to complete registration.", "success": true}

    
* **OTP Verification** *:
   
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/verify_user_otp?user_email=dmistry7@gatech.edu&otp=9336

**Sample Response**: {"msg": "OTP Verified!", "success": true}
   
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/verify_user_otp?user_email=dmistry7@gatech.edu&otp=9337

**Sample Response**: {"msg": "Incorrect OTP provided", "success": false}


    
         
* **Start Quiz** *:
    
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/start_quiz?qid=1


**Sample Response** : {"msg": "Quiz started!", "success": true}
    

* **End Quiz** *:

   
**URL**: https://ashwyn.pythonanywhere.com/welcome/wolf/end_quiz?qid=1

**Sample Response** : {"msg": "Quiz ended!", "success": true}




    

* **Login using Bluetooth (Only to be accessed via the Instructor Chrome App)** * :

**URL** : https://ashwyn.pythonanywhere.com/welcome/wolf/btLogin?btId=7A:3B:5C:4D:2N:9N

**Sample Response** : {"msg": "Login successful", "email": "dmistry7@gatech.edu", "success": true}
    
    
  
----
  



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

* **Adding a New Class (with the right code(cid))**:

**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/add_class?user_email=test@gatech.edu&cid=1
  
**Sample Response**: {"term": "Spring2016", "success": true, "title": "CS-7641", "useRole": "Student", "cid": "1", "msg": "You have access to the class!"}
  


* **Adding a New Class (with the wrong code(cid))**:  
  
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/add_class?user_email=test@gatech.edu&cid=10
  
**Sample Response**: {"msg": "You don't have access to this class!", "success": false}
  

  
* **Adding a Class without Authentication**:
  
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/add_class?user_email=test@gmail.com&cid=1
  
**Sample Response**: {"msg": "Please login to continue!", "success": false}
  
  
  
    

* **Getting a list of classes**:

**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/get_classes_?user_email=test@gatech.edu
  
**Sample Response**: {"classes": [{"isStudent": true, "name": "CS-7641", "id": "1"}, {"isStudent": true, "name": "CS-6674", "id": "3"}, {"isStudent": true, "name": "CS-7650", "id": "4"}], "success": true}
  
  

  
    
 

**3. Get List of Quizzes**
***
  
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/get_quizzes?user_email=test@gatech.edu&cid=1
    

**Sample Response**: {"isStudent": true, "className": "CS-7641", "quizzes": [{"qid": 1, "inProgress": true, "name": "Quiz 1", "isDone": false}, {"qid": 2, "inProgress": true, "name": "Quiz 2", "isDone": false}], "success": true}

**List of quizzes (with incorrect authentication)**:

**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/get_quizzes?user_email=test@gmail.com&cid=1
      

**Sample Response**: {"msg": "Please login to continue!", "quizzes": [], "success": false}


**4. Get a Quiz**
***

**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/get_quiz?user_email=test@gatech.edu&qid=1
   
     

**Sample Response**: {"className": "CS-7641", "dependsOnLocation": true, "name": "Quiz 1", "success": true, "isStudent": true, "bName": "", "questions": [{"text": "Are you in the class?", "options": [{"code": "A", "text": "Yes", "oid": 1}, {"code": "B", "text": "No", "oid": 2}], "s_no": "1"}, {"text": "Will it rain today?", "options": [{"code": "A", "text": "Yes", "oid": 1}, {"code": "B", "text": "No", "oid": 2}, {"code": "C", "text": "Maybe", "oid": 3}], "s_no": "2"}], "inProgress": true, "isDone": false}


    
**5.Logout**
***

    
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/logout?user_email=test@gatech.edu

**Sample Response**: {"msg": "Logout successful!", "success": true}

    

**6.Submit a response**
***

   
    
**URL**: http://ashwyn.pythonanywhere.com/welcome/wolf/submit?user_email=test@gatech.edu&qid=1&response={"1":"A", "2":"B"}

  
   
**Sample Response**: {"success": true}

     
   
**7.Results**

**URL**:http://ashwyn.pythonanywhere.com/welcome/wolf/get_quiz?user_email=ta@gatech.edu&qid=1

   
**Sample Response**: {"className": "CS-7641", "dependsOnLocation": true, "name": "Quiz 1", "success": true, "isStudent": false, "bName": "", "questions": [{"text": "Are you in the class?", "totalAnswered": 4, "correctOption": "A", "options": [{"code": "A", "text": "Yes", "oid": 1, "numResponses": 4}, {"code": "B", "text": "No", "oid": 2, "numResponses": 0}], "s_no": "1"}, {"text": "Will it rain today?", "totalAnswered": 4, "correctOption": "B", "options": [{"code": "A", "text": "Yes", "oid": 1, "numResponses": 0}, {"code": "B", "text": "No", "oid": 2, "numResponses": 4}, {"code": "C", "text": "Maybe", "oid": 3, "numResponses": 0}], "s_no": "2"}], "inProgress": false, "isDone": true}



     
     
    
    
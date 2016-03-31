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




2. Get List of Classes
3. Get List of Quizzes
4. Get a Quiz 

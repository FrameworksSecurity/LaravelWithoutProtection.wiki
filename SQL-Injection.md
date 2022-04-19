_In this section, you will learn how to hack a Database using malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/NWybWKt"><img src="https://i.ibb.co/kqSvqX5/pageIni.jpg" alt="pageIni" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE posts RENAME hacked; (SELECT * FROM posts where '1'='1`

<a href="https://ibb.co/6H5NxZG"><img src="https://i.ibb.co/8rVXpBG/sqlinjection1.png" alt="sqlinjection1" border="0"></a>

5. Click on "Submit"

<a href="https://ibb.co/vPcq8Lr"><img src="https://i.ibb.co/yyNPJgM/sqlinjection2.png" alt="sqlinjection2" border="0"></a>

As you can see, the data was saved successfully, even though you have entered a SQL query, the Web Application is protected against any query inserted in the Web Application' Database.

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_laravel.**"_

_1c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7zFvk37/xss4.jpg" alt="xss4" border="0"></a>

<a href="https://ibb.co/ScmXTF0"><img src="https://i.ibb.co/T10BX9R/sqlinjection3.png" alt="sqlinjection3" border="0"></a>

**_With this project, you avoided a SQL query being executed in the Database making issues like data erasing, data leaking, etc._**

## Applied Code to Protection

This Web Application is protected against SQL Injection by using [Eloquent](https://laravel.com/docs/9.x/eloquent), an ORM (object-relational mapper) that makes it enjoyable to interact with your database. you can check it on [app-> Http-> Controllers-> PostController.php (Line 33)](https://github.com/FrameworksSecurity/LaravelWithProtection/blob/master/app/Http/Controllers/PostController.php).

<a href="https://ibb.co/ncT73Vv"><img src="https://i.ibb.co/C7qbJXZ/sqlinjection4.png" alt="sqlinjection4" border="0"></a>
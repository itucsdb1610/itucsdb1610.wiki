## Page for yucelmuh -> Muhammed Kadir Yücel (150140119)
#Milestone 4
**User Signup**
Where adding into USERS table occurs with "INSERT INTO..." query. Sign Up(user adding) form resides in index.html#signupform. User has to fill all boxes given in the form. When user clicks "Sign Up" button, user will be added to table, for test purposes there is "DROP table" button to delete table from database.

[![signupform.png](https://s21.postimg.org/loo83uggn/signupform.png)](https://postimg.org/image/6spow951v/)

**List All Users**
Where listing all users in USERS table with "SELECT..." query. Users can be listed only by administrator but for demo purposes, all users that can access web site can list by accessing /userslist page. List will show profile picture, name, surname, username and E-Mail of user with provided edit and delete buttons. On the top of the page, add user button will redirect user to the sign up form.

[![listusers.png](https://s16.postimg.org/8v7mqj3qd/listusers.png)](https://postimg.org/image/7sxg7zkwx/)

**Edit User Info**
When user clicks edit button on users list, application will be redirected to the "/useredit/<username>" page, it will fill the input elements of form with information from table, this is where "SELECT..." query works. By clicking "save" button on the page "UPDATE..." query will be executed for that user. If password input is blank, than password will not be changed but if user enters some password, password will change. "Delete user" button will redirect application to deleting user.

[![edituser.png](https://s16.postimg.org/ptycr5eat/edituser.png)](https://postimg.org/image/iqqhbj8v5/)

**Delete User**
When user clicks delete buttons on "Users List" or "User Edit" pages, application will be redirected to "/userdelete/<username>" page, this page will execute "DELETE..." query on USERS table if user confirms delete operation.

[![confirmuserdelete.png](https://s22.postimg.org/89ay0aq35/confirmuserdelete.png)](https://postimg.org/image/52gego5n1/)

#Milestone 2
**layout.html**
Page that is base page template. Contents inside black bars represent the layout page. Between these black bars, other pages will be represented. For test purposes, on Bluemix, layout works like user logged in!

_**After user logs in, top part**_
[![afterloginto.png](https://s15.postimg.org/xjfi2o8kb/afterloginto.png)](https://postimg.org/image/upccp86dz/)

_**Before user logs in, top part**_
[![beforeloginto.png](https://s22.postimg.org/wzptqpy81/beforeloginto.png)](https://postimg.org/image/nrxla0r5p/)

_**Bottom part**_
[![bottompart.png](https://s4.postimg.org/i2l40qnsd/bottompart.png)](https://postimg.org/image/is3wd3obt/)


**index.html**
Page that shows for guest users. It has signup form, summary of trending performing arts and little information about platform.
[![shot-20161016-2837-1tjls9y.jpg](https://s21.postimg.org/hpm0az0fb/shot_20161016_2837_1tjls9y.jpg)](https://postimg.org/image/n10wvomhv/)

**searchresult.html**
This page will list results for search queries.
[![searchresults.png](https://s21.postimg.org/ghd8temqf/searchresults.png)](https://postimg.org/image/e01hm52tv/)

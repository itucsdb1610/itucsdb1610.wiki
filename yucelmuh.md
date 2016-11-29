# Page for yucelmuh -> Muhammed Kadir Yücel (150140119)
##Milestone 5
### Genres that Users Interested In
For this milestone we have improved the application, now application understands which user logged in to system and each user can add genres to their profile that thay are interested in. Genre table, holds user's username(which is primary key for users table) as a foreign key that references users table and holds genre and also importance of genre. Importance of genre can be thought as order of genre. User gives points to the genres, for example a user can like Comedy genre but hate the Horror genre.

**Listing Genres**
Genres of users that they are interestedin are listing on their own profile which ordered by importance.

[![select_genres.jpg](https://s18.postimg.org/89nrktlhl/select_genres.jpg)](https://postimg.org/image/9bxy3d4at/)

**Adding Genres**
Users can add genres by editing their profile info. To edit their profile info, users should go to their profile page first and they can find a "Pencil" iconed button that will redirect them to their profile edit page. On this page, users can find button named as "Edit Genres" button, clicking this button will redirect them to genre editing page. On this page, users should choose genre and importance of genre for them then click add button. If a genre added before, user could not be able to add it again. To change a genre's importance user should edit the genre from the given list below adding form.

[![add_genres.jpg](https://s14.postimg.org/lk5c09cb5/add_genres.jpg)](https://postimg.org/image/uf66as13h/)

**Editing Genres**
On the genre edit page, users can see a list of genres they have added to their list. Users can click the button named "Edit" of the required genre that they want to edit. Users can only edit the importance of that genre.

[![edit_genre.jpg](https://s14.postimg.org/w5syyg1q9/edit_genre.jpg)](https://postimg.org/image/gkbnehprx/)

**Deleting Genres**
To delete the information about genre that they have added to their profile. Users can click button named "Delete" near to the genre, genre will be deleted immediately and user will be redirected to the users list page.

### User Following Mechanism
Application got new feature that users can follow each other and users will be able to see users' actions that they are following. Each user can follow or unfollow other users but goint to other users' profile pages. Users can find other users from search box, search function will search for user's real name and surname, their username and their email addresses.

**Listing Follow Lists**
User can list himself/herself follow list and also other users' list, to do that user should go to the required profile page. It can be seen that profile will show number of people that user follows and number of people that are following user. If user clicks that link a list of users will be shown on screen. USERFOLLOW table holds 2 usernames that are referencing users table one of them for follower and one of them for followed user, also this table holds following date and time.

[![following_users.jpg](https://s17.postimg.org/qjviqqokf/following_users.jpg)](https://postimg.org/image/zewd19dcr/)

[![follow_list_user.jpg](https://s13.postimg.org/en4ot940n/follow_list_user.jpg)](https://postimg.org/image/w0ez83zbn/)

**Following A User**
If user enters a profile that he/she does not follow, ther will be a green button named as "Follow" next to the name of the user. If user clicks the follow button, he/she will follow that user. It will add a tuple that will contain following user's username, followed user's username and current time to table.

[![user_follow.jpg](https://s22.postimg.org/bg6gfvmkx/user_follow.jpg)](https://postimg.org/image/3nfsnwglp/)

**Unfollowing A User**
If user enters a profile that he/she already followed before. There will be red button named as "Unfollow" will appear next to the user's name. If user clicks that button, tuple will be deleted from table that contains following as logged in user, followed as username of profile page.

[![user_unfollow.jpg](https://s22.postimg.org/c2bypn2m9/user_unfollow.jpg)](https://postimg.org/image/5omvmdxq5/)

Since editing following status would be meaningless, we didnot implemented update operation for user follows. User can follow and unfollow each other user.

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

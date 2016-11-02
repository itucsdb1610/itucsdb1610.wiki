# Furkan Özçelik 150140128
# Project Milestone 4

Contents list can be accessed by a link in admin panel. Admins can also use this page for editing and deleting purposes. Contents list page uses "SELECT" function in database and fetches all of the contents. Every content page can be accessed by contents list through link from title or picture of content like seen in second screenshot.
![contentslist html](https://s22.postimg.org/dfuczjyg1/contentlist.jpg)
![contentslist html](https://s22.postimg.org/q5ylcn6e9/content.jpg)
Content delete can be accessed by clicking cross buttons in contents list page. It checks whether this operation was made intentionally in a new page and asks admin if he/she is sure to do this operation. It uses "DELETE" function in database operation, controls if content ids are match.
![contentdelete html](https://s22.postimg.org/j5f6xlu01/delete.jpg)
Content delete can be accessed by clicking pencil button in contents list page. Admins are directed to a form page to update current content with new informations. It uses "UPDATE" function in database operation, controls if content ids are match.
![contentedit html](https://s22.postimg.org/qmoectjj5/edit.jpg)

Add Content is in admin panel page. It has a form to fill content's properties then form uses python function to create "CONTENT" table if it doesn't exist then inserts a row of content to it.
![admin html](https://s22.postimg.org/iopdxfgv3/add.jpg)

# Project Milestone 2
##-> "/content" page
Content page contains theater plays. At top of the page there are title, writer and stage manager of plays.
 At bottom leftside as seen there are properties of play like brief information, duration and cast.
 At the right of the page shows friends who are following this play.   


![content html](https://s12.postimg.org/o9gxok74d/Ekran_Al_nt_s.jpg)


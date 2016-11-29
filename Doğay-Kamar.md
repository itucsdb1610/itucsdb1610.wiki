# MILESTONE 5
**/actor ( Edit )** After the edit, through this page now only INSERT and SELECT operations are done. Actors can now be searched with a name entry. The entry may be a name or a surname. Delete and edit operations are now done through searching an actor/actress.

![](http://i.hizliresim.com/0l7azo.png)

**/actorlist ( Edit )**This page now list all actors/actresses by a given entry, or all list if clicked the relevant button in actor.html. Next to each actor information, delete and edit buttons are introduced, these 2 operations are now executed through these buttons.

![](http://i.hizliresim.com/41L3zJ.png)

**CAST TABLE**

**/contentslist (Edit) (Previously created by Furkan Özçelik)** A button is edit next to each content to modify the cast of that specific content. Clicking on that redirects you to a page where you can see the cast and modify it.

![](http://i.hizliresim.com/JqpMDj.png)

**/castedit/<contentid>** This is the page where you modify the cast of a play, or just add an actor/actress to the cast. List is seen empty if no actor/actress is inserted to the cast of the specific play pointed by contentid in URL. If actor/actress is going to be added, either the actor table can be list with all entries, or an actor/actress can be searched. The cast shown here is also can be seen in the content page itself (URL for /content/<contentid> )

![](http://i.hizliresim.com/OVR5DP.png)

**/castlist/<contentid>** This page shows the results of the actor/actress search from "/castedit/<contentid>" page. Here you can check the checkboxes next to each actor that you want to include in the cast of the specific play pointed by contentid in URL. For each actor/actress checked, ORD value must be changed, too. 

![](http://i.hizliresim.com/zam1M9.png)

# MILESTONE 4
**actor.html** This page will be accessible through an admin panel and will have forms to add, delete and edit actors/actresses. At the moment, for the test purposes it is getting ID to delete and edit, but the page will be edited so that list for a search result by name/surname will be shown and edit/delete operations can be done through the search results. Also there is a button to list all actors/actresses
![actor.html](https://s14.postimg.org/nyrtwi7hd/Ekran_Alıntısı.png)

**actorlist.html** This page shows the list of all actors in the table. Right now it is possible to add empty values for name/surname/birthday, but this is going to be fixed.
![actorlist.html](https://s14.postimg.org/lvheou7oh/Ekran_Alıntısı2.png)

# MILESTONE 2
**profile.html** Template for profile page of a user. Gray picture is a fill for profile picture, leftside of the page introduces user's sharings and comments while there are other features containing information about user on the right side.
![profile.html](https://s17.postimg.org/y5iw9kkpr/Ekran_Al_nt_s.png)
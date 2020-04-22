Follow all the steps detailed in [Implementation](https://github.com/priyankachapala/react-project/wiki/Implementation-Of-Bike-Sharing) 

Now Login into subscriber dashboard using LoginId = 143

### User to User relationship

 Click the Update Account Button and Enter the required details.<br/>
 Now change the user type to Customer and press submit.<br/>
 Press Back and login Again Using the  ID - 143<br/>
 Press Submit and you will be directed to the customer dashboard. <br/>
 Here you can observe that user with Id-143 will be converted from Subscriber to Customer. <br/>

### User Search List of Domain Objects

* Subscriber and Customer Search List
Login with Id-1 and click View stations. This will redirect to a page with a list of stations
Similarly with Id-2. Customers and Subscribers can view stations.
Subscribers can also list all the trips taken.

* Admin Search List
Login with Id-237. The index page will get redirected to the admin dashboard. 
Click on View Stations. Admin Dashboard gets redirected to LIst of Stations and with additional Buttons on the top.
Now press Trips between stations Button.
The page gets redirected to form and enter stations Ids - 24, 329( for eg)
A list of trips will be returned.
Return Back and Now Press View Users Button.
The page gets redirected to a list of users and additional buttons on the top.
Press the buttons and a form pops up for entering an Id, Enter any Id -1 (for example).
The page will get redirected to the results of a specific user.

Admin can also check the Total amount by pressing the Button Total Amount.

### User and domain Object relation

Press the Id-1 and login to the Subscriber dashboard. Now you will be able to book a ride.
Enter the Id=1, From Station id = 24, to Station Id = 329 and Press Submit.
The page gets redirected to the Finish Ride page.

Enter the Id again and choose the Mode of Payment. Press Submit.
Now a trip will be created in the Database and you can check this by pressing the trips taken by the user button.
Enter Id and Press Submit. You can observe the new ride is added to the list.

You can also view the same information in Admin DashBoard( Login Id= 237).

### User related Updates

Login in either as a Subscribe or Admin. You can find an option Update account. Press the button to update the information.
The subscriber can change his subscription plans, occupation or he can also choose to become a customer













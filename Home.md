# Project Milestones<br>

## Group Milestones
<details> <summary>Show Section</summary>
Milestones are due the Saturday 11:59pm MT of each week.

### Week 08
- All classes are created and in the repository with public methods and data created.<br>
- The methods do not need to do anything at this time other than accept and return the
expected data types to verify that everything will communicate with each other.<br>
- Graphic interfaces are not necessary for this milestone.<br>

### Week 12
- All classes are finished completely so that full product testing and debugging can begin
this week.<br>

### Week 13
- Testing is finished<br>
- Project is submitted.<br>
</details>

***

## DataEntry, StorageItem, StorageItemPresenter Class (Nathan)
<details> <summary>Show Section</summary>

### Week 08
- Group Milestone: All public methods and data are ready so that other classes can
interact with this class.<br>
- This class will create a new StorageItem class, store some preset data to it and then
send that storageItem to the Database class.<br>
- This class will call the Database class to get existing StorageItems. This will be used
later for the autofill option on the entry form.<br>

### Week 09
- The user interface will be created and the data entered will be saved to the StorageItem
class.<br>
- The StoreItem class being given to the Database class will have user data instead of
preset data now.<br>
- DataValidation will be performed before the StorageItem is given to the Database class.
- If an expiration date is not included, a default shelf life and expiration will be assigned.<br>

### Week 10
- Integration of a barcode / QR scanner will be completed.<br>
- Autofill will be added to the entry form.<br>

### Week 11
- The ability to import items from an external file will be added.<br>

### Week 12
- Group Milestone: All classes are finished completely so that full product testing and
debugging can begin this week.<br>

### Week 13
- Group Milestone: Testing is finished and the project is submitted.<br>
</details>

***

## InventoryList, ListPresenter, ExpireNotices Classes (Chad)
<details> <summary>Show Section</summary>

### Week 08
- Group Milestone: All public methods and data are ready so that other classes can
interact with this class.<br>
- The InventoryList class will call the Database class to get existing StorageItems and sort
them according to the sort by method selected from ListPresenter. Default is to sort by
expiration date. Alternative is a list of items sorted by food category.<br>
- The ExpireNotices class gets the desired time the user would like to be notified before
an item expires. This pref to passed to the dashboard and to setup notifications.<br>

### Week 09
- The user interface will be created for the list of items to be displayed on List Screen
rough layout.
- ExpiryNotices notification to user proof of concept completed.<br>

### Week 10
- Ability to edit items from the List Screen rough layout will be ready with buttons and
linking to DataEntry class started.<br>
- Setup ExpiryNotices likely using WorkManager API and an AlarmManager to process
notifications even when app not running.<br>

### Week 11
- List Screen completed and fully linked with the DataEntry class.<br>
- Link the ExpiryNotices alarms to expiring items in the Database.<br>

### Week 12
- Group Milestone: All classes are finished completely so that full product testing and
debugging can begin this week.<br>

### Week 13
- Group Milestone: Testing is finished and the project is submitted.<br>
</details>

***

## Dashboard, DashboardPresenter and FoodCategoryPresenter (Ricardo)
<details> <summary>Show Section</summary>

### Week 08
- Group Milestone: All public methods and data are ready so that other classes can
interact with this class.<br>
- These classes will have the skeleton process but will not display or calculate anything.<br>

### Week 09
- The classes will be able to get data from the StorageItem and the items will have its unit
of measure, quantity and type of food but nothing will be displayed yet.<br>

### Week 10
- The FoodCategoryPresenter will be able to display the list from the user.<br>
- The Dashboard should at least have a default pie chart if the user has not entered any
items yet and will display default quantities.<br>
- Dashboard will have the function that will get the data from the database and should be
able to display a pie chart<br>

### Week 11
- The notifications with the expiration will be displayed in the same screen of the
Dashboard.<br>
- The dashboard will be able to get data from the user, and create and display the pie
chart, and the expired notifications if any.<br>

### Week 12
- Group Milestone: All classes are finished completely so that full product testing and
debugging can begin this week.<br>

### Week 13
- Group Milestone: Testing is finished and the project is submitted.<br>
</details>

***

## User, UserPresenter, FoodCategory, and Query (John)
<details> <summary>Show Section</summary>

### Week 08
- Group Milestone: All public methods and data are ready so that other classes can
interact with this class.<br>

### Week 09
- A database will be created and linked to the project.<br>
- The Query and FoodCategory classes are complete.<br>
- The User and UserPresenter classes accept user input and provide a registration
function.<br>

### Week 10
- Data is able to be transferred back and forth between the app and the database.<br>
- The User and UserPresenter classes provide the login function with validation<br>

### Week 11
- User Login screen is complete.<br>

### Week 12
- Group Milestone: All classes are finished completely so that full product testing and
debugging can begin this week.<br>

### Week 13
- Group Milestone: Testing is finished and the project is submitted.<br>
</details>
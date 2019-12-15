# PHP-project: Taskmanager

## PROJECT DESCRIPTION

Taskmanager is a small app that was made for keeping records of information. Information consists of two things task and person responsible for it. The app is much like a todo-list. The app displays saved information from the database to user and user can add ,edit/update and delete the records in the database. It also has message function created with JavaScript that tells user if all the input fields are not filled with needed information.

## HOW TO USE

### Normal View
![Normal](https://github.com/PetteriHavia/Taskmanager-PHP-project/blob/master/Wiki%20images/taskmanager.jpg)
This is the normal view of the application. User has two input fields where he/she can insert information and list it to the database and after that the application will fetch the data and display it. It has no data inside it so it can't display anything at the moment. Clear button is used to remove all the listed items at the same time, this also resets the database id numbering.


### Add information
![Add](https://github.com/PetteriHavia/Taskmanager-PHP-project/blob/master/Wiki%20images/add.jpg)

### Display information
![Display](https://github.com/PetteriHavia/Taskmanager-PHP-project/blob/master/Wiki%20images/display.jpg)
After user has clicked the list button the application will save the data to database and displays them. The listed data has two manage options "edit" and "delete". Once user clicks delete button the information will be removed from the database and is no longer displayed on the screen.

### Edit and Update
![edit and update](https://github.com/PetteriHavia/Taskmanager-PHP-project/blob/master/Wiki%20images/edit_and_update.jpg)

When user has clicked "edit" button the application will fetch the data of that row from the database, using the row id. The data is then displayed in the two input fields and can now be edited. The "list" button will turn in to Update button after edit has been clicked. Once the user clicks "Update" the information that the input fields currently have will be saved over the old information. 
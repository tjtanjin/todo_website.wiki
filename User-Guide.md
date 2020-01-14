# Todo Manager User Guide (Outdated New features yet to be included)
## Content Page
1. Users
    * [Creating Account](#creating-account)
    * [Logging in](#logging-in)
    * [Updating Account](#updating-account)
    * [Deleting Account](#deleting-account)
2. Tasks
    * [Overview](#overview)
    * [Creating Task](#creating-task)
    * [View Task Details](#view-task-details)
    * [Updating Task](#updating-task)
    * [Deleting Task](#deleting-task)
    * [Completing Task](#completing-task)
    * [Overdue Task](#overdue-task)
    * [Searching Task](#searching-task)
3. Admins
    * [View User Details](#view-user-details)
    * [View User Tasks](#view-user-tasks)
    * [Updating User](#updating-user)
    * [Deleting User](#deleting-user)
## Users
### Creating Account
* Navigate to https://todo-manager.tjtanjin.com/signup which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/signup.png|alt=signup page screenshot]]
* Enter your username, email and password to signup. You may receive error messages informing you of the input requirements. Upon successful signup, you will receive an email (check your spam box too!) that is as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/email.png|alt=welcome email screenshot]]
### Logging in
* Navigate to https://todo-manager.tjtanjin.com/login which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/login.png|alt=login page screenshot]]
* Enter your email and password to login. Upon successful login, you will be brought back to the homepage as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/welcome.png|alt=welcome page screenshot]]
### Updating Account
* Navigate to https://todo-manager.tjtanjin.com/profile which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/profile.png|alt=profile page screenshot]]
* Click on the edit profile button which will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/editprofile.png|alt=edit profile modal screenshot]]
* Edit your information and confirm the changes by typing in your password. The same applies to changing your password.
### Deleting Account
* Navigate to https://todo-manager.tjtanjin.com/profile which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/profile.png|alt=profile page screenshot]]
* Click on the delete user button which will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/deleteprofile.png|alt=delete profile modal screenshot]]
* Confirm the deletion of your account by typing in your password.
## Tasks
### Overview
* Navigate to https://todo-manager.tjtanjin.com/dashboard which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/dashboard.png|alt=dashboard page screenshot]]
* The dashboard provides an overview of information pertaining to your tasks. Mouse over the titles of the various cards on the dashboard to read a short explanation tooltip. Note that to ensure your dashboard is as personalised as possible, users should refrain from deleting completed or overdue tasks. This will impact your task completion score, task categories breakdown, notice message as well as statistics.
### Creating Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the create new task button at the bottom which will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/createtask.png|alt=create task modal screenshot]]
* Upon successful task creation, your new task will be shown in the table on tasks page.
### View Task Details
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the info button beside the task you wish to view details under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/detailstask.png|alt=details task modal screenshot]]
* Click on the close button to dismiss the modal.
### Updating Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the wrench button beside the task you wish to edit under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/edittask.png|alt=edit task modal screenshot]]
* Upon successful update of your task, the updated task information will be shown in the table on tasks page.
### Deleting Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the cross button beside the task you wish to delete under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/deletetask.png|alt=delete task modal screenshot]]
* Upon successful deletion of your task, the deleted task will be removed completely from the table on tasks page.
### Completing Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the check button beside the task you wish to mark as complete under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/completetask.png|alt=complete task modal screenshot]]
* Upon successful completion of your task, the priority of the completed task will be updated to "Completed".
### Overdue Task
Note that the app automatically tracks the deadline of your tasks and marks the priority of those not completed by the stipulated date as overdue. This will affect your task completion score that is reflected on your dashboard page.
### Searching Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the search bar on the top left side of the table to choose the type of search before entering the search word. You may also use the dropdown on the top right side of the table to identify the different tasks you wish to search from (Completed, In-progress, Overdue & All tasks).
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/searchtask1.png|alt=search task screenshot]]
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/searchtask2.png|alt=search task screenshot]]
* The table will update automatically based on your search inputs.
## Admins
`Due to the possibility of real emails being provided by users for signup email, the admin role will not be open to public as to protect user information. This part of the guide serves to demonstrate the role of an admin.`
### View User Details
* Navigate to https://todo-manager.tjtanjin.com/users which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/users.png|alt=users page screenshot]]
* Click on the info button beside the user you wish to view details under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/detailsuser.png|alt=details user modal screenshot]]
* Upon successful update to the user, the updated user information will be shown in the table on users page.
### View User Tasks
* Navigate to https://todo-manager.tjtanjin.com/users which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/users.png|alt=users page screenshot]]
* Click on the tasks button beside the user you wish to view tasks under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/usertasks.png|alt=user tasks modal screenshot]]
* Admins are allowed to view details, edit and delete the tasks of other users.
### Updating User
* Navigate to https://todo-manager.tjtanjin.com/users which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/users.png|alt=users page screenshot]]
* Click on the wrench button beside the user you wish to edit under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/edituser.png|alt=edit user modal screenshot]]
* Upon successful update to the user, the updated user information will be shown in the table on users page.
### Deleting User
* Navigate to https://todo-manager.tjtanjin.com/users which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/users.png|alt=users page screenshot]]
* Click on the cross button beside the user you wish to delete under the column "Actions/Tools". This will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/deleteuser.png|alt=delete user modal screenshot]]
* Upon successful deletion of the user, the user will be removed completely from the table on the users page.
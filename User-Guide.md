# Todo Manager User Guide
## Content Page
1. Users
    * [Creating Account](#creating-account)
    * [Logging in](#logging-in)
    * [Reset Password](#reset-password)
    * [Updating Account](#updating-account)
    * [Deleting Account](#deleting-account)
2. Tasks
    * [Creating Task](#creating-task)
    * [View Task Details](#view-task-details)
    * [Updating Task](#updating-task)
    * [Deleting Task](#deleting-task)
    * [Completing Task](#completing-task)
    * [Overdue Task](#overdue-task)
    * [Searching Task](#searching-task)
    * [Sorting Task](#sorting-task)
    * [Downloading Task](#downloading-task)
    * [Email Reminder](#email-reminder)
    * [Telegram Reminder](#telegram-reminder)
3. Admins
    * [View User Details](#view-user-details)
    * [View User Tasks](#view-user-tasks)
    * [Updating User](#updating-user)
    * [Deleting User](#deleting-user)
3. Others
    * [Dashboard](#dashboard)
    * [Chatbot](#chatbot)

## Users
### Creating Account
* Navigate to https://todo-manager.tjtanjin.com/signup which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/signup1.png|alt=signup page screenshot]]
* Enter your username, email and password to signup. You may receive error messages informing you of the input requirements. Upon successful signup, you will be shown the popup below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/signup2.png|alt=signup page screenshot screenshot]]
* At the same time, you will also receive a verification email (check your spam folder too!) that looks like this:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/email.png|alt=verification email screenshot]]
* Click on the verify account button and upon successful verification, you will see the following page displayed:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/signup4.png|alt=signup page screenshot]]
* If your verification token has expired, you can request for a new token by logging in and clicking on the resend verification link button when prompted as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/signup5.png|alt=signup page screenshot]]
### Logging in
* Navigate to https://todo-manager.tjtanjin.com/login which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/login.png|alt=login page screenshot]]
* Enter your email and password to login. Upon successful login, you will be brought back to the homepage as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/welcome.png|alt=welcome page screenshot]]
### Reset Password
* Navigate to https://todo-manager.tjtanjin.com/forgotpassword which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/resetpassword1.png|alt=reset password screenshot]]
* Enter your email and click on the send token button and a popup will show as below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/resetpassword2.png|alt=reset password screenshot]]
* Check your email (check your spam folder too!) as shown below for the token and use it in the popup above to reset the password for your account.
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/resetpassword3.png|alt=token email screenshot]]
### Updating Account
* Navigate to https://todo-manager.tjtanjin.com/profile which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/profile.png|alt=profile page screenshot]]
* Click on the edit profile button or change password button to bring up the respective modals below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/editprofile.png|alt=edit profile modal screenshot]]
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/changepassword.png|alt=change password modal screenshot]]
* Edit your information and confirm the changes by typing in your password.
### Deleting Account
* Navigate to https://todo-manager.tjtanjin.com/profile which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/profile.png|alt=profile page screenshot]]
* Click on the delete user button which will bring up the modal as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/deleteprofile1.png|alt=delete profile modal screenshot]]
* Confirm the deletion of your account by typing in your password. Upon account deletion, you will receive the farewell email below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/deleteprofile2.png|alt=farewell email screenshot]]
## Tasks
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
Note that the app automatically tracks the deadline of your tasks and marks the priority of those not completed by the stipulated date as overdue. An example of overdue tasks is as shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/overdue.png|alt=overdue tasks screenshot]]
* This will affect your task completion score that is reflected on your dashboard page.
### Searching Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the search bar on the top left side of the table to choose the type of search before entering the search word. You may also use the dropdown on the top right side of the table to identify the different tasks you wish to search from (Completed, In-progress, Overdue & All tasks).
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/searchtask1.png|alt=search task screenshot]]
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/searchtask2.png|alt=search task screenshot]]
* The table will update automatically based on your search inputs.
### Sorting Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the sort button beside the headers (task name, priority and deadline) to sort your tasks accordingly. In the screenshot below, the tasks are sorted by priority:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/sorttask.png|alt=sort task screenshot]]
* The table will update automatically when you click the sort button.
### Downloading Task
* Navigate to https://todo-manager.tjtanjin.com/tasks which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/tasks.png|alt=tasks page screenshot]]
* Click on the download task button at the bottom of the page to download your tasks into an excel file as shown in the screenshots below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/downloadtask.png|alt=download task screenshot]]
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/excel.png|alt=excel task screenshot]]
### Email Reminder
* Navigate to https://todo-manager.tjtanjin.com/profile which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/profile.png|alt=profile page screenshot]]
* Click on the toggle button beside email reminders to turn your email reminders on or off:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/emailnotifications.png|alt=email notifications screenshot]]
* If your email notifications are turned on, you will receive daily email reminders at 12am for your tasks expiring within the next 3 days. You will not receive any email if none of your tasks are expiring within this 3 day period. Reminder emails are as below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/reminderemail.png|alt=reminder email screenshot]]
### Telegram Reminder
* Navigate to https://todo-manager.tjtanjin.com/profile which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/profile.png|alt=profile page screenshot]]
* By default, the toggle button for telegram reminders is disabled as seen below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/telegramnotifications1.png|alt=telegram notifications screenshot]]
* To enable it, you need to link your todo manager account with your telegram account. Click on the telegram handle button and you will be shown the popup below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/telegramnotifications2.png|alt=telegram notifications screenshot]]
* Enter your telegram handle, save it, then go to our telegram bot [(@todomanager_bot)](https://t.me/todomanager_bot) and send the command /link **_your_email_**. An example of this step is shown below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/telegramnotifications3.png|alt=telegram notifications screenshot]]
* Upon linking your accounts, you can go back to profile page and turn on telegram notifications reminder:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/telegramnotifications4.png|alt=telegram notifications screenshot]]
* Note that if you change your telegram handle through your profile, your account will be automatically unlinked and you will need to re-link your account on telegram again.
* If your telegram notifications are turned on, you will receive daily telegram reminders at 12am for your tasks expiring within the next 3 days. You will not receive any telegram message if none of your tasks are expiring within this 3 day period. Reminder telegram messages are as below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/remindertelegram.png|alt=reminder telegram message screenshot]]
## Admins
`Due to the possibility of real emails being provided by users for signup email, the admin role will not be open to public so as to protect user information. This part of the guide serves to demonstrate the role of an admin.`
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
* Admins are allowed to view details, edit, delete and download the tasks of other users. They can also download an excel file containing all users.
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
## Others
### Dashboard
* Navigate to https://todo-manager.tjtanjin.com/dashboard which will bring up the page below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/dashboard.png|alt=dashboard page screenshot]]
* The dashboard provides an overview of information pertaining to your tasks. Mouse over the titles of the various cards on the dashboard to read a short explanation tooltip. There are also numerous buttons to aid users with navigation from the dashboard.
* Note that to ensure your dashboard is as personalised as possible, users should refrain from deleting completed or overdue tasks. This will impact your task completion score, task categories breakdown, notice message as well as statistics.
* Notice messages and task completion messages change depending on your task categories and score, keep an eye out for them!
### Chatbot
* To aid users with using our application, a helpful chatbot sits at the bottom right corner of every page to answer questions that users might have. Click on the chat bubble and you will see the chat below:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/chatbot1.png|alt=chatbot screenshot]]
* In many cases, the chatbot provides direct assistance to users by providing them with buttons to aid them with their issue. For example, the screenshot below depicts the forgot password scenario where the chatbot provides the user with the forget password button:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/chatbot2.png|alt=chatbot screenshot]]
* Upon clicking the button, the page jumps to the relevant page:
[[https://github.com/tjtanjin/todo_website/blob/master/public/images/chatbot3.png|alt=chatbot screenshot]]
* There are many more features within the bot, such as the entertain me option. Do check them out!
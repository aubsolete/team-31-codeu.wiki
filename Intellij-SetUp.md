
1. Install IntelliJ IDEA Ultimate Edition

* IntelliJ comes in two editions: Community and Ultimate edition. We will be using the Ultimate edition because it comes with some features that I suspect will be useful over the course of our project. Unfortunately the Ultimate edition requires a paid license . Fortunately they offer a student program that gets you a free license. Use your school email to [apply for the student license here](https://www.jetbrains.com/student).

* Once you have the student license [download IntelliJ Ultimate edition](https://www.jetbrains.com/idea/download/). Open the application(I suspect it'll ask you authenticate using your newly created JetBrains account). 

2. Set up IntelliJ for development. 

* When you've opened up the application select the "Import Project" option. Navigate to the "team-31-codeu" folder and select it. On the next page select the "Import project from external model" radio button. You shouldn't have to make any additional changes on the following pages so you can just click "Next" then finally "Finish" at the last step. 


* Now we have to set up IntelliJ to run our application. In the top right corner next to the green bug icon click on the dropdown then select "Edit Configurations". Hit the plus icon in the top left corner and select "Maven" in the list. For the name input at the top you can enter "run-server". In the command line input enter "appengine:devserver". Click OK. You should now be able to select your newly added configuration from the dropdown. Select it then click the green arrow. The server should start and you can navigate to the app in your browser.

* Now for the best and most useful part. IntelliJ is extremely useful when you need to debug. I added some additional configurations to pom.xml to have the server open up a debug port that the we can attach a debugger to(so make sure you have the latest code running locally). Similar to what we did above we need to add another configuration. Go to "Edit configurations", select the + icon in the top left then select the "Remote" option. Enter "debug-server" for the name then hit ok. Now navigate to the LoginStatusServlet.java file and set a break point on line 38(you can set a break point by clicking directly to the right of the line number. Refresh the app in the browser and you should hit the breakpoint. 

You're now done! 


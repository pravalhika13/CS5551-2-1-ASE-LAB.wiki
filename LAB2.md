TEAM: 2-1

MEMBER 1: PRAVALHIKA KAMPALLY

CLASS ID: 22

MEMBER 2: OH SEUNGHYUN

CLASS ID: 36

TASK 1: Using Firebase console signup and login activity is created including Camera feature.

Video link: https://drive.google.com/file/d/19CtFm9q81nwmjJ3rKlkZEXBpSOoPUo98/view


CODE: 

FIREBASE:

New project is created in respective firebase account which generates unique ID and API keys.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/firebaseproject.PNG?raw=true)

Whatever registered email is entered is seen under Authentication and NEW USER button of firebase account. This implies that firebase is connected to our particular android project.

Also Enable Email/password provider under sign-in method of authentication.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/firebase2.PNG?raw=true)

REGISTER:

Unique package ID is included in the register page which connects to the firebase console. Register page includes the Username and Password.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/register1.PNG?raw=true)

If the USERNAME or PASSWORD field is empty it displays the text as to either Enter the username or password whatever is missing i.e, it checks such that fields are not kept empty. 

Then, it validates the username and password entered. Once done the user has registered successfully else it displays the error as Registration unsuccessful.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/register2.PNG?raw=true)

LOGIN:

Login activity consists of username and password and credentials has to be entered correctly as given during register activity.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/login1.PNG?raw=true)

It checks the empty fields and valid credentials. If credentials are valid it leads to the login page else displays the error message.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/login2.PNG?raw=true)

SAVE:

This is the save function which consists of use details and phone number. All the details are to be filled and click on save button else it displays the message "please fill all the details and save".

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/savebutton.PNG?raw=true)

OUTPUT:

Home page consists of LOGIN and REGISTER which can be seen in the below screenshot.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/login%20and%20register.jpeg?raw=true)

Register with the email ID and password. If the password or any email ID field is left empty it displays error message. Later on clicking on register button it leads us to the home page.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/register.jpeg?raw=true)

On giving the correct credentials as registered in the first step it leads us to the CAMERA activity. It consist of save page activity login page and camera button.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/logout.jpeg?raw=true)

On clicking on CAMERA it gives access to the camera. Take the picture and after the image gets saved it gives us the score based on image. For example in the below screenshot it displays keyboard, PC and color score based on the image.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/camera%20output.jpeg?raw=true)

User details can be given with specified name and phone number. On clicking save it displays message saying saved successfully and can be returned back to home page.

![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/ANDROID/documentation/save.jpeg?raw=true)


Task2: Word classifier ionic app that consume 'uClassify' API

Video Link: https://youtu.be/RxPncbUJd3k

uClassify : https://www.uclassify.com/browse/uclassify/sentiment

Code:

UI:
![](https://raw.githubusercontent.com/pravalhika13/CS5551-2-1-ASE-LAB/master/LAB2/IONIC/docs/home.html.png)
home.html contains three ionic ui object.
1) Textbox that will takes user input to classify
2) Button to execute classification
3) Label that will display result (negative/positive)

Script:
![](https://raw.githubusercontent.com/pravalhika13/CS5551-2-1-ASE-LAB/master/LAB2/IONIC/docs/home.ts.png)
home.ts have two anguler model binded to ui element (searchText, outputText)
and when clickButton() event raised, it will call getClassified method from restProvider class.
based on data being returned from getClassified method, it will set outputText to display.

![](https://raw.githubusercontent.com/pravalhika13/CS5551-2-1-ASE-LAB/master/LAB2/IONIC/docs/rest.ts.png)
rest.ts is consuming uClassify public rest api

Output:
Home Screen
![](https://raw.githubusercontent.com/pravalhika13/CS5551-2-1-ASE-LAB/master/LAB2/IONIC/docs/home.png)

Positive result
![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/IONIC/docs/i%20am%20so%20happy%20today.png)

Negative result
![](https://github.com/pravalhika13/CS5551-2-1-ASE-LAB/blob/master/LAB2/IONIC/docs/i%20am%20so%20sad.png)
### Welcome to the world of Sports! 

Stats-o-Score is a one stop shop for Stats of your favorite players and Live scores of the top soccer leagues around the world. Not only that, you can now compare your favorite players with each other in the "Battlefield".

Necessary instructions to run, navigate, and contribute to our project are below.

# Project Setup

### Download and install the latest version of Android Studio for Windows or Mac here:
https://developer.android.com/studio/index.html

### Clone the following repository from our GitHub:
https://github.com/Manvijay/stats-o-score

1. After you complete the installation(in case you don't have Android Studio), open Android Studio and click "Open an 
   existing Android Studio project"

2. Navigate to the 'Stats-o-Score' folder you cloned from GitHub.

3. Click the 'Stats-o-Score' package/file with Android Studio icon on it.

Note: Android Studio will automatically install all necessary Gradle to run the project.

Note: For more about how to setup Android Studio for working on Stats-o-Score you can go through our ReadMe file in <>Code section of this repository.


# Code Structure

All front-end code will be present in the Layout directory of the project with .xml extension, 
for example activity_main.xml

### To navigate to our front-end code please follow this path:

app -> res -> layout

Note: Make sure the project structure is set to Android and not to Project. You can check that from the drop-down menu present on the top left of your project pane.

All backend code will be present in the Java directory and the files will have .java extension, for example MainActivity.java .

### To navigate to our back-end code:

app -> java -> com.example.manvijay.sports_app

activity_main.xml file have a connected back-end java file named as MainActivity.java and activity_home_page.xml is connected to home_page.java and this is the pattern of the nomenclature of all other files of this project.

MainActivity.java is just for showing our app logo. The very first screen you see after the logo is Home_Page.java .

Most of the .xml and .java are labeled appropriately according to their respective functions.

### All the graphics/images are present in the following directory:

app -> res -> drawable

### The menu for Bottom Navigation Bar is present in the following directory:

app -> res -> menu 

### The data set of player statistics is present in a .csv file in the following directory:

app -> res -> menu -> raw 

# Contributing to our Project

Create a new branch off of develop

If you are working on an issue that is not referenced in the issue tab, create a new issue with a clear description and title

After working on the issue

Create a pull request from your branch to develop, when creating a pull request, please name it according to the issue number. Also, along with the issue number, provide a clear title and description of your contributions

Add a reviewer: You can add any of the members of our team to reviewer your code.


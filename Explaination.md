* # Front-end 
***


We  have created two simple HTML forms. One form is used by the user for uploading the image and second form is used for returning results in table format. As mentioned, we used HTML and it's functionalities for creating both the forms. The image upload form looks like:

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas9.PNG)

* # **Server -side** 
***

### Two server side files:-


### 1. **index.html file :**
***
 
 **This file implements the part of the application which displays the image browse and image upload buttons to the user. It makes user to easily select and upload the image of his/her choice.**


![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas7.PNG)


### 2. **upload.java file**:
***
 
 **This java servlet converts the image into byte code and then points to the Google Cloud Vision API to fetch the info about the image uploaded.**
 

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas8.PNG)


* # GAE

***

For downloading and setting up Google Cloud Vision Client Library, we followed the instructions provided here - [Google Documentation](https://cloud.google.com/vision/docs/libraries)

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas1.PNG)

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas2.PNG)

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas3.PNG)

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas4.PNG)

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas5.PNG)

![](https://github.com/kishore535/Saas--Java/blob/master/Images/saas6.PNG)
  
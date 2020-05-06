## Welcome to the Biker-the-fly-swat wiki!

Greetings!  My name is Daniel Perley and I am trying to create a seamless integration of a wordpress site (BikerFlyer.com) with Firebase Realtime Database for displaying all Buddypress(Youzer), Woocommerce, Dokan, and Wordpress Data inside a native mobile App developed using Sketchware, an open-source pocket Android Studio. Sanjeev Kumar(sanjeevk4571@gmail.com) is contributing to the native app development.

The concept is based on, and  we will be relying primarily upon the work of Dale Nguyen (https://github.com/dalenguyen) and his Integrate Firebase Plugin (https://github.com/dalenguyen/firebase-wordpress-plugin) and Firebase CLoud Functions Helper Plugin (https://github.com/dalenguyen/firebase-functions-helper).

Our aim at this point is to:

1) Integrate Login between firebase and wordpress/buddypress/youzer/woocommerce (WBYW) so that when a user logs into the app and opens a webview loading BikerFlyer.com, they will be logged into the site;  

2) Push all WBYW data to firebase realtime database and firebase cloud storage, inluding, but not limited to, profile fields, profile user avatars and other images, posts, reactions, likes, friend relationships, follows, etc... as well as all woocommerce product data and dokan vender data; and

3) Import all firebase data into wordpress.

Status:  I am at the very beginning of this project.  The first thing I am trying to do is configure the Integrate Firebase Plugins.  On the mobile side, we have a workable apk in sketchware that is coming along beautifully, thanks to Sanjeev's help.  We have a firebase auth login, register, and reset password page, a webview page for the option of opening the AMP/PWA version of the site, and a members chat page where usernames link to a private chat thread with image sharing.  

I will update this as the project moved along.  Feel free to offer any tips or join the project.  This work could lead to the benefit of many.

Thanks!
Daniel Perley
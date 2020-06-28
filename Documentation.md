Gal Foox
Karl Eshwer
Documentation 1: SocailX

1.	Google Maps API and Google Places SDK – go to developers.google.com>getstarted>click maps & places>api key>new project – SocialX
•	Api key goes in values
2.	Activity_main.xml-  imageview id: logo – change android:src for app launcher icon
3.	Create permission request to use location
•	implementation 'com.karumi:dexter:5.0.0'
this allows ease of use for permission
•	    implementation 'com.google.android.gms:play-services-maps:16.1.0'
allows the api to access map services
•	    implementation 'com.github.mancj:MaterialSearchBar:0.8.1'
resource used to construct search bar in app
4.	Technical Implementation
•	'com.google.android.libraries.places:places:1.1.0'
Uses google maps api to connect to places service
5.	UI / Design
•	implementation 'com.skyfishjy.ripplebackground:library:1.0.1'
dependency used to make ripple effect animation

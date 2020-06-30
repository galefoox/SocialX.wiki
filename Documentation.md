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


Gal Foox
Karl Eshwer
Documentation 2: SocailX

References:
https://developers.google.com/places/android-sdk/get-api-key
https://developers.google.com/places/android-sdk/get-api-key#restrict-key
https://www.youtube.com/watch?v=0FZ_eUIsLTg -- for refactoring
https://www.youtube.com/watch?v=Iz4y0ofVTk4
https://maps.googleapis.com/maps/api/place/nearbysearch/json?location=30.3280983,-81.4855&radius=10000&type=market&sensor=true&key=AIzaSyBEbnvQnzkV3dLeJSHFwUjLH8l-PfeNLzM //api link used to fetch an arbitrary location


1. Scratched old implementation
2. implement google maps
3. setup interface for google places implementation (includes bottomview with common options for nearby places)

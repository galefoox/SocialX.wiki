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

Gal Foox 
Karl Eshwer
Documentation 3: SocialX

References: https://www.youtube.com/watch?v=gAIErOevfoA&t=430s //used to implement IGoogleAPIService in Common.java
https://developers.google.com/maps/documentation/android-sdk/reference/com/google/android/libraries/maps/OnMapReadyCallback //used to implement OnMapReadyCallback from the maps library to provide a non-null instance of GoogleMap
https://developers.google.com/android/reference/com/google/android/gms/common/api/GoogleApiClient.ConnectionCallbacks //used to implement handling requests made by the user’s device to Google Maps.
https://developers.google.com/android/reference/com/google/android/gms/common/api/GoogleApiClient.OnConnectionFailedListener //used to implement callbacks in the event that a failed attempt to connect the client to the service occurs.
https://developer.android.com/reference/com/google/android/material/bottomnavigation/BottomNavigationView#setonnavigationitemselectedlistener //used to set a listener that will be accessed when the currently selected bottom navigation item is reselected.
https://developer.android.com/reference/android/location/LocationListener //used to receiving notifications from the LocationManager when a user's location changes.
https://developers.google.com/android/reference/com/google/android/gms/common/api/GoogleApiClient //The main entry point for Google Play services integration.
https://developers.google.com/android/reference/com/google/android/gms/maps/model/BitmapDescriptor //used to define a Bitmap image
https://developers.google.com/nearby/messages/overview //used to find nearby places.

1. Implemented efficient use of the Google API Service by handling successful requests made by users to the server with the 
   addition of handling failed connections to the server as well.
2. Implemented appropriate listener’s for occurring events through the interface.
3. Implemented the case in which the user's location changes.
4. Implemented GoogleApiClient to be able to integrate Google Play Services.
5. Implemented Bitmapped images used for the icons in the user interface


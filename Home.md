#### 1. [Flutter Environment Setup](https://flutter.dev/docs/get-started/install)

#### 2. Clone the repo

```sh
$ git clone https://github.com/anthonycuervo23/kabod_app.git
$ cd kabod_app/
```

#### 3. Setup the firebase app

1. You'll need to create a Firebase instance. Follow the instructions at https://console.firebase.google.com.
2. Once your Firebase instance is created, you'll need to enable Google authentication.

* Go to the Firebase Console for your new instance.
* Click "Authentication" in the left-hand menu
* Click the "sign-in method" tab
* Click "Google" and enable it
* Click "Email/Password" and enable it

3. Enable the Firebase Database
* Go to the Firebase Console
* Click "Database" in the left-hand menu
* Click the "Create Database" button
* It will prompt you to set up, rules, for the sake of simplicity, let us choose test mode, for now.
* On the next screen select any of the locations you prefer.

4. (skip if not running on Android)

* Create an app within your Firebase instance for Android, with package name > `com.jeancuervo.kabod_app`
* Run the following command to get your SHA-1 key:

```
keytool -exportcert -list -v \
-alias androiddebugkey -keystore ~/.android/debug.keystore
```

* In the Firebase console, in the settings of your Android app, add your SHA-1 key by clicking "Add Fingerprint".


5. Enable firebase storage (otherwise storing images will not work)
6. Add "FcmServerKey" to Firebase Remote Config
   Follow below steps to get FCM server key.
* Open your project in firebase.
* Click on gear icon in sidebar. A popup will open then click on` project settings`
<img width="496" alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://user-images.githubusercontent.com/37103237/80966654-8a6b0580-8e32-11ea-98e5-0b63d9941e5e.png">

* Open `Cloud messaging` tab
<img width="1079" alt="Screenshot 2020-05-04 at 6 02 00 PM" src="https://user-images.githubusercontent.com/37103237/80966704-a2db2000-8e32-11ea-92b2-d7c4e000e83e.png">

* You can get FCM server key from there
<img width="1484" alt="Screenshot 2020-05-04 at 6 02 18 PM" src="https://user-images.githubusercontent.com/37103237/80966746-b71f1d00-8e32-11ea-988f-fde0a5e35438.png">
 

* Go to firebase remote config
* Create parameter with name `FcmServerKey` 
* Add below json to default value field.

 
```json
     {
          "key": "FCM server key here"
     } 
```

Check below firebase config screenshot

<img width="1245" alt="Screenshot 2020-05-04 at 5 18 04 PM" src="https://user-images.githubusercontent.com/37103237/80962801-5a6c3400-8e2b-11ea-933c-fa2673f4b2e4.png">

7 Add another parameter in remote config to get latest app version
* Open `Remote Config` section in fireabse
* Add `appVersion`  as parameter key and below json in Default value.
* Copy app version from pubspec.yaml file from project
 
 ``` json
  {
    "key": "1.0.0"
  } 
```

 After adding app version key click on Publish Change button

* Download google-services.json 
* place `google-services.json` into `/android/app/`.

7. (skip if not running on iOS)

* Create an app within your Firebase instance for iOS, with your app package name
* Follow instructions to download GoogleService-Info.plist
* Open XCode, right click the Runner folder, select the "Add Files to 'Runner'" menu, and select the GoogleService-Info.plist file to add it to /ios/Runner in XCode
* Open /ios/Runner/Info.plist in a text editor. Locate the CFBundleURLSchemes key. The second item in the array value of this key is specific to the Firebase instance. Replace it with the value for REVERSED_CLIENT_ID from GoogleService-Info.plist
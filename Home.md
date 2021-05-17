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

3. Enable the Firebase Firestore Database
* Go to the Firebase Console
* Click "Firestore" in the left-hand menu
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

* Download google-services.json 
* place `google-services.json` into `/android/app/`.

6. Configure Cloud Functions for the push notifications
   Follow below steps:

* Open your project in firebase.

* Click "Functions" in the left-hand menu and then click on "Get started".

<img alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/975/1*003xBN4YnB1Kdaqw_4M1aQ.png">

* in the project path run the command `npm install -g firebase-tools` to install the Firebase CLI globally via npm.
* Then run `firebase login` to log in via the browser and authenticate the firebase tool.
* Initialize the project with `firebase init`.

<img alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/930/1*mmcf182wqOtRWq7qeYzo4A.png">

* Choose the Function option

<img alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/1050/1*Dft-HFJt3nE-4B37LhNWXw.png">

* Then CLI will show a list of your existing project, choose the appropriate project

<img alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/731/1*GIGhpvQ6IrbWR9FFnAfLyQ.png">

* In this project we will use JavaScript

<img alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/881/1*7iKvisx3thhU180dWQet6A.png">

* For the Logic Code refer to [Firebase_chat_functions](https://github.com/anthonycuervo23/firebase_chat_function)

* Deploy the function using the command `firebase deploy`

<img alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/638/1*MBvt2d_PUw2Tr23KvNI9Bg.png">

* now you should see the logs of your Function

<img width="496" alt="Screenshot 2020-05-04 at 6 01 40 PM" src="https://miro.medium.com/max/1050/1*-C7CjXYdyAlRlVC3eAB20w.png">

7. (skip if not running on iOS)

* Create an app within your Firebase instance for iOS, with your app package name
* Follow instructions to download GoogleService-Info.plist
* Open XCode, right click the Runner folder, select the "Add Files to 'Runner'" menu, and select the GoogleService-Info.plist file to add it to /ios/Runner in XCode
* Open /ios/Runner/Info.plist in a text editor. Locate the CFBundleURLSchemes key. The second item in the array value of this key is specific to the Firebase instance. Replace it with the value for REVERSED_CLIENT_ID from GoogleService-Info.plist

8. Kabod app (Back end)

* for educational purposes the personal records database was created with a rest API using NodeJS and MongoDB

* you can find all the logic code in [Kabod BE](https://github.com/anthonycuervo23/kabod_BE)
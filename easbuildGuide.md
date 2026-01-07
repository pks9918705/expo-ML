# Install Native module with Expo EAS Build


## Steps
1. Install modules using `yarn` and start run `yarn start` to run the app
2. installing EAS in global env

      ```sh
      npm install -g eas-cli
      ```
3. Login into eas using command 'eas login'   
4. Increment build numbers in app.json   (expo.version, ios.buildNumber and android.versionCode)
5. now create development build via EAS , by running 

        eas build --profile development --platform android

        eas build --profile development --platform ios
  or you can run 
        eas build --profile development --platform all

        This will create a link and qr code , open the link or scan the qr , you will get build status and after app building process finished you will get a link of apk/aab. you should install the apk on your phone.

6. To create preview build, use commands:
        eas build --profile preview --platform android

        eas build --profile preview --platform ios
  or you can run 
        eas build --profile preview --platform all

7. Decrement build numbers in app.json before creating PROD builds  (ios.buildNumber and android.versionCode)         

8. To create preview build, use commands:
        eas build --platform android

        eas build --platform ios
  or you can run 
        eas build --platform all
9. Once PROD builds are ready, submit them to app stores using below commands:
        eas submit        


## For App Upgrade

1. Build the app using

        eas build --platform all
2. it will create android and ios build on expo eas website
3. After complete build process run 'eas submit' to sumbit app in both Appstore and Playstore.

        eas submit 

        


## For Updates
1. Commit  your changes in "preview" branch

        eas update --branch preview --message "Your commit message"

2. Connect `preview` branch to your `production` channel

        eas channel:edit production --branch preview

3. Check the app to ensure nothing breaks.      
> If
4. If all things are OK then commit your changes to `Production` branch.

        eas update --branch production --message "Your commit message"
5. Connect `production` branch to your `production` channel

        eas channel:edit production --branch production
> else
4. else revert back to your previous `production` branch

        eas channel:edit production --branch production



![alt text](updateflow.png "Title")


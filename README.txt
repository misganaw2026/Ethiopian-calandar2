ETHIOPIAN CALENDAR ANDROID APK PROJECT

This project wraps your supplied HTML calendar in an Android WebView app.

BUILD FROM YOUR PHONE:
1. Create/sign in to a GitHub account.
2. Create a new repository named EthiopianCalendar.
3. Upload all files and folders from this project ZIP to the repository root.
   IMPORTANT: enable "Add file > Upload files" and upload the extracted contents,
   including the hidden .github/workflows/build-apk.yml file.
4. Open the repository's Actions tab.
5. Select "Build Ethiopian Calendar APK" and tap "Run workflow".
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, scroll to Artifacts, and download
   "Ethiopian-Calendar-APK".
8. Extract the downloaded artifact ZIP and install app-debug.apk.
   Android may ask you to allow installation from your browser/file manager.

NOTES:
- This is a debug APK for personal testing, not a Play Store release.
- Your calendar data is stored in WebView local storage on the device.
- Internet is used for the external Google Fonts in the original HTML.
- Browser notification/reminder behavior may be limited inside WebView.

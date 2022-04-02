You may get an error that blobsaver can't be opened.

The first time you open the application you will need to right-click (or control-click) the app, and macOS will show a prompt asking if you are sure you want to open the app. Accept the prompt, and from now on you will be able to open blobsaver like a normal app.

<img width="352" alt="Right-click and open" src="https://user-images.githubusercontent.com/36649395/161377712-46c565ca-42b3-40cf-b4d8-8023ff812334.png">

If this still doesn't work you can also manually remove the quarantine attribute on the app from the terminal:

    xattr -r -d com.apple.quarantine /Applications/blobsaver.app



**Note:** Removing blobsaver from quarantine might expose it to COVID-19 /s
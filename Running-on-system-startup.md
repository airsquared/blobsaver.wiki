Note: blobsaver v2.2 will have proper `.app`s and `.exe`s so this process will be easier when it comes out.

# macOS
Create a file called `com.airsquared.blobsaver.plist` in the folder `~/Library/LaunchAgents` and put the following inside(replace `PUT PATH TO JAR HERE` with the path to the jar:
```<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>blobsaver</string>
	<key>ProgramArguments</key>
	<array>
		<string>java</string>
		<string>-jar</string>
		<string>PUT PATH TO JAR HERE</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

# Windows
Create a file called `blobsaver.bat` in the startup folder and put the following inside(replace `PUT PATH TO JAR HERE` with the path to the jar, keep the quotes):
```
java -jar "PUT PATH TO JAR HERE"
```

# Linux
Depends on distribution, look it up.
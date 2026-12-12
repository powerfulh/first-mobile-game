https://play.google.com/store/apps/details?id=com.powerful.promotd

Serve
```ps1
npx http-server www -p 8080
```

Build ready
```ps1
npx cap copy android
```

android
```ps1
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"; .\gradlew.bat clean bundleRelease
```
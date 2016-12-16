#Comando para compilar en android
    cordova build --release android
#Comando para generar llave
     "%JAVA_HOME%\bin\keytool" -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000
#Comando para firmar el apk con la llave
    "%JAVA_HOME%\bin\jarsigner" -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore android-release-unsigned.apk alias_name
#Comando para generar un apk mas optimo
    "C:\Users\Mario\AppData\Local\Android\sdk\build-tools\19.1.0\zipalign" -v 4 android-release-unsigned.apk apkFirmada.apk
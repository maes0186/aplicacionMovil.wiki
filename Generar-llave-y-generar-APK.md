#Comando para compilar en android
    cordova build --release android
#Comando para generar llave
    "C:\Program Files\Java\jdk1.7.0_79\bin\keytool" -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000
#Comando para firmar el apk con la llave
    "C:\Program Files\Java\jdk1.7.0_79\bin\jarsigner" -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore D:\ProyectosNodejs\proyectoMovil\frontEnd\proyectoini\platforms\android\build\outputs\apk\android-release-unsigned.apk alias_name
#Comando para generar un apk mas optimo
    "C:\Users\Mario\AppData\Local\Android\sdk\build-tools\19.1.0\zipalign" -v 4 D:\ProyectosNodejs\proyectoMovil\frontEnd\proyectoini\platforms\android\build\outputs\apk\android-release-unsigned.apk aplicacionCreditos.apk
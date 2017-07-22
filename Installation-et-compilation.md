L'application est basée sur [AngularJS](https://angularjs.org) et [Ionic](http://ionicframework.com).

## Prérequis

- **Ionic v1** http://ionicframework.com/ Pour installer la dernière mise à jour de Ionic v1 :
- Installation [NodeJS](https://nodejs.org/en)
- Choisir une version 4.x.x (la version 5.x n’est pas encore compatible Ionic)


     i.e. npm install npm@latest -g


Vérification de bonne installation : en ligne de commande tapez 
``node --version
``npm --version
Si les versions s’affichent c’est que tout est OK

## Installation des dépendances Nodejs

Le répertoire courant doit être celui du projet.

    npm install cordova
    npm install -g ionic@1.7.16
    npm install -g bower
    npm install
    bower install

**Note**: L'installation peut prendre du temps ! Les dépendances du projet sont définies dans le fichier package.json

## Ajout plateforme Android / iOS

PC

     ionic platform add android

MAC OSX

     ionic platform add ios

## Ajout plugins Cordova

    cordova plugin add cordova-plugin-device
    cordova plugin add cordova-plugin-console
    cordova plugin add cordova-plugin-whitelist
    cordova plugin add cordova-plugin-splashscreen
    cordova plugin add cordova-plugin-keyboard
    cordova plugin add cordova-plugin-geolocation
    cordova plugin add cordova-plugin-inappbrowser
    cordova plugin add cordova-custom-config

## Installation dépendances librairies JS

Librairies externes Javascript nécessaires au projet (décrites dans bower.json)

Les librairies sont déployées dans le répertoire **www/lib** du projet.

    npm install -g bower
    bower install

## Lancement projet (navigateur web)

Il n'y a pas de serveur Web local nécessaire puisque Ionic en contient un
En ligne de commande, taper :

     ionic serve

> Gulp startup tasks: 0=sass, 1=watch
> Running live reload server: undefined
> Watching: 0=www/**/*, 1=!www/lib/**/*
> [13:15:50] Using gulpfile c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\gulpfile.js
> [13:15:50] Starting 'sass'...
> [13:15:50] Starting 'watch'...
> [13:15:50] Finished 'watch' after 9.82 ms
> [13:15:51] Finished 'sass' after 1.41 s
> Running dev server:  http://localhost:8100
> Ionic server commands, enter:
>   restart or r to restart the client app from the root
>   goto or g and a url to have the app navigate to the given url
>   consolelogs or c to enable/disable console log output
>   serverlogs or s to enable/disable server log output
>   quit or q to shutdown the server and exit

> ionic $

Un navigateur s’ouvre à l’adresse http://localhost:8100. C’est prêt !
Note : Sur la console, le process Ionic reste ouvert. Tapez quit pour le terminer.

## Compilation Android (fichier APK pour le DEBUG)

### Installer Android SDK Tools

Attention : bien choisir "SDK Tools Only" (exemple : installer_r24.3.3-windows.exe )

Lieu téléchargement : http://developer.android.com/sdk/index.html#download

Exemple emplacement installation : C:\dev\android-sdk\sdk

### Définir ANDROID_HOME, puis lancer la compilation :

      SET ANDROID_HOME=C:\dev\android-sdk
      ionic build android

Exemple de trace :

> Running command: "c:\Program Files (x86)\nodejs\node.exe" c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\hooks\after_prepare\010_add_platform_class.js c:/dev/UwAmp/www/mieuxtrieranantes_ionic_test
> add to body class: platform-android
> Running command: cmd "/s /c "c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\cordova\build.bat""
> ANDROID_HOME=C:\dev\android-sdk
> JAVA_HOME=C:\Program Files\Java\jdk1.7.0_17
> Running: c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\gradlew cdvBuildDebug -b c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\build.gradle -Dorg.gradle.daemon=true
> :preBuild
> :compileDebugNdk
> :preDebugBuild
> :checkDebugManifest
> :CordovaLib:compileLint
> :CordovaLib:copyDebugLint UP-TO-DATE
> :CordovaLib:mergeDebugProguardFiles
> :CordovaLib:preBuild
> :CordovaLib:preDebugBuild
> :CordovaLib:checkDebugManifest
> :CordovaLib:prepareDebugDependencies
> :CordovaLib:compileDebugAidl
> :CordovaLib:compileDebugRenderscript
> :CordovaLib:generateDebugBuildConfig
> :CordovaLib:generateDebugAssets UP-TO-DATE
> :CordovaLib:mergeDebugAssets
> :CordovaLib:generateDebugResValues
> :CordovaLib:generateDebugResources
> :CordovaLib:packageDebugResources
> :CordovaLib:processDebugManifest
> :CordovaLib:processDebugResources
> :CordovaLib:generateDebugSources
> :CordovaLib:compileDebugJavaNote: Some input files use or override a deprecated API.
> :CordovaLib:processDebugJavaRes UP-TO-DATE
> :CordovaLib:packageDebugJar
> :CordovaLib:compileDebugNdk
> :CordovaLib:packageDebugJniLibs UP-TO-DATE
> :CordovaLib:packageDebugLocalJar UP-TO-DATE
> :CordovaLib:packageDebugRenderscript UP-TO-DATE
> :CordovaLib:bundleDebug
> :prepareAndroidCordovaLibUnspecifiedDebugLibrary
> :prepareDebugDependencies
> :compileDebugAidl
> :compileDebugRenderscript
> :generateDebugBuildConfig
> :generateDebugAssets UP-TO-DATE
> :mergeDebugAssets
> :generateDebugResValues
> :generateDebugResources
> :mergeDebugResources
> :processDebugManifest
> :processDebugResources
> :generateDebugSources
> :compileDebugJava
> :preDexDebug
> :dexDebug
> :processDebugJavaRes UP-TO-DATE
> :validateDebugSigning
> :packageDebug
> :zipalignDebug
> :assembleDebug
> :cdvBuildDebug
> BUILD SUCCESSFUL

Le package APK se trouve dans le répertoire **platforms\android\build\outputs\apk** du projet.

## Compilation Android (fichier APK pour la PRODUCTION)

Même chose que le mode debug, il faut ensuite utiliser les outils Android standard pour effectuer des releases officielles (alignement ZIP APK + Signature APK).

**Note **: Plusieurs fichiers Android doivent être modifiés pour que les infos correspondent à l’application cible (Par ex : platforms\android\AndroidManifest.xml)

## Création Splashscreen et icon

To generate both icons and splash screens, follow the instructions above and run:
> cd C:\dev\github-repositories\mieuxtrieranantes_ionic\prepare\nantes\resources
> ionic resources
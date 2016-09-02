# Manuel Installation

L'application est basée sur [AngularJS](https://angularjs.org) et [Ionic](http://ionicframework.com).

## Prérequis

- Installation [NodeJS](https://nodejs.org/en)
- Choisir une version 4.x.x (la version 5.x n’est pas encore compatible Ionic)

Vérification de bonne installation : en ligne de commande tapez 
``node --version
``npm --version
Si les versions s’affichent c’est que tout est OK

## Installation modules nodejs

Le répertoire courant doit être celui du projet.

    npm install cordova
    npm install

### Installation Ionic (global)

Ionic étant un ensemble de modules nodejs, il s’installe avec NPM
Ligne de commande :

npm install -g cordova ionic

Exemple de trace :
C:\Users\romeo\AppData\Roaming\npm\cordova -> C:\Users\romeo\AppData\Roaming\npm\node_modules\cordova\bin\cordova
C:\Users\romeo\AppData\Roaming\npm\ionic -> C:\Users\romeo\AppData\Roaming\npm\node_modules\ionic\bin\ionic
cordova@5.4.1 C:\Users\romeo\AppData\Roaming\npm\node_modules\cordova
├── ansi@0.3.0
├── underscore@1.7.0
├── q@1.0.1
├── nopt@3.0.1 (abbrev@1.0.7)
├── update-notifier@0.5.0 (is-npm@1.0.0, string-length@1.0.1, chalk@1.1.1, repeating@1.1.3, semver-diff@2.1.0, configstore@1.4.0, latest-version@1.0.1)

└── cordova-lib@5.4.1 (valid-identifier@0.0.1, opener@1.4.1, properties-parser@0.2.3, nopt@3.0.6, rc@0.5.2, semver@4.3.6, shelljs@0.3.0, dep-graph@1.1.0, npmconf@2.1.2, xcode@0.8.0, init-package-json@1.9.1, cordova-serve@1.0.0, request@2.47.0, tar@1.0.2, glob@4.0.6, aliasify@1.8.0, cordova-app-hello-world@3.10.0, cordova-js@4.1.2, npm@2.14.15)

### Montage projet MTN

Dézipper l’archive du projet dans le répertoire souhaité
En ligne de commande, aller dans le répertoire du projet et taper :

   npm install
Cela installera les dépendances indiquées dans le fichier package.json du projet

puis :

     ionic platform ios android

Cela installera la configuration Cordova nécessaire pour pouvoir faire un package Android sur ce projet. Note : Sur Windows il y a un WARNING: Applications for platform ios can not be built on this OS - win32.

> Lancement projet 

Pas de serveur Web local nécessaire puisque Ionic en contient un
En ligne de commande, taper :

        ionic serve

Gulp startup tasks: 0=sass, 1=watch
Running live reload server: undefined
Watching: 0=www/**/*, 1=!www/lib/**/*
[13:15:50] Using gulpfile c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\gulpfile.js
[13:15:50] Starting 'sass'...
[13:15:50] Starting 'watch'...
[13:15:50] Finished 'watch' after 9.82 ms
[13:15:51] Finished 'sass' after 1.41 s
Running dev server:  http://localhost:8100
Ionic server commands, enter:
  restart or r to restart the client app from the root
  goto or g and a url to have the app navigate to the given url
  consolelogs or c to enable/disable console log output
  serverlogs or s to enable/disable server log output
  quit or q to shutdown the server and exit

ionic $

Un navigateur s’ouvre à l’adresse http://localhost:8100. C’est prêt !
Note : Sur la console, le process Ionic reste ouvert. Tapez quit pour le terminer.

> Build Package Android (DEBUG)

En ligne de commande :

      ionic build android

Exemple de trace :

Running command: "c:\Program Files (x86)\nodejs\node.exe" c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\hooks\after_prepare\010_add_platform_class.js c:/dev/UwAmp/www/mieuxtrieranantes_ionic_test
add to body class: platform-android
Running command: cmd "/s /c "c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\cordova\build.bat""
ANDROID_HOME=C:\dev\android-sdk\sdk
JAVA_HOME=C:\Program Files\Java\jdk1.7.0_17
Running: c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\gradlew cdvBuildDebug -b c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\build.gradle -Dorg.gradle.daemon=true
:preBuild
:compileDebugNdk
:preDebugBuild
:checkDebugManifest
:CordovaLib:compileLint
:CordovaLib:copyDebugLint UP-TO-DATE
:CordovaLib:mergeDebugProguardFiles
:CordovaLib:preBuild
:CordovaLib:preDebugBuild
:CordovaLib:checkDebugManifest
:CordovaLib:prepareDebugDependencies
:CordovaLib:compileDebugAidl
:CordovaLib:compileDebugRenderscript
:CordovaLib:generateDebugBuildConfig
:CordovaLib:generateDebugAssets UP-TO-DATE
:CordovaLib:mergeDebugAssets
:CordovaLib:generateDebugResValues
:CordovaLib:generateDebugResources
:CordovaLib:packageDebugResources
:CordovaLib:processDebugManifest
:CordovaLib:processDebugResources
:CordovaLib:generateDebugSources
:CordovaLib:compileDebugJavaNote: Some input files use or override a deprecated API.
:CordovaLib:processDebugJavaRes UP-TO-DATE
:CordovaLib:packageDebugJar
:CordovaLib:compileDebugNdk
:CordovaLib:packageDebugJniLibs UP-TO-DATE
:CordovaLib:packageDebugLocalJar UP-TO-DATE
:CordovaLib:packageDebugRenderscript UP-TO-DATE
:CordovaLib:bundleDebug
:prepareAndroidCordovaLibUnspecifiedDebugLibrary
:prepareDebugDependencies
:compileDebugAidl
:compileDebugRenderscript
:generateDebugBuildConfig
:generateDebugAssets UP-TO-DATE
:mergeDebugAssets
:generateDebugResValues
:generateDebugResources
:mergeDebugResources
:processDebugManifest
:processDebugResources
:generateDebugSources
:compileDebugJava
:preDexDebug
:dexDebug
:processDebugJavaRes UP-TO-DATE
:validateDebugSigning
:packageDebug
:zipalignDebug
:assembleDebug
:cdvBuildDebug

BUILD SUCCESSFUL

Total time: 51.9 secs
Built the following apk(s):
	c:\dev\UwAmp\www\mieuxtrieranantes_ionic_test\platforms\android\build\outputs\apk\android-debug.apk

Le package APK se trouve dans le répertoire platforms\android\build\outputs\apk

## Compléments
 : npm install -g gulp
J'ai ajouté une variable d'environnement : SET ANDROID_HOME=C:\dev\android-sdk\sdk
L'adresse chez moi : http://192.168.1.28:8100/#

## Build Package Android (PROD)

Même chose que le mode debug, il faut ensuite utiliser les outils Android standard pour effectuer des releases officielles (alignement ZIP APK + Signature APK).

Note : Plusieurs fichiers Android doivent être modifiés pour que les infos correspondent à l’application cible (Par ex : platforms\android\AndroidManifest.xml)


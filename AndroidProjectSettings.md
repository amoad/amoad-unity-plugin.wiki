### Android設定例
1. UnityでAMoAdUnityPluginDemoプロジェクトを開く
2. UnityでAndroidプロジェックトをExportする。
3. ExportしたAndroidプロジェクトのlibs/に以下のファイルがあることを確認する。
 - AMoAd.jar
 - AMoAdUnityPlugin.jar
4. AMoAdSdkをダウンロードして解凍する。([AMoAdSDKダウンロード](https://github.com/amoad/amoad-android-sdk/archive/master.zip))
5. AMoAdSdkのModules/images/以下のファイルをUnityPluginActivity/res/drawable-mdpi/にコピーする
4. GooglePlayerServiceを設定する。
   ([GooglePlayerService設定方法](https://developers.google.com/android/guides/setup#add_google_play_services_to_your_project))

<img width="640" src="/Images/AndroidProjectSettings.png">

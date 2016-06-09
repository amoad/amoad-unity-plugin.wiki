### iOS設定例

[ATS (App Transport Security) を抑制する](https://github.com/amoad/amoad-ios-sdk/wiki/Install#34-ats-app-transport-security-を抑制する)

1. UnityでAMoAdUnityPluginDemoプロジェクトを開く
2. UnityでiOSプロジェックトをExportする。
3. ExportしたiOSプロジェクトにlibAMoAd.a が自動的に追加されていることを確認する。
4. 必要なFrameworkを追加する。
 - StoreKit.framework
 - ImageIO.framework
 - AdSupport.framework
 - AVFoundation.framework
 - CoreMedia.framework
5. AMoAdSdkをダウンロードして解凍する。([AMoAdSDKダウンロード](https://github.com/amoad/amoad-ios-sdk/archive/master.zip))
6. AMoAdSdkのModules/images/以下のファイルをiOSプロジェクトに追加する

<img width="640" src="../Images/iOSProjectSettings.png">
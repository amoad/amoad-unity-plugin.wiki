# ネイティブHTML広告 実装ガイド

## 実装例
[NativeHtmlSceneHandler.cs](https://github.com/amoad/amoad-unity-plugin/blob/master/AMoAdUnityPluginDemo/Assets/DemoScipts/NativeHtmlSceneHandler.cs)

## デバッグ
> loadメソッドに以下のJSON文字列を渡すことで、広告の枠線を表示することができます。

<img width="160" height="284" src="https://github.com/amoad/amoad-native-ios-sdk/raw/master/docs/res/ScreenShot01D.png">

```c#
// DEBUG 枠線が表示されます
AMoAdNativeUnityPlugin.Load(
    sid, k_TAG, 100, 200, 140, 120, 
    "{\"border\": \"dotted 2px #0000ff\"}");
```

## API

[Native HTML API](https://github.com/amoad/amoad-unity-plugin/blob/master/AMoAdUnityPluginDemo/Assets/Plugins/AMoAdNativeUnityPlugin.cs)

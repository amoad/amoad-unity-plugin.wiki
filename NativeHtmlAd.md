## Introdution

ネイティブ広告のスタイルを管理画面よりHTML+CSSでデザインできます（HTMLコードの画面キャプチャは例です。実際にはアプリのデザインに合わせたコードを書きます）。

## Tips
1. コードでCSSを設定する。
  ```cs
//loadメソッドに以下のJSON文字列を渡すことで、広告の枠線を表示することができます。
AMoAdNativeUnityPlugin.Load(sid, tag, 100, 100, 140, 120, "{\"border\": \"dotted 2px #0000ff\"}");
  ```

2. 指定時間ことに広告を更新する。
  ```cs
//30秒ことに広告が更新される
AMoAdNativeUnityPlugin.startRotation(sid, tag, 30*1000);

//広告更新を止めたい場合
AMoAdNativeUnityPlugin.stopRotation(sid, tag);
  ```
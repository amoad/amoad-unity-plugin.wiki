## Introdution
Gif(画像）または、動画を表示する全面広告です。<br>

## Tips
1. 背景を変更したい
  ```java
//縦画面用
InterstitialAd.setPortraitPanel(sid, R.drawable.portrait_image);
//横画面用
InterstitialAd.setLandscapePanel(sid, R.drawable.landscape_image);
  ```

2. 閉じるボタンを変更したい
  ```java
InterstitialAd.setCloseButton(sid, R.drawable.close, R.drawable.close_pressed);
  ```

3. リンクボタンを変更したい
  ```java
InterstitialAd.setLinkButton(sid, R.drawable.link, R.drawable.link_pressed);
  ```

4. 端末の回転に対応したい
  ```java
  //ActivityのonConfigurationChanged（）をオーバーライドする
  @Override
  public void onConfigurationChanged(Configuration newConfig) {
      super.onConfigurationChanged(newConfig);
      InterstitialAd.onConfigurationChanged(newConfig);
  }
  ```
## Introdution
Gif、Gif+テキスト、HTML構成の広告種類があります。<br>
広告種類によってサーポートするサイズは以下になります。<br>
- 画像(Gif)広告のサイズ:320x50, 320x100, 300x100, 300x250, 780x90
- 画像(Gif)+テキストのサイズ:320x50
- HTML広告のサイズ:320x50, 320x100

## Tips
1. 広告を画面の下部に表示したい
  ```java
AMoAdUnityPlugin.Register (
            sid:sid,
            bannerSize:AMoAdUnityPlugin.BannerSize.B320x50 /* 320dpi x 50dpi */,
            hAlign:AMoAdUnityPlugin.HorizontalAlign.Center,
            vAlign:AMoAdUnityPlugin.VerticalAlign.Bottom,
            adjustMode:AMoAdUnityPlugin.AdjustMode.Fixed,
            rotateTrans:AMoAdUnityPlugin.RotateTransition.None,
            clickTrans:AMoAdUnityPlugin.ClickTransition.None,
            imageName:"banner.gif"
        );
  ```

2. 広告を画面の上部に画面サイズに合わせて表示したい
  ```java
AMoAdUnityPlugin.Register (
            sid:sid,
            bannerSize:AMoAdUnityPlugin.BannerSize.B320x50 /* 320dpi x 50dpi */,
            hAlign:AMoAdUnityPlugin.HorizontalAlign.Center,
            vAlign:AMoAdUnityPlugin.VerticalAlign.Top,
            adjustMode:AMoAdUnityPlugin.AdjustMode.Responsive,
            rotateTrans:AMoAdUnityPlugin.RotateTransition.None,
            clickTrans:AMoAdUnityPlugin.ClickTransition.None,
            imageName:"banner.gif"
        );
  ```
## Etc
- **_Google Mediationサーポート_**
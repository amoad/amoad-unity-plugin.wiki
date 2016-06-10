## Introdution
Gif、Gif+テキスト、HTML構成の広告種類があります。<br>
広告種類によってサーポートするサイズは以下になります。<br>
- 画像(Gif)広告のサイズ:320x50, 320x100, 300x100, 300x250, 780x90
- 画像(Gif)+テキストのサイズ:320x50
- HTML広告のサイズ:320x50, 320x100

**_Google Mediationサーポート_**

## Tips
1. 広告通信結果を確認する。
  ```java
        amoadView.setCallback(new AdCallback() {
            @Override
            public void didFailToReceiveAdWithError() {
                //広告取得失敗
            }
            @Override
            public void didReceiveEmptyAd() {
                //配信広告がない
            }
            @Override
            public void didReceiveAd() {
                //広告取得成功
            }
        });
  ```

2. 広告のクリックを検知する。
  ```java
amoadView.setCallback(new AdCallback2() {
            @Override
            public void didClick() {
                //広告のクリック
            }
 ...
        });
  ```

3. 広告が取得されるまでに画像を表示する
  ```java
amoadView.setBackgroundResource(R.drawable.default_banner);
  ```
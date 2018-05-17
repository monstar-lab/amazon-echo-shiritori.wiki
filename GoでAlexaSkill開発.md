### 事前に読んだ方がいいサイト

- [lambdaのGoモデルのドキュメント](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/go-programming-model.html)
- [aws公式サイトのGoサンプル](https://aws.amazon.com/jp/blogs/compute/announcing-go-support-for-aws-lambda/)

- [GoとServerlessでAlexaスキルを作成したQiita記事](https://qiita.com/yamaryu0508/items/57c0aea47f97a6b76335)

- [Lambdaで実行およびテスト](https://techte.co/2018/01/24/lambda-go-sample/#%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB)  
  - パッケージのダウンロード
  - コンパイル
  - 圧縮
  - function作成
  - アップロード
  - テストイベント設定
  - テスト実行

### 押さえとくポイント
 - Lambdaへのドリがーサービスから渡ってくる`event`オブジェクト([URL](https://github.com/aws/aws-lambda-go/tree/master/events))
    
  - `event`オブジェクトにはAlexaのモデルは定義されてないため、自分で定義する必要がある
    - [カスタムスキルのJSONインターフェースのリファレンス](https://developer.amazon.com/ja/docs/custom-skills/request-and-response-json-reference.html)を参考にして、Alexaスキルのリクエストとレスポンスの構造体を準備([コピペで使える構造体を用意した](https://github.com/monstar-lab/amazon-echo-shiritori/tree/test/alexa))

### サンプルソースおよび実行手順
- [サンプルソースおよび説明](https://github.com/monstar-lab/amazon-echo-shiritori/tree/goSample)
  - 概要
  - サンプルを動かす手順
### GoでAlexaスキルを開発
[Alexaとしりとりゲームするスキルの要件定義](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/%E8%A6%81%E4%BB%B6%E5%AE%9A%E7%BE%A9)

### スキルルール
- スキル呼び出し名  
 「しりとりスキル」

- 他のアクションを呼び出す方法
    - しりとり  
    「では{単語}」という形で返答
    
    - 中止   
    「しりとりゲームを中止」

    - 終了  
    「しりとりゲームを終了」

    - 再開  
    「ゲームを再開」

- 注意  
  ゲームをたくさん中止することは可能だが、
  再開する場合は一番最近中止したゲームしか再開しません。
  (中止して最後に返答した単語を提示してくれる）

- スキルを使う方法(イメージ図)  
    <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/image.png" width= "400px"/>

### 今回使う技術
- Go
- Lambda
- Dynamo
    - テーブル
        - word (スタート単語をあげる)
            - word_id 数値 プライマリパーティションキ
                - [getWordList](https://github.com/monstar-lab/amazon-echo-shiritori/tree/test/getWordList)を使ってDBに格納
                - idが連番（欠番あってはいけない）
                - ランダムにidを出して、idで返答単語を検索
            - word 文字列


        - word_v2 (echoから返答する単語)
            - word_id 文字列 プライマリパーティションキ
                - 単語の先頭一文字
            - word　文字列 プライマリソートキー

        - history_detail_v2 (返答した履歴を格納する)
            - history_id 文字列 (ゲーム開始日時     yyyymmddhhmmss)
            - answer 文字列 (返答した単語,返答者;)
            - flag 数値 (ゲームの進捗状況、ゲームスタート0、ゲーム中止2)

- Alexa Skill


### 事前に知るべき、参考になること
- [Alexaについて](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/Alexa)
    - 用語
    - 基本概念
    - 参考になれるサイト紹介
        - スキル作成
        - 対話モデル作成
        - ユーザー発話内容取得（スロット）
        - 開発中のスキルを実機テストする方法
    
    - 公開せずに実機操作（画像付き）


- Go
    - [学び始めで参考になるサイト](https://qiita.com/takanorig/items/18f6409dd830cc76a086)
        - 公式サイトの紹介
        - リファレンス
        - 環境構築
        - IDE
        - チュートリアル
        - etc....
    

    - [AWS SDK for Go のドキュメント](https://aws.amazon.com/jp/documentation/sdk-for-go/)
        - [開発者ガイド](https://docs.aws.amazon.com/ja_jp/sdk-for-go/v1/developer-guide/welcome.html)
        - [APIリファレンス](https://docs.aws.amazon.com/sdk-for-go/api/)

    - [GoでLambda関数作成](https://dev.classmethod.jp/cloud/aws/aws-lambda-supports-go/)
   
    - [スクレイピング](https://qiita.com/ryurock/items/b0466ad144f5e0555a95)
        - [使用例](https://github.com/monstar-lab/amazon-echo-shiritori/tree/test/getWordList)


- [Dynamo](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/DynamoDB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
    - 基本
        - Scan
        - Query
    
    - Go使ってDBと連携
        - DBにアクセスするユーザー作成
        - SDKのインストール
        - インポート
        - インスタンス生成
        - データおよびテーブル操作

    - [使用例](https://github.com/monstar-lab/amazon-echo-shiritori/tree/test/db)
    
### シーケンス図
- [シーケンス図](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/sequence.pdf)

### 気づいたところ
- AlexaがIntentを間違ってしまう
- 返答単語を聞き取れない（別の単語を聞こえしまう）
  - 公開された「しりとり」スキルに同じ問題が発生されている(単語を認識してくれない)
    ([URLはこちら](https://www.amazon.co.jp/HAPT-Lab-%E3%81%97%E3%82%8A%E3%81%A8%E3%82%8A/dp/B07CFQG592/ref=sr_1_1?s=digital-skills&ie=UTF8&qid=1526624266&sr=1-1&keywords=%E3%81%97%E3%82%8A%E3%81%A8%E3%82%8A))
- 「あ」が末尾になる単語を返答するとスロットvalueとして取れない
- SessionEndedRequestの場合Alexaのコンソールテストシミュレータは返したレスポンスを正しく取得できるが、音声は正しくない  
    <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/error1.png" height= "400px"/>
    <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/error2.png" height= "400px"/>

### 簡単のAlexaスキル開発サンプル(Go)
- [参考](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/Go%E3%81%A7AlexaSkill%E9%96%8B%E7%99%BA)
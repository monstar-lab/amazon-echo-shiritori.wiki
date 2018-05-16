### GoでAlexaスキルを開発
Alexaとしりとりゲームしましょう。

### スキルルール
- スキル呼び出し名  
 「しりとりスキル」

- しりとり  
 「では{単語}」という形で返答

- 中止   
 「しりとりゲームを中止」

- 終了  
 「しりとりゲームを終了」

- 再開  
 「ゲームを再開」

- スキルを使う方法(イメージ図)
  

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


### 事前に知るべき参考になること
- [Alexa](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/Alexa)
    - 用語
    - 基本概念
    - 参考になれるサイト紹介
        - スキル作成
        - 対話モデル作成
        - ユーザー発話内容取得（スロット）
        - 開発中のスキルを実機テストする方法
    
    - 公開せずに実機操作（画像付き）


- [Go]()
    - Goの学習サイト
    - Dynamoと連携仕方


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

    - 使用例
    
### シーケンス図
- [シーケンス図](https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/sequence.pdf)


### 基本概念
- [Scan](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Scan.html)
    - データ制限
         ```
         1 回の Scan リクエストで、最大 1 MB のデータを取得できる(※フィルタ式を評価する前に適用)

         ```
    - データにフィルタ式を適用して、結果をユーザーに返す前に絞り込むことができる
- [Query](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Query.html)

    - データ制限  
        ```
        1 回の Query オペレーションで、最大 1 MB のデータを取得できる(※フィルタ式を評価する前に適用される)
        ```
        
    -  パーティションキーまたはソートキーの属性を含めることはできない

### Go使ってDBと連携
- IAMでユーザー作成（DBにアクセスできるロールを与える）
    - [参考公式ページ](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_users_create.html)
 
- SDKインストール  
    `go get github.com/aws/aws-sdk-go`

- インポートする
    ```
    import (
        "github.com/aws/aws-sdk-go/aws"
        "github.com/aws/aws-sdk-go/aws/session"
        "github.com/aws/aws-sdk-go/service/dynamodb"
    )
    ```

- インスタンス作成
    ```
    sess, err := session.NewSession()
	    if err != nil {
		panic(err)
	    }
	db := dynamodb.New(sess, &aws.Config{
		Credentials: credentials.NewStaticCredentials("<アクセスキー>", "<シークレットキー>", ""),//最後の引数は[セッショントークン]
		Region:      aws.String(REGION), 
	})
    ```

- リージョン    
    東京`ap-northeast-1`
    - [その他(公式ページ)](https://docs.aws.amazon.com/ja_jp/general/latest/gr/rande.html)


- [データおよびテーブル操作](https://qiita.com/ezaki/items/2a9f10c53d958070ca95)
    - テーブル生成
    - テーブル削除
    - データを入れる
    - データ更新
    - データの検索
    - データの削除

### 使用例
[参考](https://github.com/monstar-lab/amazon-echo-shiritori/blob/test/db/dbAccess.go)





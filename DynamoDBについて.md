### 基本概念
- Scan
    - データ制限
         ```
         1 回の Scan リクエストで、最大 1 MB のデータを取得できる
         ```
    - データにフィルタ式を適用して、結果をユーザーに返す前に絞り込むことができる
- [Query](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Query.html)
    - フィルタ
        - データ制限  
        ```1 回の Query オペレーションで、最大 1 MB のデータを取得できます。この制限は、フィルタ式を評価する前に適用される```
        
        -  パーティションキーまたはソートキーの属性を含めることはできない

<!-- - [GetItemInput](https://qiita.com/ezaki/items/2a9f10c53d958070ca95) -->
### DynamoDBの操作
- [参考URL](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/WorkingWithDynamo.html) 

### インストール
- コマンド  
    `go get github.com/aws/aws-sdk-go`
- import
    ```
    import (
        "github.com/aws/aws-sdk-go/aws"
        "github.com/aws/aws-sdk-go/aws/session"
        "github.com/aws/aws-sdk-go/service/dynamodb"
    )
    ```
### IAMでユーザー作成（DBにアクセスできるロールを与える）
- [参考公式ページ](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_users_create.html)

### インスタンス作成
- コード
    ```
    sess, err := session.NewSession()
	    if err != nil {
		panic(err)
	    }
	db := dynamodb.New(sess, &aws.Config{
		Credentials: credentials.NewStaticCredentials(ACCESS_KEY_ID, SECRET_ACCESS_KEY, ""),
		Region:      aws.String(REGION), 
	})
    ```

- リージョン    
    東京`ap-northeast-1`
    - [その他(公式ページ)](https://docs.aws.amazon.com/ja_jp/general/latest/gr/rande.html)



### GoでDBのレスポンスを扱う場合




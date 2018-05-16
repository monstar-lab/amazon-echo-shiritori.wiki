### GoでDynamoDBを扱う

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
		Region:      aws.String(cREGION), 
	})
    ```
    
- リージョン  
  東京`ap-northeast-1`
  - [その他](https://docs.aws.amazon.com/ja_jp/general/latest/gr/rande.html)


- Scan
- [Query](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Query.html)
- [GetItemInput](https://qiita.com/ezaki/items/2a9f10c53d958070ca95)

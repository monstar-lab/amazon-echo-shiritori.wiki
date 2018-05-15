## 参考になれるサイト紹介
- [Alexaスキルを実装トレーニング](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill)
 
  - [初めてのスキル開発](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill#%E7%AC%AC1%E5%9B%9E%20%E5%88%9D%E3%82%81%E3%81%A6%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%AB%E9%96%8B%E7%99%BA)
		
     - Alexaとは
     - Alexaスキル
     - スキル実行の仕組み
     - サンプルスキルの作成 (node.jsのサンプルコード用意されている)
  
  - [対話モデルとAlexa SDK](https://developer.amazon.com/ja/blogs/alexa/post/07377568-2815-4028-8c21-409dd8e84fa2/alexa-training-jp-2nd)
    - 対話モデルの仕組み
    - インテント
    - スロット
      - [スロットリファレンス](https://developer.amazon.com/ja/docs/custom-skills/custom-interaction-model-reference.html)
      

## Alexaのレスポンス
- [参考URL](https://developer.amazon.com/ja/docs/custom-skills/request-and-response-json-reference.html)
- レスポンス
- Response オブジェクト
    - outputSpeech
      - ユーザーに対して出力する音声を含むオブジェクト
      - 下記パラメータは必須
        - type  
          出力する音声のタイプを含む文字列

          - PlainText
              - ユーザーに対して出力する音声を含む文字列です。
            	- typeが ```Plaintext```
            	
          - SSML
            - ユーザーに対して出力する、[SSMLでマークアップされた](https://developer.amazon.com/ja/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html)テキストを含む文字列
            - type が ```SSML```


    - card
      - Amazon Alexaアプリに出力するためのカードを含むオブジェクト

    - reprompt
      - 再プロンプトが必要な場合に使用するoutputSpeechを含むオブジェクト

    - shouldEndSession
      - Alexaが応答を話した後にセッションを終了する必要がある場合はtrueに、セッションをアクティブのままにする必要がある場合はfalseにするブール値です。これを指定しない場合、デフォルト値はtrueです。



- スロット
```
{
	"request": {
		"type": "IntentRequest",
		"requestId": "string",
		"timestamp": "datetime",
		"locale": "local",
		"intent": {
			"name": "ShiritoriIntent",
			"confirmationStatus": "NONE",
			"slots": {
				"shiritoriword": {
					"name": "shiritoriword",
					"value": "椰子",
					"resolutions": {
						"resolutionsPerAuthority": [
							{
<<<<<<< HEAD
								"authority": "",
								"status": {
									"code": ""
=======
								"authority": "amzn1.er-authority.echo-sdk.amzn1.ask.skill.a49da917-d13d-4daf-9ac5-7eca458d2e43.shiritoriWordType",
								"status": {
									"code": "ER_SUCCESS_NO_MATCH"
>>>>>>> c21cb9441d0e7e0c7c452077395b53f371540336
								}
							}
						]
					},
					"confirmationStatus": "NONE"
				}
			}
		}
	}
}
```

## スキル作成
## 対話モデル作成
## ユーザー発話内容取得（スロット）
## 開発中のスキルを実機テストする方法
## 初めてのAlexa開発に役に立つ

- サンプルAlexaスキル作成方法(Amazon アカウント作成含め)
  [初めてのスキル開発](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill)

- 対話モデル(スロット使ってカスタムインテントを作成) 
    - **スロット**とは  
      プログラミングにおける変数のようなもので、ユーザーの発話内容を取得することできる
    - スロットタイプ
        スロットには標準タイプいくがあると
        - 標準タイプ[スロットタイプリファレンス](https://developer.amazon.com/ja/docs/custom-skills/slot-type-reference.html)
        - カスタム[]()  
    - <font color="Red">注意</font>

## 知るべきこと
-  Intentの種類
  - LaunchRequest  
    常に新しいセッションを開始

  - IntentRequest  
    新しいセッションを開始するか、または既存のセッションを継続

  - SessionEndedRequest  
    開いていたセッションが閉じる
    
    - パラメータ[参考]()
    - 
    - 終了方法  
      - ユーザーが「終了して」と言った場合。
      - ユーザーが応答しなかった場合。
      - ユーザーが、端末によるユーザーの応答聞き取り中に、  
        音声インターフェースに定義されているインテントと一致しない言葉を発した場合。
      - エラーが発生した場合。

  - [Intent](https://developer.amazon.com/ja/docs/custom-skills/handle-requests-sent-by-alexa.html#launchrequest)
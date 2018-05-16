### 参考になれるサイト紹介(サンプルはnode.js、Goのサンプルは後述)
- [Alexaスキルを実装トレーニング](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill)
 
  - [初めてのスキル開発](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill#%E7%AC%AC1%E5%9B%9E%20%E5%88%9D%E3%82%81%E3%81%A6%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%AB%E9%96%8B%E7%99%BA)
		
    - Alexaとは
    - Alexaスキル
    - スキル実行の仕組み

  - [対話モデルとAlexa SDK](https://developer.amazon.com/ja/blogs/alexa/post/07377568-2815-4028-8c21-409dd8e84fa2/alexa-training-jp-2nd)
    - 対話モデルの仕組み
    - インテント
    - スロット
      - **スロット**とは    
        プログラミングにおける変数のようなもので、ユーザーの発話内容を取得することできる

      - [スロットリファレンス](https://developer.amazon.com/ja/docs/custom-skills/custom-interaction-model-reference.html)
      
      - JSON構造  
        <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/slots.png" width= "400px"/>

      - スロットタイプ  
        スロットには標準タイプいくがあると
        - 標準タイプ[スロットタイプリファレンス](https://developer.amazon.com/ja/docs/custom-skills/slot-type-reference.html)
        - カスタム[]()  
          - カスタムスロットタイプ名には英字のみ
          - 
    
      - <font color="Red">注意</font>

  
  - [音声ユーザーインターフェースの設計](https://developer.amazon.com/ja/blogs/alexa/post/cddf2434-42ee-422f-886d-5be9c36dba14/jp-training-chapter3)
    - 音声ユーザーインターフェースの設計
      Alexaスキルを開発する前に、どういう風にスキルを使うか、またどういう結果になるのかを明確にしてからIntentなど設計した方が良さそう

    - スキルのセッション管理
      会話を維持して会話進む必要がある場合
      
      - [ダイアログモデル](https://developer.amazon.com/ja/docs/custom-skills/dialog-interface-reference.html)  
        ユーザーから複数の情報を聞き出す機能

  - [データの保存](https://developer.amazon.com/ja/blogs/alexa/post/4144a8ea-7549-4c44-a4bd-e94cb93807ea/chapter4-jps)
      - DynamoDBとの連携
    
  - [アカウントリンクとホームカード機能](https://developer.amazon.com/ja/blogs/alexa/post/6df1f491-30f5-4451-b0da-bcd8f0a06a5c/chapter5-jp)  
      Alexaスキルと外部のWebシステムとの連携に利用するアカウントリンクとホームカード
      - OAuth2連携
    
  - [スキルの審査と公開](https://developer.amazon.com/ja/blogs/alexa/post/01cf37b8-cf81-4845-8523-41e69c252b95/jptraining6)
  
      
### Alexaのレスポンス
- [参考URL](https://developer.amazon.com/ja/docs/custom-skills/request-and-response-json-reference.html)
- レスポンス
- Response オブジェクト
    - outputSpeech
      - ユーザーに対して出力する音声を含むオブジェクト
      - 下記パラメータは必須
        - **<font color="OrangeRed">type</font>**   
          出力する音声のタイプを含む文字列

          - PlainText  
            ユーザーに対して出力する音声を含む文字列です。
            	
            	
          - SSML 
            ユーザーに対して出力する、[SSMLでマークアップされた](https://developer.amazon.com/ja/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html)テキストを含む文字列

        - **<font color="OrangeRed">card</font>**  
          Amazon Alexaアプリに出力するためのカードを含むオブジェクト

        - **<font color="OrangeRed">reprompt</font>**   
          再プロンプトが必要な場合に使用するoutputSpeechを含むオブジェクト

        - **<font color="OrangeRed">shouldEndSession</font>**  
          Alexaが応答を話した後にセッションを終了する必要がある場合はtrueに、セッションをアクティブのままにする必要がある場合はfalseにするブール値です。これを指定しない場合、デフォルト値はtrueです。

### GoでAlexaスキル開発
- [GoでAlexaスキルを開発したサンプル記事](https://qiita.com/yamaryu0508/items/57c0aea47f97a6b76335)
  - ディクトリ構造
    - 

- サンプルAlexaスキル作成方法(Amazon アカウント作成含め)
  [初めてのスキル開発](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill)

- 対話モデル(スロット使ってカスタムインテントを作成) 
    - **スロット**とは    
      プログラミングにおける変数のようなもので、ユーザーの発話内容を取得することできる
    - JSON構造
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/slots.png" width= "400px"/>

    - スロットタイプ
        スロットには標準タイプいくがあると
        - 標準タイプ[スロットタイプリファレンス](https://developer.amazon.com/ja/docs/custom-skills/slot-type-reference.html)
        - カスタム[]()  
          - カスタムスロットタイプ名には英字のみ
          - 
    
    - <font color="Red">注意</font>

### 知るべきこと
- Intent
  - Intentとは  
     Alexaから送信されるリクエストタイプ

  - タイプ
    - **<font color="OrangeRed">LaunchRequest</font>**   
      常に新しいセッションを開始

    - **<font color="OrangeRed">IntentRequest</font>**  
      新しいセッションを開始するか、または既存のセッションを継続

    - **<font color="OrangeRed">SessionEndedRequest</font>**  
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
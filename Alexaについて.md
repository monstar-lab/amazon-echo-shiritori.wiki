### 用語
- 呼び出し名（Invocation name）  
  そのスキルを呼び出す名前

- インテント（Intent）  
  そのスキルにたいするユーザーの意図、もしくは実行できるアクションの定義

- サンプル発話(Sample Utterances)  
  各インテントに対して定義する、それを呼び出す発話サンプルの文字列。

- スロット(Slots)  
  インテントに渡せる引数

### 基本概念
- Request
  - Request Type
    - LaunchRequest   
      スキルを開くだけのアクション

    - IntentRequest  
      特定のIntentを呼び出すアクション

    - SessionEndedRequest  
      エラーが発生した場合、Skillを終了、キャンセルするアクション
      - パラメータ
        - reason  (セッションが終了した理由)
          - USER_INITIATED: ユーザーがセッションを終了
          - ERROR: エラーのためにセッションが終了
          - EXCEEDED_MAX_REPROMPTS: ユーザーの応答がないか、定義されたインテントに一致しなかかった

        - error  (エラーに関する詳細情報)
          - type  (発生したエラーのタイプ)
            - INVALID_RESPONSE
            - DEVICE_COMMUNICATION_ERROR
            - INTERNAL_ERROR

          - message  (詳細情報)
        
      - 注意  
        - 定義は必須、定義されてない場合エラーになる(スキルからの応答に問題あります) 
        - セッションが終了しているので、スキルから何らかのレスポンスを返すことは不可能

      
  
  - [公式ページ](https://developer.amazon.com/ja/docs/custom-skills/handle-requests-sent-by-alexa.html#launchrequest) 

- Response
  - outputSpeech  
    ユーザーに対して出力する音声を含むオブジェクト
    - 下記パラメータは必須
      - **type**   
        出力する音声のタイプを含む文字列

        - PlainText  
          ユーザーに対して出力する音声を含む文字列です。
            	  	
        - SSML   
          ユーザーに対して出力する、[SSMLでマークアップされた](https://developer.amazon.com/ja/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html)テキストを含む文字列

      - **card**  
        Amazon Alexaアプリに出力するためのカードを含むオブジェクト

      - **reprompt**   
        再プロンプトが必要な場合に使用するoutputSpeechを含むオブジェクト

      - **shouldEndSession**  
        Alexaが応答を話した後にセッションを終了する必要がある場合はtrueに、セッションをアクティブのままにする必要がある場合はfalseにするブール値です。これを指定しない場合、デフォルト値はtrueです。
        
  

### 参考になれるサイト紹介
- [Amazon Echo Alexaスキル 開発チュートリアル](https://qiita.com/zono_0/items/57247bed70dbe2b3ce28#%E3%83%86%E3%82%B9%E3%83%88%E3%82%B7%E3%83%9F%E3%83%A5%E3%83%AC%E3%83%BC%E3%82%BF)(めちゃ詳しく丁寧に教えてくれるサイト)
- [Amazon Echo (Alexa) のSkillの開発に必要な基本概念](https://qiita.com/chroju/items/3f30fe424df36e4b4d80#request)
 
- [Alexaスキルを実装トレーニング](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill)
 
  - [初めてのスキル開発](https://developer.amazon.com/ja/alexa-skills-kit/training/building-a-skill#%E7%AC%AC1%E5%9B%9E%20%E5%88%9D%E3%82%81%E3%81%A6%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%AB%E9%96%8B%E7%99%BA)
		
    - Alexaとは
    - Alexaスキル
    - スキル実行の仕組み

  - [対話モデルとAlexa SDK](https://developer.amazon.com/ja/blogs/alexa/post/07377568-2815-4028-8c21-409dd8e84fa2/alexa-training-jp-2nd)
    - 対話モデルの仕組み
    - インテント
    - スロット
      - [スロットリファレンス](https://developer.amazon.com/ja/docs/custom-skills/custom-interaction-model-reference.html)
      
      - JSON構造  
        <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/slots.png" width= "400px"/>

      - スロットタイプ  
        スロットには標準タイプいくがあると
        - 標準タイプ  
          [スロットタイプリファレンス](https://developer.amazon.com/ja/docs/custom-skills/slot-type-reference.html)

        - カスタム  
          - カスタムスロットタイプ名には英字のみ
          - 50,000個までのカスタムスロットタイプの値を指定できる
      
  
  - [音声ユーザーインターフェースの設計](https://developer.amazon.com/ja/blogs/alexa/post/cddf2434-42ee-422f-886d-5be9c36dba14/jp-training-chapter3)
    - 音声ユーザーインターフェースの設計
      Alexaスキルを開発する前に、どういう風にスキルを使うか、またどういう結果になるのかを明確にしてからIntentなど設計した方が良さそう

    - スキルのセッション管理
      会話を維持して会話進む必要がある場合
      
      - [ダイアログモデル](https://developer.amazon.com/ja/docs/custom-skills/dialog-interface-reference.html)  
        ユーザーから複数の情報を聞き出す機能   
        - [実装する時参考になるページ](https://dev.classmethod.jp/cloud/alexa-dialog-model/)

  - [データの保存](https://developer.amazon.com/ja/blogs/alexa/post/4144a8ea-7549-4c44-a4bd-e94cb93807ea/chapter4-jps)
      - DynamoDBとの連携
    
  - [アカウントリンクとホームカード機能](https://developer.amazon.com/ja/blogs/alexa/post/6df1f491-30f5-4451-b0da-bcd8f0a06a5c/chapter5-jp)  
      Alexaスキルと外部のWebシステムとの連携に利用するアカウントリンクとホームカード
      - OAuth2連携
    
  - [スキルの審査と公開](https://developer.amazon.com/ja/blogs/alexa/post/01cf37b8-cf81-4845-8523-41e69c252b95/jptraining6)
  
### 公開せずに実機操作

1. アイコンが必須(二つのサイズ)
    - 108x108ピクセルpng
    - 512x512ピクセルpng

2. コンソル  
    申請する際に不備ある場合は申請ページを参照そこにエラー情報が記載されている 

    - `公開するストアを選んで、公開するスキルの基本情報を入力`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/test1.png" width= "400px"/>

    - `アプリのプライバシとコンプライアンス（全ての項目は必須入力）`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/test2.png" width= "400px"/>

    - `アプリの公開範囲、スキルをテストするアカウントのメールアドレスを追加および地域`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/test3.png" width= "400px"/>

    - `入力されたものが問題なかったら下記画面になる。スキル公開しない場合審査申請を押さない`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/test4.png" width= "400px"/>

3. Amazon Alexaアプリ  
    アプリでスキルを有効にすることで実機でそのスキルが使えるになる    
    
    - `有効なスキルを選択`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/app1.png" height= "400px"/>

    - `作ったスキル名で検索`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/app2.png" height= "400px"/>
    
    - `スキルを有効する`  
      <img src="https://github.com/monstar-lab/amazon-echo-shiritori/wiki/images/app3.png" height= "400px"/>




## Intentの種類
- LaunchRequest  
  常に新しいセッションを開始

- IntentRequest  
  新しいセッションを開始するか、または既存のセッションを継続

- SessionEndedRequest  
  開いていたセッションが閉じる
  
  - 終了方法  
    - ユーザーが「終了して」と言った場合。
    - ユーザーが応答しなかった場合。
    - ユーザーが、端末によるユーザーの応答聞き取り中に、  
      音声インターフェースに定義されているインテントと一致しない言葉を発した場合。
    - エラーが発生した場合。

- [Intent](https://developer.amazon.com/ja/docs/custom-skills/handle-requests-sent-by-alexa.html#launchrequest)
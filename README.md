# ナレーションスタジオ ダウンロード

自分の声をナレーションにするWindows 10/11（64ビット）用試用版です。Pythonの追加インストールは不要です。

- [試用版の説明・ダウンロード](https://tsubakiworks.com/narration-trial)
- [Windows版の詳しい説明書](https://tsubakiworks.com/narration-windows-guide)
- [説明書PDF](https://tsubakiworks.com/downloads/narration-windows-guide.pdf)
- [録音の手順](https://tsubakiworks.com/narration-windows-guide#chapter-8)
- [音声付き紹介資料](https://tsubakiworks.com/narration-presentation)

## Bの声に対応した更新版

[最新配布リリース](https://github.com/satelabtsubakiyama-prog/narration-studio-downloads/releases/tag/trial-2026.12.18-voices)のAssetsから `NarrationStudioVoiceTrial_Windows_x64.zip` を保存し、新しいフォルダーにすべて展開して `NSVoice/NarrationStudioTrial.exe` を起動します。appとruntimeを一緒に置き、元の録音・学習データは消さないでください。同じURLの内容を2026-12-20に更新しています。

1. 「声の設定を開く」→「Bの声を準備する（Windows・初回）」を押します。
2. 初回は公式モデル約2.5GBと専用処理部品を取得します。保存先空き8GB以上・メモリ16GB以上を推奨します。Pythonの追加インストールは不要です。
3. 設定欄のB表示を確認し、短い原稿を生成・保存・試聴します。CPU処理には時間がかかります。

[詳しいBの手順](https://github.com/satelabtsubakiyama-prog/narration-studio-downloads/releases/download/trial-2026.12.18-voices/WINDOWS_B_VOICE_UPDATE.txt) / [Windows側Codexへの指示](https://github.com/satelabtsubakiyama-prog/narration-studio-downloads/releases/download/trial-2026.12.18-voices/WINDOWS_CODEX_B_VOICE_HANDOFF.md)

Bは採用済み合成音声の参照FLACを同梱します。Macの基準音声と音声データまで一致し、個人の録音ではありません。MacのMLX VoiceDesignとWindowsのQwen3-TTS Baseは生成方式が異なるため、声質・読み方の完全一致は保証しません。Windows生成音も本人の試聴が必要です。原稿や参照音声を外部へ送らず、準備後はPC内で生成します。

## 自分の声の登録・学習と録音の保存

複数人の声を名前ごとに登録・学習し、「登録した人の声」から選択できます。VOICEVOXの選択肢はありません。同じ大きなボタンで「録音開始→止めて聞く→この録音を採用して次へ」と進み、録音中は赤い表示・秒数・入力波形が出ます。

- 「途中保存して閉じる」で、10本未満でも採用済み・未採用の録音を保存できます。
- 再起動後は「途中保存した録音から続ける」で `recording-session.json` を選び、聞いて確認してから採用します。
- 「文章の番号を選んで録り直す」で、今の未採用録音を残しながら前の文章を選べます。
- 録り直しの途中で保存・終了しても、元の未採用録音と録り直した録音が両方残ります。
- 保存した録音途中保存フォルダーはJSONとWAVをまとめて保管してください。

[録音保存・再開の詳しい手順](https://github.com/satelabtsubakiyama-prog/narration-studio-downloads/releases/download/trial-2026.12.18-voices/WINDOWS_RECORDING_UPDATE.txt)

録音・学習・生成はPC内で処理し、本人の録音や学習済みモデルは配布物に含めません。音声生成・新規試聴はBを含め合計10回。録音・登録・学習は回数外。既存使用回数は同じWindowsユーザーで引き継ぎます。本人声の学習用モデル約1.7GBはBとは別の初回準備です。

## 対応ソースと確認範囲

同リリースの `narration-studio-trial-source-2026.12.18-voices.zip` が今回の対応ソースです。GitHub自動生成の「Source code (zip)」はこの案内リポジトリの文章だけです。アプリ部分はGNU AGPL v3以降、第三者部品は各ライセンスを維持。標準10回制限はAGPLによる変更・再配布権を制限しません。同版のアプリ・参照音声・ランチャー・ビルド手順・固定依存・通知・ランタイム内ソース・上流ソース入手先を含みます。非公開作業ログや個人データを含む元リポジトリ全体は公開していません。モデル本体は初回に上流から取得します。

ローカル285テスト、Claude Codeレビューと指摘修正、Windows CI 50554738098 の同梱exe自己診断を確認。起動、合成入力の録音保存・再開・録り直し、外部PythonなしでのB専用環境準備・固定依存でのB音声生成とWAV保存を検証しています。配布appと対応ソースを照合しました。元コード `db3a75091f46dfdd185bb7c53bf3c74e54d8e936`。

本人の実マイク録音・新たな実学習・声質の採用判断・実機PowerPoint再生は今回未検証です。未署名試用版です。保護機能を無効にせず、配布元とSHA256SUMS.txtを確認してください。PowerPoint本体は同梱しません。

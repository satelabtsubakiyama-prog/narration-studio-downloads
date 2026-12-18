# ナレーションスタジオ ダウンロード

自分の声をナレーションにする、Windows 10 / 11（64ビット）向けの無料試用版です。Pythonのインストールは不要です。

- [試用版の説明・ダウンロード](https://tsubakiworks.com/narration-trial)
- [Windows版の詳しい説明書（Web）](https://tsubakiworks.com/narration-windows-guide)
- [Windows版の説明書（PDF）](https://tsubakiworks.com/downloads/narration-windows-guide.pdf)
- [録音の手順](https://tsubakiworks.com/narration-windows-guide#chapter-8)
- [音声付き紹介資料](https://tsubakiworks.com/narration-presentation)

## 途中保存・再開・番号を選んで録り直せる版

[trial-2026.12.18-voices](https://github.com/satelabtsubakiyama-prog/narration-studio-downloads/releases/tag/trial-2026.12.18-voices) のAssetsから `NarrationStudioVoiceTrial_Windows_x64.zip` を保存し、すべて展開してNSVoice内のNarrationStudioTrial.exeを開きます。appとruntimeを一緒に置いてください。

複数人の声を名前ごとに登録・学習し、「登録した人の声」から選択できます。VOICEVOXの選択肢はありません。

同じ大きなボタンで「録音開始 → 止めて聞く → この録音を採用して次へ」と進みます。録音中は赤い表示・秒数・マイク入力の波形が出ます。録音・学習・生成はPC内で処理します。録音や学習済みモデルは配布物に含めません。音声生成と新規試聴は合計10回。録音・登録・学習そのものは回数外です。

## 録音の途中保存・再開と録り直し（2026-12-18更新）

- 録音画面の「途中保存して閉じる」で、10本未満でも採用済み・未採用の録音を保存できます。
- 再起動後は「途中保存した録音から続ける」で、保存フォルダー内の `recording-session.json` を選びます。聞いて確認してから採用します。
- 「文章の番号を選んで録り直す」で、何本前の文章でも選べます。今の未採用録音を残したまま録り直せます。
- 録り直しの途中で保存・終了しても、元の未採用録音と録り直した録音の両方が残ります。
- 保存した「録音途中保存_…」フォルダーはJSONとWAVをまとめて保管してください。
- 更新ZIPは以前の版と別フォルダーへすべて展開してください。録音保存フォルダーは削除しないでください。

[更新版の詳しい手順（テキスト）](https://github.com/satelabtsubakiyama-prog/narration-studio-downloads/releases/download/trial-2026.12.18-voices/WINDOWS_RECORDING_UPDATE.txt)

元コード `aef56cffa3d89ca7d8faad1fce0c4a62e5cd31b5`。ローカル276テスト、Claude Codeレビューと指摘修正、Windows CI50212719271で保存・再開・録り直しと同梱ランタイムの自己診断を確認。Mac専用追加女性声のモデル・実行環境は含みません。

## 対応ソース

同リリースの `narration-studio-trial-source-2026.12.18-voices.zip` がアプリの対応ソースです。GitHubの自動生成する「Source code (zip)」には、この案内リポジトリの文章だけが含まれます。

アプリ部分はGNU AGPL v3以降、第三者部品は各ライセンスです。標準ビルドの10回制限は、AGPLで認められる改変・再配布の権利を制限しません。ソースZIPにはアプリソース・ランチャー・ビルド手順・固定バージョン・通知・ランタイム内ソース・同版上流ソースの入手先を含みます。録音・モデル・非公開作業ログを含む元リポジトリ全体は公開していません。

## 確認範囲

Windows CIで起動・登録・録音操作と波形（合成入力）・標準音声生成を確認しています。本人のマイクでの録音・実学習・声質は、ご利用のPCで確認してください。未署名試用版です。セキュリティ機能を無効にせず、配布元とSHA256SUMS.txtを確認してください。PowerPoint本体は同梱していません。

# SKY FALL

ポップな3D落下サバイバルゲームの ver.1 プロトタイプです。

## 公開方法（GitHub Pages）
1. GitHub の SKY-FALL リポジトリを開く。
2. `index.html` が main ブランチ直下にあることを確認。
3. Settings → Pages → Build and deployment で Deploy from a branch を選択。
4. Branch: main / Folder: /(root) を選択して Save。
5. 数分後に https://yuyake1212.github.io/SKY-FALL/ を開く。

## Firebase 設定
このプロジェクトの Web SDK 設定は index.html に設定済みです。
Firebase Console → Authentication → Sign-in method で **Anonymous** と **Email/Password** の両方を有効化。
Firestore Database を作成し、Rules に firestore.rules の内容を貼り付けて Publish。

## ver.1 の内容
- Three.js による3Dステージ
- PC / スマホ操作
- 移動、ジャンプ、ダッシュ、体当たり
- 踏むと崩れる足場、落下判定
- CPU 3体とのローカル練習対戦
- Firebase匿名認証（ゲストプレイ）
- メールアドレス / パスワードでのアカウント登録・ログイン（ゲストデータを引き継ぎ）
- プロフィール名・アイコン画像の設定
- プレイ回数・優勝回数の保存
- CPU人数（1〜7体）と強さ（EASY / NORMAL / HARD）の選択

## 現時点の制限
現在はローカル練習版です。複数端末間のリアルタイム対戦、オンラインルーム、ルーム内CPU追加は未実装です。オンライン対戦は通信方式と負荷を検証してから追加します。

## アカウント機能の初期設定
Firebase Console → Authentication → Sign-in method で Anonymous と Email/Password を有効化してください。既存のFirestoreルールは自分の `players/{uid}` のみ読み書きできる設定のままで利用できます。プロフィール画像は256pxに縮小して保存します。

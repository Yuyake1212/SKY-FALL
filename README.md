# SKY FALL

ポップな3D落下サバイバルゲームです。ゲームプレイは ver.2.0 に更新されています。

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

## ver.2.0 の内容
- Three.js による3Dステージ
- 3階層の浮遊アリーナ、ジャンプパッド
- PC / スマホ操作
- 着地時の足場判定、落下・プレイヤー同士の衝突判定
- 移動、ジャンプ、ダッシュ、体当たり
- 踏むと崩れる足場、落下判定
- 衝撃波・トラップ・ブーストのアイテム
- CPUの移動先選択、階層移動、攻撃判断を改善
- キーボード操作説明をゲーム画面に表示
- CPU 1〜7体とのローカル練習対戦
- Firebase匿名認証（ゲストプレイ）
- メールアドレス / パスワードでのアカウント登録・ログイン（ゲストデータを引き継ぎ）
- プロフィール名・アイコン画像の設定
- プレイ回数・優勝回数の保存
- CPU人数（1〜7体）と強さ（EASY / NORMAL / HARD）の選択

## 現時点の制限
現在はローカル練習版です。オンラインルームとルーム内CPU追加はまだ未実装です。オンラインはWebRTC等を用いたリアルタイム通信、切断処理、ホスト権限、ゲーム状態同期を実装してから公開します。Firestoreへの高頻度位置書き込みだけでオンライン対戦を作ることは避けます。

## アカウント機能の初期設定
Firebase Console → Authentication → Sign-in method で Anonymous と Email/Password を有効化してください。既存のFirestoreルールは自分の `players/{uid}` のみ読み書きできる設定のままで利用できます。プロフィール画像は256pxに縮小して保存します。

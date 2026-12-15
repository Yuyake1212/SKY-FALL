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
Firebase Console → Authentication → Sign-in method → Anonymous を有効化。
Firestore Database を作成し、Rules に firestore.rules の内容を貼り付けて Publish。

## ver.1 の内容
- Three.js による3Dステージ
- PC / スマホ操作
- 移動、ジャンプ、ダッシュ、体当たり
- 踏むと崩れる足場、落下判定
- CPU 3体とのローカル練習対戦
- Firebase匿名認証とプレイヤープロフィール保存

## 現時点の制限
ver.1 はローカル練習版です。複数端末間のリアルタイム対戦、ルーム、ランキングはまだ実装していません。8人対戦は通信方式と負荷を検証してから追加します。

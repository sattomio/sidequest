# サイドクエスト（自分で公開する版）

本物の地図（OpenStreetMap）とスマホのGPSを使う版です。
ファイルは2つだけです。

- `index.html` … アプリ本体
- `config.js` … Firebase の設定（ふたりで共有するために使う）

`config.js` が空のままでも動きます。その場合は、その端末だけにデータが保存されます。

---

## 1. Firebase を用意する（ふたりで共有するため・無料）

1. https://console.firebase.google.com を開き、Googleアカウントでログインします。
2. 「プロジェクトを作成」→ 名前は何でもOK（例：`sidequest`）。Googleアナリティクスはオフで大丈夫です。
3. 左のメニューの「構築」→「Firestore Database」→「データベースを作成」。
   - ロケーション：`asia-northeast1（東京）`
   - 「本番環境モードで開始」を選びます。
4. Firestore の「ルール」タブを開き、中身を全部消して次を貼り付け、「公開」を押します。

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /rooms/{room}/{document=**} {
      allow read, write: if room.size() >= 12;
    }
  }
}
```

これで、**12文字以上の合言葉を知っている人だけ**がデータを読み書きできます。

## 2. 設定を config.js に貼る

1. Firebase の左上の歯車 →「プロジェクトの設定」。
2. 下の方の「マイアプリ」で `</>`（ウェブ）を押し、アプリ名を入れて登録します（Hosting のチェックは不要）。
3. 表示された `firebaseConfig = { ... }` の中身を、`config.js` の `firebase: { ... }` にそのまま写します。

```js
window.SQ_CONFIG = {
  firebase: {
    apiKey: "AIza....",
    authDomain: "sidequest-xxxx.firebaseapp.com",
    projectId: "sidequest-xxxx",
    storageBucket: "sidequest-xxxx.appspot.com",
    messagingSenderId: "1234567890",
    appId: "1:1234567890:web:abcdef"
  }
};
```

※ `apiKey` は公開されても大丈夫な値です（Firebaseの仕組み上、ページに書く前提のものです）。データを守るのは、上のルールと合言葉です。

## 3. GitHub Pages で公開する（無料）

位置情報は `https://` のページでしか使えないため、ネットに置く必要があります。

1. https://github.com でアカウントを作り、右上の「＋」→「New repository」。
   - 名前は何でもOK（例：`sidequest`）。**Public** のままで大丈夫です（合言葉はファイルに入っていません）。
2. 「uploading an existing file」から `index.html` と `config.js` をドラッグして「Commit changes」。
3. リポジトリの「Settings」→「Pages」→ Branch を `main` / `/(root)` にして「Save」。
4. 1〜2分待つと `https://あなたのID.github.io/sidequest/` で開けます。

## 4. ふたりのスマホで使う

1. 上のURLを、ふたりともスマホのブラウザで開きます。
2. 最初に「ふたりの合言葉」の画面が出ます。片方が「ランダムに作る」で作り、**同じ合言葉をもう片方にも入力**してもらいます（LINEなどで送ってOK）。
3. 「位置情報の利用を許可しますか？」と聞かれたら「許可」を選びます。
4. 設定アプリで、自分が「依頼する側」か「こなす側」かを選びます。
5. Safariなら「共有」→「ホーム画面に追加」で、アプリのように全画面で使えます。

## 仕組みとプライバシー

- **現在地は Firebase に保存しません。** そのため、相手に自分の位置が伝わることはありません。使い道は、地図の表示、距離の計算、徒歩ルートの計算だけです。ただし、ルートと近くのお店の検索のために、おおよその位置が下の OpenStreetMap 系のサーバーに送られます。
- ミッションの場所は、依頼する人が選んだお店や地点の座標として保存されます。
- 使っている無料サービス
  - 地図：OpenStreetMap（タイル）
  - 場所の検索：Nominatim（OpenStreetMap）
  - 徒歩ルート：routing.openstreetmap.de（OSRM）
  - データ共有：Firebase Firestore
- OpenStreetMap系のサービスは、ボランティアが運営する無料サーバーです。ふたりで使う程度なら問題ありませんが、大勢に配るような使い方は避けてください。

## うまくいかないとき

- **「この端末だけに保存中」と出る** → `config.js` が空か、内容が間違っています。
- **「接続エラー」と出る** → Firestore のルールを公開したか、合言葉が12文字以上かを確認してください。
- **現在地が出ない** → スマホの設定で、ブラウザ（Safari / Chrome）の位置情報をオンにしてください。iPhone は「設定」→「プライバシーとセキュリティ」→「位置情報サービス」→「Safariのサイト」。
- **音が鳴らない** → 一度画面をタップしてください。iPhone はマナーモード中だと鳴らないことがあります。

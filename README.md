# webTRX-connect-software

WebTRX Android版の配布専用リポジトリです。TT01と一般Androidで共通のUniversal APK（ARM32／ARM64）を配布します。開発ソース、試作APK、署名鍵、認証情報はここに置きません。

**配布準備中です。** 正式なAPKはまだ公開していません。

## オンライン更新

アプリの「APK更新・保守 → 最新版を確認」から確認する構成です。端末で内容を確認し、Android標準のインストール画面で更新を承認します。無人インストールは行いません。

- 更新情報：`https://github.com/T-labDevelopment/webTRX-connect-software/releases/latest/download/update.json`
- APK：`update.json` に記載した、リリースタグで固定されたHTTPS URL。同じリリースにAPKとJSONを添付します。
- 最新版が公開されていない、ネットワークに接続できない、または取得した内容が検証に通らない場合は、更新せず現行版を使い続けます。

更新情報の例（URL・版番号・チェックサムは説明用で、そのまま公開しないでください）：

```json
{
  "schemaVersion": 1,
  "applicationId": "jp.tlab.webtrxandroid",
  "versionCode": 100,
  "versionName": "1.0.0-example",
  "minSdk": 26,
  "apkUrl": "https://github.com/T-labDevelopment/webTRX-connect-software/releases/download/v-example/WebTRX-Android-universal.apk",
  "sha256": "<公開するAPKのSHA-256（64桁の16進数）>",
  "releaseNotes": "変更点"
}
```

`versionCode` は実際のAPKの値と一致させ、公開ごとに増やします。アプリは適用前にパッケージ名、インストール済み版との署名互換性、バージョン、OS・ABI、SHA-256を検証します。

## 公開手順

1. 配布用の署名済みAPKを用意し、署名・版番号・ABIを確認する。試作版と配布版の署名が異なる場合は、配布前に移行方法を決める。
2. 下書きReleaseにAPKと `update.json` を添付する。JSONには同じタグのAPK URLと、実際のAPKから求めたSHA-256を記載する。
3. 公開前に検証版でTT01・一般Androidの上書き更新を試す。登録が残ること、受信から復帰すること、送信が自動再開しないことを確認する。
4. 確認後にReleaseを公開して最新版に設定し、ログインせずにJSONとAPKを取得できることを確認する。

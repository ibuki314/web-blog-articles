---
draft: false
slug: 'chrome-debug-alert'
description: 'ChromeでClaudeやChatGPTの拡張機能が表示する「このブラウザのデバッグを開始しました」を非表示にする方法を解説します。起動オプションと管理ポリシーによる設定手順、それぞれの注意点を紹介します。'
tag: ['Chrome', 'macOS', 'Claude', 'ChatGPT']
published: '2026-10-31'
updated: '2026-10-31'
---

# 「Claude / ChatGPT」がこのブラウザのデバッグを開始しました、を非表示にする

ClaudeやChatGPTの拡張機能でブラウザを操作すると、画面上部に「このブラウザのデバッグを開始しました」と表示されることがあります。

![Chrome上部の通知：「ChatGPT」がこのブラウザのデバッグを開始しました|744](image.png)

これを無効化する設定はありません。（`chrome://settings/` および `chrome://flags/`）

しかし、次のいずれかの条件を満たす場合に警告を表示しない処理が実装されています。

1. Chromeを `--silent-debugger-extension-api` オプション付きで起動している。
2. 拡張機能がChromeの管理ポリシーによってインストールされている。

<details><summary>参考: Chromium ソースコード</summary>

https://github.com/chromium/chromium/blob/main/chrome/browser/extensions/api/debugger/debugger_api.cc#L669-L681

</details>

## 方法1: Chrome を `--silent-debugger-extension-api` で起動する

Chromeをターミナルから `--silent-debugger-extension-api` をつけて起動することで拡張機能のデバックバナーが非表示になります。ただし、Chromeを終了するとリセットされるのに加えて、すべての拡張機能に対してバナーが非表示になります。

Chromeを終了しターミナルから以下で再度開いてください。

### macOS

```
open -b com.google.Chrome --args --silent-debugger-extension-api
```

<details><summary>ショートカットを作成してDockに追加する</summary>

![macOSのショートカット「Chrome」の設定例。「シェルスクリプトを実行」に上記の起動コマンドを入力し、シェルにzshを選択](image-12.png)

</details>

### Windows

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --silent-debugger-extension-api
```

## 方法2: 管理ポリシーから拡張機能をインストールする

Chromeにインストールを強制された拡張機能はデバックバナーが非表示になります。

![Chromeの拡張機能一覧。ChatGPTとClaudeに組織管理のアイコンが付き、上部に「お使いのブラウザは組織によって管理されています」と表示](image-13.png)

しかし、以下のデメリットがあります。

- Chromeのすべてのプロファイルに拡張機能がインストールされる。
- 「このデバイスは組織によって管理されています。」と表示される。

<details><summary>Chrome アプリと拡張機能のポリシーを設定する（Mac）</summary>

Chromeの管理ポリシーの [`ExtensionInstallForcelist`](https://chromeenterprise.google/policies/?policy=ExtensionInstallForcelist) を使うことでChromeに拡張機能のインストールを強制します。

[Chrome アプリと拡張機能のポリシーを設定する（Mac）](https://support.google.com/chrome/a/answer/7517624?hl=ja)

### Chrome 拡張機能の ID を取得する

1. [Chrome ウェブストア](https://chromewebstore.google.com/category/extensions)を開きます。
2. 目的のアプリまたは拡張機能を検索して選択します。
3. URLを確認します。IDはURLの末尾にある長い文字列です。

[![Chrome ウェブストアでChatGPT拡張機能を開く。URL末尾の拡張機能IDは hehggadaopoacecdllhhajmbjkdcmajg](image-10.png)](https://chromewebstore.google.com/detail/chatgpt/hehggadaopoacecdllhhajmbjkdcmajg)

[![Chrome ウェブストアでClaude拡張機能を開く。URL末尾の拡張機能IDは fcoeoabgfenejglbffodgkkbkcdhcgfn](image-9.png)](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)

### 構成プロファイルを作成する

`ExtensionInstallForcelist` を確認してください。 `<array> … </array>` 内の拡張機能が強制インストールされます。拡張機能のIDが正しいことを確認してください。

```xml:macOS.mobileconfig showLineNumbers {19-26} /hehggadaopoacecdllhhajmbjkdcmajg/ /fcoeoabgfenejglbffodgkkbkcdhcgfn/
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>PayloadContent</key>
    <array>
      <dict>
        <key>PayloadContent</key>
        <dict>
          <key>com.google.Chrome</key>
          <dict>
            <key>Forced</key>
            <array>
              <dict>
                <key>mcx_preference_settings</key>
                <dict>


<key>ExtensionInstallForcelist</key>
<array>
  <!-- ChatGPT -->
  <string>hehggadaopoacecdllhhajmbjkdcmajg;https://clients2.google.com/service/update2/crx</string>

  <!-- Claude -->
  <string>fcoeoabgfenejglbffodgkkbkcdhcgfn;https://clients2.google.com/service/update2/crx</string>
</array>


                </dict>
              </dict>
            </array>
          </dict>
        </dict>
        <key>PayloadIdentifier</key>
        <string>local.personal.chrome.extensions.forcelist</string>
        <key>PayloadType</key>
        <string>com.apple.ManagedClient.preferences</string>
        <key>PayloadUUID</key>
        <string>A5C53548-65AA-11E7-907B-A6006AD3DBA0</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
      </dict>
    </array>
    <key>PayloadDisplayName</key>
    <string>Google Chrome - ChatGPT・Claude拡張機能</string>
    <key>PayloadDescription</key>
    <string>Google Chrome に ChatGPT および Claude の拡張機能を強制インストールします</string>
    <key>PayloadIdentifier</key>
    <string>local.personal.chrome.extensions</string>
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadUUID</key>
    <string>13577098-73A0-4617-87E1-B5B086F23371</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
  </dict>
</plist>
```

### 構成プロファイルをインストールする

1. 作成した `*.mobileconfig` をダブルクリックします。
2. macOSの「システム設定」を開きます。
3. 「一般」→「デバイス管理」を選択します。
4. ダウンロード済みの構成プロファイルを選択します。
5. 内容を確認し、「インストール」を実行します。
6. 必要に応じてMacの管理者パスワードを入力します。

### Chrome でポリシーが適用されているか確認する

`chrome://policy` にアクセスし「ポリシーを再読み込み」をクリックします。

![Chromeのポリシー画面。左上の「ポリシーを再読み込み」ボタンで設定を再読み込み](image-11.png)

</details>

- [Chrome アプリと拡張機能のポリシーを設定する（Windows）](https://support.google.com/chrome/a/answer/7532015?hl=ja)
- [Chrome アプリと拡張機能のポリシーを設定する（Linux）](https://support.google.com/chrome/a/answer/7517525?hl=ja)

## どちらを使用しますか

起動時に毎回オプションを指定せず、特定の拡張機能だけに設定を適用したい場合は、管理ポリシーを使う方法がオススメです。

## 参考資料

- [Chromium: デバッグバナーの表示条件](https://github.com/chromium/chromium/blob/main/chrome/browser/extensions/api/debugger/debugger_api.cc)
- [ExtensionInstallForcelistの仕様](https://chromeenterprise.google/policies/?policy=ExtensionInstallForcelist)
- [Chrome アプリと拡張機能のポリシーを設定する（Mac）](https://support.google.com/chrome/a/answer/7517624?hl=ja)
- [Chrome アプリと拡張機能のポリシーを設定する（Windows）](https://support.google.com/chrome/a/answer/7532015?hl=ja)
- [Chrome アプリと拡張機能のポリシーを設定する（Linux）](https://support.google.com/chrome/a/answer/7517525?hl=ja)
- [UiPath: デバッグ警告の制御](https://docs.uipath.com/ja/studio-web/automation-cloud/latest/user-guide/debugging-banner-notification-after-extension-upgrade-to-manifest-v3)

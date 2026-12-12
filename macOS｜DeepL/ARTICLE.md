---
draft: false
slug: "deepl-restore-code"
description: 'DeepL拡張機能の「Webサイトを翻訳」で <code> まで翻訳されてしまう問題を、原文に戻すスクリプトで解決します。translate="no" が効かなかった経緯とスクリプトの仕組みを解説します。'
tag: ["DeepL", "Chrome", "JavaScript"]
published: "2026-11-10"
updated: ""
---

# DeepL拡張機能に翻訳された `<code>` を原文に戻す

Chrome拡張機能のDeepL翻訳にある「Webサイトを翻訳」は非常に便利ですが、`<code>` のような翻訳してほしくない部分まで翻訳してしまうことがあります。コマンドや関数名が日本語になってしまうと、技術文書はかえって読みにくくなります。

今回は `<code>` の原文を復元するスクリプトを作成し、DeepLの「Webサイトを翻訳」をより快適に使えるようにします。

## `translate="no"` が効かない

HTMLには翻訳の対象外であることを示す [`translate` 属性](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Global_attributes/translate)があります。そこで、DeepL拡張機能（1.107.0）にWebページを翻訳させる前に `<code>` へ `translate="no"` をつけるスクリプトを書いたのですが、効果がありませんでした。

DeepL拡張機能は `<code>` 単体ではなく、段落などある程度まとまった単位でHTMLを翻訳するようです。

## `<code>` が翻訳されたら原文に戻す

翻訳そのものを防げないので、やや強引ですが `<code>` の中身が原文と変わったら原文に戻すスクリプトにします。

```js:script.js showLineNumbers
(() => {
  const translatedAttribute = "data-dl-translated";
  const idAttribute = "data-dl-uid";

  let originals = new WeakMap();
  let byId = new Map();
  let path = location.pathname;

  function snapshot(code, phase = "normal") {
    return { html: code.innerHTML, phase };
  }

  function restore(code, original) {
    if (code.innerHTML !== original.html) {
      code.innerHTML = original.html;
      code.querySelectorAll("*").forEach((element) => {
        element.setAttribute(translatedAttribute, "true");
      });
    }

    original.phase = "done";
    original.html = code.innerHTML;
  }

  function processCode(code, marked) {
    if (code.isContentEditable) return;

    const id = code.getAttribute(idAttribute);
    const translated = code.getAttribute(translatedAttribute) === "true";
    let original = originals.get(code) || byId.get(id);

    if (marked.has(code)) {
      if (!original) return;

      if (original.phase === "normal") {
        original = snapshot(code, "pending");
      } else {
        restore(code, original);
      }
    } else {
      if (translated && (!original || original.phase === "pending")) return;

      if (!original || original.html !== code.innerHTML || (!translated && original.phase !== "normal")) {
        original = snapshot(code);
      }
    }

    originals.set(code, original);
    if (id !== null) byId.set(id, original);
  }

  function update(records = []) {
    if (path !== location.pathname) {
      originals = new WeakMap();
      byId = new Map();
      path = location.pathname;
    }

    const marked = new Set(
      records
        .filter(
          (record) =>
            record.type === "attributes" &&
            record.attributeName === translatedAttribute &&
            record.target.getAttribute(translatedAttribute) === "true",
        )
        .map((record) => record.target),
    );

    document.querySelectorAll("code").forEach((code) => {
      processCode(code, marked);
    });

    observer.takeRecords();
  }

  const observer = new MutationObserver(update);
  observer.observe(document, {
    subtree: true,
    childList: true,
    characterData: true,
    attributes: true,
    attributeFilter: [translatedAttribute, idAttribute],
  });
  update();
})();
```

## スクリプトの仕組み

DeepL拡張機能は翻訳した要素に `data-dl-translated="true"` を、翻訳対象の要素に `data-dl-uid` をつけます。スクリプトはこの2つの属性とDOMの変更を `MutationObserver` で監視し、ページ内のすべての `<code>` を次の流れで処理します。

1. 翻訳前の `<code>` の `innerHTML` を原文として保存する。
2. `<code>` に `data-dl-translated="true"` がついたら、その時点の内容を控えて翻訳待ちにする。
3. もう一度 `data-dl-translated="true"` がついたとき、中身が原文と違っていれば原文に戻す。

### 原文の保存

原文は `<code>` 要素をキーにした `WeakMap` に保存します。あわせて `data-dl-uid` をキーにした `Map` にも保存しているので、要素が別のものに差し替えられても同じ ID から原文を探せます。

### 3つの状態

`<code>` ごとに `phase` という状態を持たせています。

| `phase`   | 状態                             |
| --------- | -------------------------------- |
| `normal`  | 翻訳されていない。原文を保存する |
| `pending` | 翻訳マークがついた。書き換え待ち |
| `done`    | 原文に戻した                     |

`pending` の間は内容が変わっても原文を上書きしません。翻訳された内容を原文として保存してしまうのを防ぐためです。

「翻訳を元に戻す」などで `data-dl-translated` が外れた場合は `normal` に戻り、あらためて原文を保存し直します。

### 再翻訳を防ぐ

原文に戻したあと、`<code>` の子要素に `data-dl-translated="true"` をつけています。翻訳済みの印をつけておくことで、戻した原文が再び翻訳されないようにしています。

### そのほかの処理

- `location.pathname` が変わったら保存した原文を破棄します。ページ遷移でDOMを書き換えるSPAで、前のページの原文が残らないようにするためです。
- `contentEditable` な `<code>` は対象外です。入力中の内容を書き換えないためです。
- 処理の最後に `observer.takeRecords()` を呼び、スクリプト自身による書き換えで処理が再実行されないようにしています。

## 注意点

- `data-dl-translated` と `data-dl-uid` はDeepL拡張機能の内部実装です。動作を確認したのは 1.107.0 で、拡張機能の更新によって動かなくなる可能性があります。
- 原文に戻るのは `<code>` の中身だけです。`<code>` を含む文章自体は翻訳されたままなので、語順によっては訳文とコードの対応が不自然になることがあります。
- スクリプトは翻訳前の内容を原文として保存します。翻訳が終わったあとに実行しても原文には戻せません。

## 参考資料

- [MDN: `translate` 属性](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Global_attributes/translate)
- [MDN: MutationObserver](https://developer.mozilla.org/ja/docs/Web/API/MutationObserver)
- [Chrome ウェブストア: DeepL翻訳](https://chromewebstore.google.com/detail/deepl/cofdbpoegempjloogbagkncekinflcnj)

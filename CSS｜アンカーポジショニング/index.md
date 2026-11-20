---
draft: false
slug: "css-anchor-positioning-api"
description: "CSS アンカーポジショニングの基本を、anchor-name・position-anchor・anchor()・position-area・anchor-size() の使い方と図解で紹介します。"
tag: ["CSS"]
published: "2026-11-20"
updated: ""
---

# CSS アンカーポジショニングを使う

CSS アンカーポジショニングを使うと、ある要素の位置を、別の要素（アンカー）を基準にして指定できます。この機能により、メニューやサブメニュー、ツールチップ、ラベル、カードなど、多くのインターフェイスにおける複雑なレイアウトが簡素化されます。

## アンカーを作成する

要素に `anchor-name` で 1 つ以上の識別子となるアンカー名を付与すると、アンカー要素として定義されます。名前には接頭辞 `--` をつけます。

```css
.button {
  anchor-name: --button;
}
```

配置したい要素からは、`position-anchor` でこのアンカー名を参照します。

https://codepen.io/editor/ibuki314/embed/01a18a5d-564e-7629-89bd-ad63586ec7bb?default-tab=css%2Cresult

この例では `<button>` に対してツールチップを設定しています。

`position-anchor` でアンカーを指定し、`position-area` でアンカーの上にツールチップを配置します。このように CSS アンカーポジショニングの登場で相対的な位置指定の幅が広がりました。

## アンカー基準の位置

`anchor()` を使用することでアンカーの辺を基準に位置を指定できます。

```css
&::before {
  position: absolute;
  position-anchor: --button;

  top: anchor(top); /* top, center, bottom */
  left: anchor(right); /* left, center, right */
}
```

上の例では `::before` をアンカー（`--button`）の右隣に、上辺を揃えて配置します。

```text
           anchor(right)
                |
+---------------+---------------+ --- anchor(top)
|               |               |
|   --button    |   ::before    |
|               |               |
+---------------+               |
                |               |
                +---------------+
```

`position-area` は、アンカーを中心とした 3×3 のグリッド上の領域を指定して要素を配置します。先ほどと同じ配置を再現することも可能です。

```css
&::after {
  position: absolute;
  position-anchor: --button;

  position-area: right span-bottom; /* left, right, top, bottom, center, span-* */
}
```

`span-*` はグリッドの 2 マスにまたがって配置します。たとえば `span-bottom` は `center` と `bottom` にまたがります。

```text
             left        center       right
        +------------+------------+------------+
top     |            |            |            |
        |            |            |            |
        +------------+------------+------------+
center  |            |  --button  |############|
        |            |            |############|
        +------------+------------+############+
bottom  |            |            |############|
        |            |            |############|
        +------------+------------+------------+

        # = position-area: right span-bottom
```

`span-all` を指定すると、3 マスすべてにまたがって配置されます。

```css
&::after {
  position-area: top span-all; /* top だけでも同じ */
}
```

```text
             left        center       right
        +------------+------------+------------+
top     |######################################|
        |######################################|
        +------------+------------+------------+
center  |            |  --button  |            |
        |            |            |            |
        +------------+------------+------------+
bottom  |            |            |            |
        |            |            |            |
        +------------+------------+------------+

        # = position-area: top span-all
```

`top` のように辺を表すキーワードを 1 つだけ指定した場合、もう一方は自動的に `span-all` と解釈されます。つまり `position-area: top` は `position-area: top span-all` と同じです。なお `center` を 1 つだけ指定した場合は `center center` になります。

> [!NOTE]
> グリッドは通常ビューポートに従いますが、先祖に `position: relative` や `absolute` などがあればそれに従います。

## アンカー基準のサイズ

`anchor-size()` を使用することでアンカーのサイズを適用できます。

```css
&::before {
  position: absolute;
  position-anchor: --button;

  width: calc(anchor-size(width) * 2); /* アンカーの幅 * 2 */
  height: anchor-size(height); /* アンカーの高さ */
}
```

## ユースケース

https://codepen.io/editor/ibuki314/embed/01a1f7c5-3c3e-7e2a-8822-4cebe73e9f70?default-tab=css%2Cresult

この例ではアクティブなタブへ背景が追尾するアニメーションを実装しています。

`top` と `left` に `anchor()` を、`width` と `height` に `anchor-size()` を当てて `<div>` の `::before` を `<button>` に追従させています。JavaScript では選択されたタブを管理するだけで、アニメーションは CSS で完結します。

## まとめ

- `anchor-name` で要素をアンカーとして定義し、`position-anchor` で配置する要素からそのアンカーを参照する
- `anchor()` を使うと、アンカーの辺を基準にして `top` や `left` などの位置を指定できる
- `position-area` を使うと、アンカーを中心とした 3×3 のグリッド上の領域で配置を指定できる。`span-*` や `span-all` で複数のマスにまたがって配置できる
- `anchor-size()` を使うと、アンカーの幅や高さを基準にしてサイズを指定できる

## 参考

- [MDN: `anchor-name`](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Properties/anchor-name)
- [MDN: `position-anchor`](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Properties/position-anchor)
- [MDN: `position-area`](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Properties/position-area)
- [MDN: `anchor()`](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Values/anchor)
- [MDN: `anchor-size()`](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Values/anchor-size)
- [Chrome for Developers: CSS アンカーポジショニングの概要](https://developer.chrome.com/blog/anchor-positioning-api?hl=ja)
- [ICS MEDIA: CSSアンカーポジショニング入門](https://ics.media/entry/251215/)

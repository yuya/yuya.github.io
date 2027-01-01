# yuya.github.io

サイトの中身は `index.md` だけを書き換えます。HTML は書きません。

- `index.md` … 箇条書きの Markdown。push すると GitHub Pages（Jekyll）が自動で HTML に変換して公開します。
- `_layouts/default.html` … 見た目（フォント・中央寄せ・行頭の「*」）。ふだんは触りません。
- `fonts/` … x8y12pxDenkiChip（SIL Open Font License）。

## 書き方

```markdown
* portfolio
  * [作品の名前](https://作品のURL)
* links
  * [github](https://github.com/yuya)
```

入れ子は、親の「* 」の後ろにそろえて半角スペース2つ下げます。

## アイコン

リンク先のドメインの favicon が自動で付きます。行ごとに決まるので、並べ替えても大丈夫です。
自前のアイコンを使う行だけ、リンクの直後に指定を足します（16×16 の単色 SVG を `icons/` に置く）。

```markdown
  * [lifeslice-mirror](https://…){: data-icon="/icons/lifeslice-mirror.svg"}
```

色つきの画像をそのまま出したいとき（favicon が自動で取れない新しいサイトなど）は `data-favicon` を使います。

```markdown
  * [web-shodo](https://…){: data-favicon="/icons/web-shodo.svg"}
```

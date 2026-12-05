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

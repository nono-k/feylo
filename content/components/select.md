---
title: "Select"
description: "CSSで見た目を変えられるselect要素の実装方法を紹介します。ネイティブのキーボード操作やフォーム送信を保ったまま、閉じたボタンと選択肢リストを装飾できます。"
image: "/images/components/select.jpg"
---

## カスタマイズ可能なselect要素

以前の`<select>`要素は、閉じたボタンも開いた選択肢リストも、各ブラウザ独自で描画するものでした。枠線や文字色は変えられても、矢印や選択肢の中身、リストの角丸まではCSSの対象になりにくく、見た目を揃えるために`<div>`とJavaScriptでプルダウンを自作する実装がよく使われていました。自作すると、矢印キーでの移動、Escでの閉じる、スクリーンリーダーへの選択状態の通知など自前で実装する必要がありました。

カスタマイズ可能なselect要素は、その`<select>`自体をHTMLとCSSで装飾できる仕組みです。閉じたボタン、開いたリスト、矢印、選択中のチェックマークをスタイルの対象にできます。

対応ブラウザは次の通りになります。

::baseline-status
---
featureId: customizable-select
---
::

対応ブラウザでは次のようなカスタマイズされた`<select>`要素が作れます。

::preview-iframe
---
html: |
  <div class="c-select-wrap">
    <label for="favorite-food">好きな食べ物</label>
    <select class="c-select" id="favorite-food">
      <button>
        <selectedcontent></selectedcontent>
      </button>
      <optgroup label="ご飯類">
        <legend>ご飯類</legend>
        <option value="onigiri">
          <span class="c-select-emoji" aria-hidden="true">🍙</span>
          <span class="c-select-text">おにぎり</span>
        </option>
        <option value="curry">
          <span class="c-select-emoji" aria-hidden="true">🍛</span>
          <span class="c-select-text">カレー</span>
        </option>
        <option value="sushi">
          <span class="c-select-emoji" aria-hidden="true">🍣</span>
          <span class="c-select-text">寿司</span>
        </option>
      </optgroup>
      <hr>
      <optgroup label="麺類">
        <legend>麺類</legend>
        <option value="ramen">
          <span class="c-select-emoji" aria-hidden="true">🍜</span>
          <span class="c-select-text">ラーメン</span>
        </option>
        <option value="pasta">
          <span class="c-select-emoji" aria-hidden="true">🍝</span>
          <span class="c-select-text">パスタ</span>
        </option>
      </optgroup>
      <hr>
      <optgroup label="スイーツ">
        <legend>スイーツ</legend>
        <option value="cake">
          <span class="c-select-emoji" aria-hidden="true">🍰</span>
          <span class="c-select-text">ケーキ</span>
        </option>
        <option value="ice-cream">
          <span class="c-select-emoji" aria-hidden="true">🍦</span>
          <span class="c-select-text">アイスクリーム</span>
        </option>
        <option value="pudding">
          <span class="c-select-emoji" aria-hidden="true">🍮</span>
          <span class="c-select-text">プリン</span>
        </option>
      </optgroup>
    </select>
  </div>
css: |
  .c-select-wrap {
    margin-top: 2rem;
  }

  .c-select,
  .c-select::picker(select) {
    appearance: base-select;
  }

  .c-select {
    min-width: 16rem;
    border: 1px solid #000;
    background: #fff;
    padding: 0.5rem 0.75rem;
    margin-left: 0.75rem;
    cursor: pointer;
  }

  .c-select::picker-icon {
    transition: rotate 0.3s;
  }

  .c-select:open::picker-icon {
    rotate: 180deg;
  }

  .c-select::picker(select) {
    margin-top: 4px;
    border: 1px solid #000;
    border-radius: 8px;
    padding: 0.5rem;
    opacity: 0;
    top: calc(anchor(bottom) + 1px);
    left: anchor(10%);
    transition-property: display, overlay, opacity;
    transition-duration: 0.3s;
    transition-behavior: allow-discrete;
  }

  .c-select:open::picker(select) {
    opacity: 1;
  }

  @starting-style {
    .c-select:open::picker(select) {
      opacity: 0;
    }
  }

  .c-select option {
    gap: 0.125rem;
    padding: 0.35rem 0.65rem;
    border-radius: 4px;
  }

  .c-select option:hover,
  .c-select option:focus {
    background: #f3f3f3;
  }

  .c-select option:checked {
    font-weight: 700;
  }

  .c-select optgroup legend {
    font-size: 1.1rem;
    font-weight: 700;
    margin-bottom: 0.25rem;
  }

  .c-select hr {
    margin-block: 0.25rem;
  }

  .c-select-emoji {
    display: inline-block;
    margin-right: 0.25rem;
    margin-top: -0.5rem;
  }

  /* 選択した際に絵文字は非表示にする */
  selectedcontent .c-select-emoji {
    display: none;
  }

  .container {
    align-items: start;
  }

height: 400px;
---
::

この記事では、上記のデモを例に、次の内容を解説します。

- `appearance: base-select` でカスタマイズを有効にする
- `<button>` と `<selectedcontent>` で閉じたボタンを作る
- `::picker(select)`、`::picker-icon`、`::checkmark` でリストとアイコンを装飾する
- `<optgroup>` と `<hr>` で選択肢をグループ化する
- 未対応ブラウザでは従来の `<select>` に戻す

複数選択（`multiple`）や、リストを常時表示する `size` 付きの選択ボックスは、ここで扱うカスタマイズの対象外です。

## カスタマイズを有効にする

カスタマイズは、`<select>` と、開いたリストを表す `::picker(select)` の両方に `appearance: base-select` を指定して有効にします。`::picker(select)` は、クリックで開く選択肢のポップオーバーです。

```css [CSS]
.c-select,
.c-select::picker(select) {
  appearance: base-select;
}
```

このルールには `appearance` だけを書きます。`::picker()` を解釈できないブラウザは、セレクタリスト全体を無効としてルールごと捨てます。同じルールに `border` や `padding` を書くと、未対応ブラウザではその宣言まで消えます。見た目の指定は、次のように別ルールへ分けます。

```css [CSS]
.c-select {
  min-width: 16rem;
  border: 1px solid #000;
  background: #fff;
  padding: 0.5rem 0.75rem;
  margin-left: 0.75rem;
  cursor: pointer;
}
```

`<select>` だけに `appearance: base-select` を指定すると、閉じたボタンだけが新しい描画になり、リストはOS標準のままにできます。`::picker(select)` だけを指定しても、カスタマイズは始まりません。デザインを揃えるときは、ボタンとリストの両方を指定します。

## HTML

マークアップは従来の `<select>` に、閉じた状態を表す `<button>` を足した形です。デモの骨組みは次のようになります。

```html [HTML]
<div class="c-select-wrap">
  <label for="favorite-food">好きな食べ物</label>
  <select class="c-select" id="favorite-food">
    <button>
      <selectedcontent></selectedcontent>
    </button>
    <optgroup label="ご飯類">
      <legend>ご飯類</legend>
      <option value="onigiri">
        <span class="c-select-emoji" aria-hidden="true">🍙</span>
        <span class="c-select-text">おにぎり</span>
      </option>
      <!-- ほかの option -->
    </optgroup>
    <hr>
    <optgroup label="麺類">
      <legend>麺類</legend>
      <!-- option -->
    </optgroup>
  </select>
</div>
```

各要素の役割は次のとおりです。

| 要素 | 説明 |
| --- | --- |
| `label` | セレクトの名前。`for` で `<select>` の `id` と対応させる |
| `select` | 選択UI全体。送信される値は、これまでどおり選んだ `<option>` の `value` |
| `button` | リストを開くボタン。`<select>` の最初の子に1つだけ置く |
| `selectedcontent` | 選択中の `<option>` の中身が複製されて表示される |
| `optgroup` | 選択肢のグループ。グループ名は `label` 属性か `<legend>` で指定する |
| `option` | 1つの選択肢。絵文字とテキストを `<span>` で分けて入れている |
| `hr` | グループのあいだの区切り |

`<button>` は、ブラウザ標準の閉じた表示を置き換えます。ボタンの中にリンクや別のボタンを入れても、全体が1つのボタンとして扱われ、中の要素は個別にフォーカスできません。

`<selectedcontent>` を置くと、閉じたボタンに出るラベルをCSSで調整できます。置かない場合、ブラウザは選択中のテキストをそのままボタンに出します。選択が変わると、`<selectedcontent>` の中身も新しい `<option>` の複製に差し替わります。

`<option>` にはテキストに加えて、`<span>` や `<img>` などの要素を置けます。デモでは絵文字と料理名を別の `<span>` にしているので、それぞれにスタイルを当てられます。絵文字は装飾なので、読み上げが不要なら次のように `aria-hidden="true"` を付けます。付けないと、「おにぎり おにぎり」のようにラベルが二重に読まれることがあります。

```html [HTML]
<option value="onigiri">
  <span class="c-select-emoji" aria-hidden="true">🍙</span>
  <span class="c-select-text">おにぎり</span>
</option>
```

未対応ブラウザは `<button>` と `<selectedcontent>` を無視し、`<option>` の中はテキストだけに落として従来の `<select>` として描画します。絵文字と料理名は並んで表示されるので、未対応環境でも意味が通る文言にしておきます。

## 閉じたボタンに出す内容を調整する

`<selectedcontent>` は選択中の `<option>` の複製になるので、リスト側のマークアップをボタン側だけ変えられます。デモでは、リストには絵文字を残し、選択中では絵文字を隠しています。

```css [CSS]
.c-select-emoji {
  display: inline-block;
  margin-right: 0.25rem;
  margin-top: -0.5rem;
}

/* 選択した際に絵文字は非表示にする */
selectedcontent .c-select-emoji {
  display: none;
}
```

## 矢印アイコン

閉じたボタンの矢印は `::picker-icon` で指定します。`:open` と組み合わせると、リストが開いているあいだだけ回転させられます。

```css [CSS]
.c-select::picker-icon {
  transition: rotate 0.3s;
}

.c-select:open::picker-icon {
  rotate: 180deg;
}
```

`::picker-icon` はアクセシビリティツリーに載らないので、`content` で別の記号に変えても読み上げられません。意味は矢印の向きや隣接するラベルで伝わるようにします。

## 選択肢リスト

開いたリストは `::picker(select)`、各項目は `option` で装飾します。特定の `<select>` だけを対象にするときは、`.c-select::picker(select)` のように元の要素と組み合わせます。

```css [CSS]
.c-select::picker(select) {
  margin-top: 4px;
  border: 1px solid #000;
  border-radius: 8px;
  padding: 0.5rem;
}

.c-select option {
  gap: 0.125rem;
  padding: 0.35rem 0.65rem;
  border-radius: 4px;
}

.c-select option:hover,
.c-select option:focus {
  background: #f3f3f3;
}
```

カスタマイズを有効にした `<option>` は、初期状態で `display: flex` と`align-items: center`になります。なので、ここでは横並びの`flex`を指定する必要はなく、間隔(gap)のみ指定しています。

選択中の項目は `:checked`、行頭のチェックマークは `::checkmark` です。デモでは選択中の文字を太くしています。

```css [CSS]
.c-select option:checked {
  font-weight: 700;
}
```

チェックマークはフレックスアイテムなので、`order` と `margin-left: auto` で行末へ動かせます。表示する記号も `content` で変えられます。

```css [CSS]
.c-select option::checkmark {
  order: 1;
  margin-left: auto;
  content: "✓";
}
```

チェックマークが不要なら `display: none` で消せます。`::checkmark` も読み上げ対象外です。

## optgroupとhrでグループ化する

デモでは、ご飯類・麺類・スイーツを `<optgroup> <legend>` で分け、グループのあいだに `<hr>` を置いています。カスタマイズ後の `<optgroup>` は、ほかのブロック要素と同じようにスタイルできます。

```css [CSS]
.c-select optgroup legend {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 0.25rem;
}

.c-select hr {
  margin-block: 0.25rem;
}
```

グループ名をCSSで細かく整えたいときは、`<optgroup>` の子に `<legend>` を置けます。`<legend>` のテキストがグループ名になり、`label` 属性の代わりになります。

```html [HTML]
<optgroup label="ご飯類">
  <legend>ご飯類</legend>
  <option value="onigiri">
    <span class="c-select-emoji" aria-hidden="true">🍙</span>
    <span class="c-select-text">おにぎり</span>
  </option>
</optgroup>
```

`<optgroup>` は入れ子にできないので注意しましょう。

## 開閉アニメーション

選択肢リストはポップオーバーとして開閉します。`dialog` のフェードと同じく、`display` と `overlay` をトランジションに含め、`transition-behavior: allow-discrete` と `@starting-style` で出現時の開始状態を指定します。

```css [CSS]
.c-select::picker(select) {
  opacity: 0;
  transition-property: display, overlay, opacity;
  transition-duration: 0.3s;
  transition-behavior: allow-discrete;
}

.c-select:open::picker(select) {
  opacity: 1;
}

@starting-style {
  .c-select:open::picker(select) {
    opacity: 0;
  }
}
```

`display` は非表示の `none` から表示へ、`overlay` はトップレイヤーへの昇格を表します。両方をアニメーション対象にすると、閉じるときのフェードが終わるまでリストが残ります。

## リストの位置

リストは、閉じたボタンをアンカーとして自動で位置づけられます。`anchor-name` の指定は不要です。デモでは `anchor()` で位置を指定しています。

```css [CSS]
.c-select::picker(select) {
  top: calc(anchor(bottom) + 1px);
  left: anchor(10%);
}
```

この指定では、リストの上端がボタンの下端から 1px 下、左端がボタンの左端から幅の 10% の位置に揃います。画面端に近いときは、はみ出さないようブラウザが位置を調整します。幅や高さによっては調整しきれないので、ビューポートが狭いときは最大高さを変えて、リストが画面外に出ないかを確認します。

## 未対応ブラウザでの表示

対応状況は冒頭の表示のとおりです。未対応ブラウザでは `appearance: base-select` が無視され、従来の `<select>` として動きます。フォームの送信やキーボード操作はそのまま使えます。

カスタマイズ後の見た目にだけ必要な装飾は、`@supports` の中に置きます。

```css [CSS]
@supports (appearance: base-select) {
  .c-select::picker(select) {
    border-radius: 8px;
  }
}
```

## 使うときの注意

Android の Chrome でも `appearance: base-select` は有効です。有効にすると、OSの選択UIではなくページ内のリストが開きます。OSのリストの方が指で操作しやすいことがあるので、実装する際は、実機で項目の大きさ、スクロール、キーボードに隠れないかを確認しましょう。

カスタマイズを有効にしたリストは、レイアウトによっては画面の上下にはみ出します。最大高さ、余白、画面幅に応じた段組みを、デスクトップとモバイルの両方で確認してください。

## 参考サイト

- [HTML/CSSで装飾可能に！ select・optionタグの新しいカスタマイズ方法 - ICS MEDIA](https://ics.media/entry/250307/)
- [カスタマイズ可能な select 要素 - MDN](https://developer.mozilla.org/ja/docs/Learn_web_development/Extensions/Forms/Customizable_select)
- [CSS property: appearance: base-select - Can I use](https://caniuse.com/mdn-css_properties_appearance_base-select)

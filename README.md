# gakushu-privacy

学習アプリ（gakushu 製品ライン）のプライバシーポリシーを GitHub Pages で公開するためのリポジトリ。

- 公開先: https://lushunm.github.io/gakushu-privacy/
- 本文の原本は、非公開のリポジトリ `lushunm/gakushu` にある。
  **原本を変更したらここにも反映すること**（アプリ内表示と公開ページで内容がずれないようにする）。

## 反映のしかた

**手でコピーしないこと。** 原本側にスクリプトがあるので、その出力で置きかえる。

```
# lushunm/gakushu の中で
node scripts/make-privacy-public.mjs     # docs/privacy-public/ を作りなおす
```

`docs/privacy-public/` の中身（入口ページ・この README・各アプリ）を、このリポジトリの中身として置きかえる。
公開版は、アプリ内専用の「← アプリにもどる」リンクだけを外した同一内容になる。

```
# このリポジトリの中で
git rm -r -q .                 # いまの中身を消す（.git は残る）
# docs/privacy-public/ の中身を、ここへ写す
git add -A
git status --no-renames        # 足す・消す・変わるものを見てから、コミットする
```

上書きで写すだけだと、無くしたページが残る。

## 収録しているアプリ

| アプリ | ページ |
|---|---|
| しゃかいクエスト！（社会科） | [social-studies/privacy.html](social-studies/privacy.html) |
| りかクエスト！（理科） | [rika/privacy.html](rika/privacy.html) |
| さんすうクエスト！（算数） | [sansu/privacy.html](sansu/privacy.html) |
| かんじクエスト！10級（漢字） | [kanji10/privacy.html](kanji10/privacy.html) |
| えいごクエスト！5級 | [eigo5/privacy.html](eigo5/privacy.html) |
| えいごクエスト！4級 | [eigo4/privacy.html](eigo4/privacy.html) |
| えいごクエスト！3級 | [eigo3/privacy.html](eigo3/privacy.html) |
| えいごクエスト！準2級 | [eigopre2/privacy.html](eigopre2/privacy.html) |
| えいごクエスト！2級 | [eigo2/privacy.html](eigo2/privacy.html) |
| えいごクエスト！準1級 | [eigopre1/privacy.html](eigopre1/privacy.html) |
| えいごクエスト！1級 | [eigo1/privacy.html](eigo1/privacy.html) |

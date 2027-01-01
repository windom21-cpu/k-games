# K-games

ブラウザでサクッと遊べるミニゲーム集。インストール不要、すべて単一HTMLで自己完結。
2000年代の素朴なHTMLテーブル風のシンプルなトップページからアクセスできます。

**公開URL: <https://windom21-cpu.github.io/k-games/>**

![K-games QR](./qr.png)

---

## 収録ゲーム

| タイトル | ジャンル | 公開URL |
|---|---|---|
| **DTT-mini** | タワーディフェンス | <https://windom21-cpu.github.io/k-games/dtt/> |
| **ポピンズ** | ブロック崩し | <https://windom21-cpu.github.io/k-games/popins.html> |
| **的当て** | シューティング | <https://windom21-cpu.github.io/k-games/shoot/> |
| **けとるす** | 落ちものパズル | <https://windom21-cpu.github.io/k-games/ketorus/> |
| **カフェマージ** | 物理マージパズル | <https://windom21-cpu.github.io/k-games/cafe-merge/> |
| **しろくろ** | オセロ | <https://windom21-cpu.github.io/k-games/shirokuro/> |
| **サイコロ大戦争** | 陣地取り | <https://windom21-cpu.github.io/k-games/saikoro-wars/> |
| **メジェドを救え!** | 誘導パズル | <https://windom21-cpu.github.io/k-games/Lemmings/> |
| **ゆうとの花だん** | 育成・タイミング | <https://windom21-cpu.github.io/k-games/yuto-garden/> |
| **スターマイマイ** | 育成レースシミュレーション | <https://windom21-cpu.github.io/k-games/star-maimai/> |
| **ちりクイズ** | 4択クイズ(地理) | <https://windom21-cpu.github.io/k-games/chiri-quiz/> |

DTT-mini は PC版/タブレット版の選択ページが入口になっています(自動判定で「★おすすめ」マーク付き)。

---

## 構成

```
k-games/
├─ index.html        ← トップページ
├─ qr.png            ← サイト全体のQRコード
├─ dtt/              ← DTT-mini(PC版・タブレット版・ガイド)
├─ popins.html       ← ポピンズ
├─ shoot/            ← 的当て
├─ ketorus/          ← けとるす
├─ cafe-merge/       ← カフェマージ
├─ shirokuro/        ← しろくろ
├─ saikoro-wars/     ← サイコロ大戦争
├─ Lemmings/         ← メジェドを救え!
├─ yuto-garden/      ← ゆうとの花だん
├─ star-maimai/      ← スターマイマイ
├─ chiri-quiz/       ← ちりクイズ
├─ _template/        ← 新作ゲーム追加用のひな形
└─ 引き継ぎ書-*.md   ← サイト全体・各ゲームの仕様メモ
```

すべて静的HTML/CSS/JSのみで動作。ビルド工程なし。
編集 → `git push` で GitHub Pages に1〜2分で反映されます。

---

## 開発

詳細な仕様・運用ルールは [`引き継ぎ書-k-games.md`](./引き継ぎ書-k-games.md) を参照。
各ゲームの個別仕様は `引き継ぎ書-<game>.md` に分かれています。

---

## ライセンス・クレジット

個人趣味のミニゲーム集です。
DTT-mini は 2007 年の Flash ゲーム *Desktop Tower Defense* を参考にした復刻版、
ポピンズはセガのメダリンクシリーズ「マジカルポピンズ」を参考にしたオマージュです。
ちりクイズの都道府県の輪郭は [Natural Earth](https://www.naturalearthdata.com/)(パブリックドメイン)の地図データから作成しています。
ちりクイズの国旗画像(`chiri-quiz/flags/`)は [hampusborgos/country-flags](https://github.com/hampusborgos/country-flags) のもので、元は Wikimedia Commons の画像です。

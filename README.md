# sunosu-privacy

Sunosu（Android の日記アプリ）のプライバシーポリシーを、GitHub Pages で出すための1枚の HTML。

- 中身：`index.html` だけ（CSS は中に書く。外部の読み込み・計測・広告・Web フォント・JS なし）
- URL の予定：https://joshtar.github.io/sunosu-privacy/（2026-12-21 公開）
- アプリの中のリンク（sunosu の `src/ui/policy.ts` の `POLICY_URL`）と、Play Console に入れる URL を、この URL にそろえる

## 直すとき

正本は company の `20_businesses/apps/sunosu/privacy-policy-draft.md`。先にそちらを直し、その本文をこの `index.html` に写す。この HTML だけを直さない。

## 確かめ

`preview-390.png`・`preview-1280.png`（幅 390 と 1280 の画面）は確かめ用で、コミットしない（`.gitignore`）。

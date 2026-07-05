# 建設システム研究所 · SNS 投稿画像アセット

Buffer API 経由での予約投稿時に参照する画像を格納しています。

## 内容

- `copy-01/` : Copy-01 人手不足編 (Day 11 = 2026-07-05 19:00)
- `copy-04/` : Copy-04 管理煩雑編 (Day 13 = 2026-07-07 19:00)
- `copy-06/` : Copy-06 システム失敗編 (Day 15 = 2026-07-09 19:00)

各コピーは 5 枚のカルーセル画像で構成:
- `slide-01-cover.png` : カバー (フック)
- `slide-02-breakdown.png` : 現状の分解
- `slide-03-structure.png` : 構造化
- `slide-04-solution.png` : 解決策
- `slide-05-cta.png` : 誘導

## 用途

このリポジトリは Buffer GraphQL API の `assets` フィールドで画像 URL 参照するためのホスティング先です。
Buffer API はメディアアップロードが URL のみ対応のため、事前に公開 URL 上にホストする必要があります。

## URL 形式

```
https://raw.githubusercontent.com/websapo2024-max/kensetsu-system-sns-assets/main/{copy-id}/{slide-name}.png
```

例:
```
https://raw.githubusercontent.com/websapo2024-max/kensetsu-system-sns-assets/main/copy-01/slide-01-cover.png
```

## 運営

**建設システム研究所** (Kensetsu System Lab)
- Media: https://kensetsu-system.com

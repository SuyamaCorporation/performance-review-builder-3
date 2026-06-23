# 814 業績評価 レビュー テンプレ

カテゴリ: K-productivity

## 概要

業績評価の self-review を構造化するテンプレビルダーです。KPI目標vs実績の可視化、5段階総合評価、フリーコメントを一画面で管理し、PDF印刷も対応します。

## 機能

- KPI設定（名称・目標値・達成値・単位）
- 目標 vs 実績 達成率グラフ（CSS bars・色分け）
- 5段階総合評価ボタン
- フリーコメント3項目（成果・課題・次期目標）
- 四半期 / 年次 モード切替
- PDF印刷（window.print()）
- 過去4件のレビュー localStorage 保存・復元

## 使い方

1. 評価期間・氏名を入力
2. KPI を追加して目標値・達成値を入力
3. 総合評価ボタンをクリック
4. コメントを記入して「保存」
5. 「印刷/PDF」で PDF出力

## 技術仕様

- 静的SPA / 単一 index.html
- Tailwind CSS CDN
- localStorage キー: `app-factory-performance-review-builder-v1`
- 外部API・外部フォントなし

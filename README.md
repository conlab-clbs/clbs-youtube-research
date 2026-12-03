# clbs-youtube-research

YouTubeチャンネルの**異常値（バズ動画）をリサーチ・モデリングし、バズの方程式を言語化する** [Claude Code](https://claude.com/claude-code) スキルです。

「企画を出す」のではなく「**企画を出すための材料を揃える**」前段スキル。出力した `04_research_summary.yaml` を、台本スキル **[clbs-youtube-script-pro](https://github.com/conlab-clbs/clbs-youtube-script-pro)** や `clbs-sns` に渡すと、企画立案の精度が上がります。

---

## 特徴

- **第三者集計サイトのフォールバック取得** — YouTubeの直接Fetchは失敗しがちなので、yutura / noxinfluencer / digitalcreators / tuber-ch を複数照合して数値を確定。捏造せず、取れない値は `[要確認]` 明示。
- **異常値モデリング（心臓部）** — 人気動画TOPを4軸（タイトルテンプレ／フォーマット型／ポジショニング／サムネ要素）で分解し、**バズの方程式を1〜3行で言語化**。
- **継承 vs 破壊の切り分け** — 真似すべきテンプレと、飽和して壊すべきマンネリを分離。
- **競合ベンチマーク** — 3〜5社と比較し、対象がまだやっていない切り口（gap_opportunities）を抽出。
- **後段スキルへの引き渡し** — `04_research_summary.yaml` に戦略推奨まで構造化して出力。

## 出力ファイル（`research/` 配下）

| ファイル | 内容 |
|---|---|
| `01_channel_diagnosis.md` | 対象チャンネルの現状診断 |
| `02_viral_modeling.md` | 異常値のテンプレ・バズ方程式 |
| `03_competitor_benchmark.md` | 競合ベンチマークと差分 |
| `04_research_summary.yaml` | 後続スキルへの統合サマリ（単一定義源） |

## 動作環境（最初に1回だけ入れるもの）

`git clone` でスキルを入れただけでは、下のソフトは入りません。Claude Code に「clbs-youtube-research に必要なソフトを確認して、無いものは入れて」と頼めば、確認から導入まで進めます。

| ソフト | 必須 | 用途 | 入れ方の例 |
|---|---|---|---|
| Python 3.9 以上 | 必須 | `_tools/ingest.py` を動かす | Mac: `brew install python` ／ Windows: `winget install Python.Python.3.12` |
| yt-dlp | 必須 | 字幕・コメント・サムネ・再生数の取得（APIキー不要） | Mac: `brew install yt-dlp` ／ Windows: `winget install yt-dlp.yt-dlp` ／ 共通: `pip install -U yt-dlp` |
| ffmpeg | 任意 | 字幕の無い動画の文字起こし補完 | Mac: `brew install ffmpeg` ／ Windows: `winget install Gyan.FFmpeg` |
| faster-whisper | 任意 | 同上 | `pip install faster-whisper` |

yt-dlp は YouTube 側の変更で動かなくなることがあります。取得に失敗したら、まず `yt-dlp -U`（または `pip install -U yt-dlp`）で最新にしてください。

## 使い方

Claude Code でこのスキルを入れた状態で「YouTubeリサーチして」「このチャンネル分析して」「競合リサーチ」などと話しかけると起動します。

1. **ヒアリング**（最小限）— 対象チャンネルURL／目的／競合（任意）
2. **STEP1** 現状診断（登録者・累計再生・ポジショニング・勢い）
3. **STEP2** 異常値モデリング（人気動画TOP→4軸分解→バズ方程式）
4. **STEP3** 競合ベンチマーク（差分＝gap_opportunities抽出）
5. **STEP4** 統合サマリ `04_research_summary.yaml` 出力

## パイプライン上の位置づけ

```
clbs-youtube-research（リサーチ）
   ↓ 04_research_summary.yaml
clbs-youtube-script-pro（企画考案＋台本）or clbs-sns（多媒体展開）
   ↓
clbs-youtube-edit（編集）→ 完成動画
```

## バージョン確認

- **手元のバージョン**: `SKILL.md` 冒頭（YAML frontmatter）の `version:` を見る。変更履歴は [CHANGELOG.md](CHANGELOG.md)。
- **AIに確認させる場合**: 「clbs-youtube-research が最新か確認して」と頼む。AIは次を行う。
  1. `https://raw.githubusercontent.com/conlab-clbs/clbs-youtube-research/main/SKILL.md` を取得し、`version:` を読む。
  2. 手元の `~/.claude/skills/clbs-youtube-research/SKILL.md` の `version:` と比べる。
  3. 手元のほうが古ければ `git -C ~/.claude/skills/clbs-youtube-research pull` で更新する。

## ライセンス

[MIT](LICENSE)

## 関連

- 企画考案＋台本（後段）: [clbs-youtube-script-pro](https://github.com/conlab-clbs/clbs-youtube-script-pro)
- 編集（最終段）: [clbs-youtube-edit](https://github.com/conlab-clbs/clbs-youtube-edit)

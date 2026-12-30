# sdsforge

**SDS文書を厚生労働省SDSデータ交換フォーマットJSONへ変換し、スキーマ検証・GHS/CAS検証・コーパス規模品質評価まで行う Python-first / Rust-powered ツールキット。**

[English](README.md) | [中文](README_zh.md)

> **Chemilva:** 変換・検証・生成・出力の主な機能は [Chemilva](https://github.com/kent-tokyo/chemilva/blob/master/docs/chemilva/sdsforge.md)（`chemilva mhlw`）でも使えます（[chemilva.com](https://chemilva.com/ja/)）。デスクトップ GUI と REST サーバーは移植しておらず、引き続き sdsforge にあります。

---

## インストール

```bash
pip install sdsforge                   # Python バインディング
pip install "sdsforge[analysis]"       # + causasv 品質分析
cargo install sdsforge                 # CLI / GUI バイナリ
```

---

## クイックスタート — Python

```python
import sdsforge

# テキスト抽出のみ（LLM不使用）
text = sdsforge.extract_text("sample.pdf")

# URL から直接変換
data, report = sdsforge.to_json_url_with_report(
    "https://example.com/sds.pdf", lang="ja",
)

# SDS文書 → 厚労省標準JSON
data, report = sdsforge.to_json_with_report(
    "sample.pdf",
    lang="ja",
    strict_mhlw=True,
)

# 構造化 findings を取得
findings = sdsforge.validate(data, strict_mhlw=True)

print(f"抽出セクション数: {len(report['populated_sections'])}")
print(f"検知件数: {len(findings)} (HIGH: {sum(1 for f in findings if f['level']=='HIGH')})")

# MHLW JSON を保存
sdsforge.write_json(data, "output.json")
```

コーパス規模評価（人手レビュー不要）:

```python
from sdsforge.eval import eval_corpus

df = eval_corpus(
    input_dir="data/sds_raw",
    output_dir="runs/eval_001",
    jobs=8,
)
print(df[["filename", "overall_score", "grade", "high_count"]].head(20))
```

---

## サンプル

厚労省公式サンプル SDS（塩化アリル）:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
python examples/mhlw_allyl_chloride/convert.py
```

`expected.json`・`expected_report.json`・出典表記 → [`examples/mhlw_allyl_chloride/`](examples/mhlw_allyl_chloride/)

---

## 生成

製品の配合（組成＋任意の物性測定エビデンス）からSDSドラフトを作成します。
デフォルトはオフラインで、`--enrich` を指定しない限りネットワークアクセス
は発生しません。

```bash
sdsforge generate \
  --input examples/generate/example_cleaner.yaml \
  --output-dir generated
```

`generated/` に3つのファイルを書き出します。

- `official_sds.json` — MHLW形式のSDSドラフト本体
- `generation_report.json` — findings・未解決項目・根拠(provenance)・リリースステータス（機械可読）
- `review_report.md` — 同内容を人間可読なMarkdownでまとめたもの

出力は常にドラフトです。`generate` がSDSを承認済みとしてマークすること
はありません。`Blocked` は、必要なエビデンスまたは人によるレビューがまだ
不足していることを意味します — 何が必要かは `review_report.md` を参照
してください。混合物の物性（引火点・沸点など）は、供給された物性測定
エビデンスからのみ得られ、成分値から推定されることはありません。

`other_names`・`measured_properties`（およびその中の各物性項目）・
`evidence` のような空でよい任意項目は、入力ファイルから省略できます —
キーの省略は空の値を指定した場合と同じ意味になります。製品名・サプラ
イヤー・成分・濃度・単位・参照先エビデンスのメタデータは引き続き必須
であり、未知のキーは拒否されるため、入力ファイルの誤字（例:
`concentation:`）は黙って無視されずパースエラーになります。正確な規則
は [`examples/generate/README.md`](examples/generate/README.md) を参照
してください。

```bash
# PubChemでCAS番号を解決し、構造を正規化します。
# 送信されるのはCAS番号のみです — 製品名・濃度・サプライヤー情報・
# エビデンスデータは一切送信されません。
sdsforge generate --input product.yaml --output-dir generated --enrich

# ドラフトがBlockedの場合は非ゼロで終了します（成果物はいずれにせよ書き出されます）
sdsforge generate --input product.yaml --output-dir generated --strict
```

---

## アシスト（実験的機能, v1）

サプライヤーSDSからSection 4（応急措置）の候補値を提案します。人間がレ
ビューするためのもので、`official_sds.json`・生成成果物・その他のオー
サリング入力ファイルへは一切書き込みません。すべての提案はconfidence
Medium上限で、`assist` が抽出済みソーステキスト中に実際に存在すること
を確認した逐語引用に裏付けられている必要があります — 検証に失敗した候
補は警告付きで除外され、黙って残されることはありません。

```bash
sdsforge assist \
  --source supplier-sds.pdf \
  --source-kind supplier-sds \
  --section 4 \
  --output assist_proposals.json \
  --provider anthropic \
  --model claude-sonnet-4-6
```

`assist_proposals.json` という1ファイルを書き出します。内容は、ソース
文書のevidence level（常に `supplier_sds` — LLMは値の所在を特定するだ
けで、ソース文書がどの種類のエビデンスであるかを変えるわけではありま
せん）、実行時のモデル/プロンプトのメタデータ、そして採用された各提案
（逐語引用と決定論的ID付き。`source_page` は常に `null` です — テキス
ト抽出にはページ境界がなく、モデルが主張するページ番号を検証できない
ためです）。v1は `--source` 文書を1つのみ、`--section 4` のみをサポー
トし、レビュー・適用・承認のワークフローはまだありません — 採用した提
案をオーサリング入力へ反映するのは現状手動です。

実在する公開supplier SDS文書3件（日本語・英語・レイアウトが複雑な英語）
で検証済みです（precision 93%、recall 100%）— 詳細は
[`docs/experiments/assist_v1_section4_pilot.md`](docs/experiments/assist_v1_section4_pilot.md)
を参照してください。**既知の制限:** ある一文が複数のばく露経路の境界に
あり、かつ別のSection 4 pathの定義にも独立して当てはまる場合、両方の
pathへ重複して提案されることがあります — それぞれの内容・引用は正しい
ものの、冗長です。v1では自動修正されず、人によるレビューで同じ指示が2
回提案されているのを見る可能性があります。

---

## なぜ sdsforge か

- **MHLW ネイティブ**: 厚生労働省 SDS データ交換フォーマット v1.0への直接変換に対応。項目定義書から生成したRust型へのデシリアライズと、ルールベースの適合性検証を実行。
- **根拠付き抽出**: LLM が SDS 自由記述文を約200の深いネストフィールドへマッピング。フィールド単位の原文照合によりハルシネーションを検出。
- **コーパス規模品質評価**: `eval_corpus` は数百件の SDS を処理し、ルール別失敗件数・セクションスコア・`causasv_features.csv` を出力。人手レビュー不要。
- **ロックインなし**: Anthropic Claude・OpenAI GPT・Google Gemini・Mistral・Groq・Cohere・任意の OpenAI 互換ローカルエンドポイントに対応。
- **Rust コア**: 抽出・スキーマ検証・GHS/CAS チェック・DOCX/HTML 生成はネイティブコードで実行。Python バインディングは薄いラッパー。

---

## MHLW 準拠

令和7年3月31日公開の厚労省 SDS データ交換フォーマット v1.0 に準拠します。

| ルール | 動作 |
|---|---|
| フォーマット適合性検証 | 項目定義書から生成したRust型へデシリアライズし、ルールベースの検証（`validate_typed`）を実行 |
| 空フィールド除去 | §3.3 準拠で `""`・`null`・`[]`・`{}` を除去 |
| AdditionalInfo | 公式スキーマ外の情報は `AdditionalInfo.FullText` に格納 |
| `--strict-mhlw` | HIGH/CRIT が存在する場合は終了コード1（CLI）または `ValueError`（Python） |
| CRIT/HIGH/MED findings | ルールID・重大度・パス・メッセージを含む構造化レポート |

**検証ルール例:** GHS H/P コード妥当性（GHS Rev.10）、CAS フォーマット＋チェックデジット、Section 2 GHS 整合性（H コード ↔ 絵表示 ↔ 注意喚起語）、Section 3 成分行対応（名前/CAS/濃度）、UN 番号完全性、濃度範囲チェック、コード重複検出など。

品質ベースライン（30件ランダムサンプル、seed=42）:
> CRIT=0 · 平均スコア 89.6 · 主要課題: `S2-HAZARD-NO-PICTOGRAM`・`S15-ZHCN-NO-GB`・`S14-NO-SHIPPING-NAME`

全ルール詳細 → [docs/quality-check_ja.md](docs/quality-check_ja.md)

---

## コーパス評価

人手レビューなしで実行:

```python
from sdsforge.eval import eval_corpus

df = eval_corpus("data/sds_raw", "runs/eval_001", jobs=8)
```

ファイルごとの出力:

| ファイル | 内容 |
|---|---|
| `generated/<stem>.json` | MHLW 標準 JSON |
| `reports/<stem>.json` | ConversionReport（言語・セクション・警告） |
| `findings/<stem>.json` | 構造化 validation findings |
| `summary.csv` | ファイルごとのスコア・グレード |
| `failures_by_rule.csv` | ルール別失敗件数・影響ファイル数 |

[causasv](https://github.com/kent-tokyo/causasv) で失敗要因を因果分析:

```python
from sdsforge.causasv_bridge import print_ranking
print_ranking("runs/eval_001/causasv_features.csv")
```

---

## CLI

```bash
# PDF/DOCX/XLSX/HTML/URL → MHLW JSON
sdsforge to-json --input input.pdf --output output.json --lang ja

# 補正パス＋PubChem照合付き
sdsforge to-json --input input.pdf --output output.json --correct --enrich

# MHLW JSON → Word / HTML / PDF
sdsforge render --input output.json --to docx --output result.docx --lang ja
sdsforge render --input output.json --to html --output result.html --lang ja
sdsforge render --input output.json --to pdf  --output result.pdf  --lang ja

# strict MHLW モードで検証
sdsforge validate --input output.json --strict-mhlw

# バッチ処理（ディレクトリ単位）
sdsforge to-json --input-dir data/ --output-dir out/ --jobs 8

# コーパス評価
sdsforge eval-corpus --input-dir data/sds_raw --output-dir runs/eval_001 --jobs 8
```

CLI 詳細リファレンス → [sdsforge/README_ja.md](./sdsforge/README_ja.md)

---

## REST API

```bash
# サーバー起動（デフォルト: 127.0.0.1:3000）
SDS_SERVER_TOKEN=secret sdsforge-server

# PDF を変換
curl -X POST http://localhost:3000/api/to-json \
  -H "Authorization: Bearer secret" \
  -F "file=@input.pdf"
```

エンドポイント: `POST /api/to-json` · `POST /api/to-docx` · `POST /api/to-html` · `POST /api/validate` · `GET /api/health`

---

## GUI

引数なしで起動するとグラフィカルインターフェースが開きます:

```bash
sdsforge
```

5タブ構成: **変換** · **文書レンダリング** · **検証** · **テキスト抽出** · **設定**

デスクトップアプリ: [macOS](https://github.com/kent-tokyo/sdsforge/releases/latest/download/sdsforge-macos.zip) · [Windows](https://github.com/kent-tokyo/sdsforge/releases/latest/download/sdsforge-windows-portable.zip) · `brew install --cask sdsforge`

---

## 対応入力・言語・バックエンド

**入力形式:** PDF（テキスト・CID/Shift-JIS フォント・スキャン）· DOCX · XLSX · TXT · HTML · URL

**ソース言語:** `ja`（JIS Z 7253）· `en`（GHS/OSHA HazCom）· `zh-cn`（GB/T 16483）· `zh-tw`（CNS 15030）

**LLM バックエンド:** Anthropic Claude · OpenAI GPT · Google Gemini · Mistral · Groq · Cohere · ローカル（OpenAI 互換エンドポイント）

---

## 開発者向け

**Rust ライブラリ:**

```toml
[dependencies]
sdsforge-core = "0.6"
```

Rust API 詳細 → [sdsforge_core/README_ja.md](./sdsforge_core/README_ja.md)

**クレート:** [`sdsforge`](https://crates.io/crates/sdsforge) · [`sdsforge-core`](https://crates.io/crates/sdsforge-core)

**Python パッケージ:** [`sdsforge`](https://pypi.org/project/sdsforge/) — `pip install sdsforge`

---

## セキュリティ・プライバシー

- **クラウド LLM の注意事項**: クラウド LLM バックエンドを使用する場合、SDS 文書のテキストが API プロバイダーに送信されます。機密情報・営業秘密を含む SDS をクラウド API に送信しないでください。
- **ローカル運用**: `--backend local` と任意の OpenAI 互換エンドポイント（Ollama・LM Studio 等）を使用することで完全オフライン運用が可能です。データは機器外に出ません。
- **raw SDS コーパス**: `corpus/raw/` · `data/sds_raw/` を `.gitignore` に追加してください。`corpus/manifest.jsonl`（URL と sha256 ハッシュのみ）のみコミットしてください。
- **REST サーバー**: タイミング攻撃対策済み Bearer token 認証、IPv6 フルカバレッジの SSRF 対策、リダイレクト無効化 HTTP クライアント、50 MB アップロード上限。

---

## 競合製品との比較

→ [docs/comparison.md](docs/comparison.md)

---

## 参考リンク

- [厚生労働省 — SDS情報交換のための標準的フォーマット等の公開について](https://www.mhlw.go.jp/stf/newpage_56484.html)
- [SDSデータ交換フォーマット データ利用マニュアル（PDF）](https://www.mhlw.go.jp/content/11305000/001467068.pdf)
- [JSON 品質チェック詳細マニュアル — 53 チェック項目をセクション別に解説](docs/quality-check_ja.md) ([English](docs/quality-check.md) / [中文](docs/quality-check_zh.md))
- [CHANGELOG](CHANGELOG.md)

---

## ライセンス

MIT または Apache-2.0 — どちらかを選択。

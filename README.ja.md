# AI Voiceover Generator Skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

> 👉 こちらもどうぞ [AI Voice Cloning Skill](https://github.com/beatra-ai/ai-voice-cloning-skill)

声を選ぶか再利用し、台本を編集に使えるナレーションにし、長編や多言語の音声を計画し、再利用できるカスタムボイスを作成。Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw のどれからでもそのまま使えます。

> [!IMPORTANT]
> 生成には [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill) アカウントが必要で、クレジットを消費します。スキル自体のインストールは無料です。

| 項目 | 内容 |
| --- | --- |
| **できること** | 用途に合う声を選び、原稿から編集に使えるナレーションを作成。長編や多言語の読み上げ、カスタム音声の作成と再利用も一つの入口で進めます。 |
| **モデル** | MiniMax Voice Clone、ElevenLabs Voice Clone、MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4 |
| **動作要件** | Python 3.10 以上と、`SKILL.md` を読み込めるエージェント |
| **費用** | インストールは無料。新規 Beatra アカウントには有効期限なしの初期クレジット 600 が付与されます（カード登録不要）。自動更新なしの買い切り制：Starter $9.90（17,000 クレジット・30 日間）または有効期限なしの追加パック $5（7,500 クレジット）から。課金は、その生成を明示的に依頼したとき、または価格カードを承認したときのみ実行されます。 |
| **対応エージェント** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/cover.webp" width="800" alt="マイクと、サンプルの 3 つの声に対応する 3 色の波形を描いたナレーションスタジオのカバー。Beatra AI で生成。"></p>

*マイクと、サンプルの 3 つの声に対応する 3 色の波形を描いたナレーションスタジオのカバー。Beatra AI で生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`voiceover-narration-studio`](skills/voiceover-narration-studio) | [SKILL.md](skills/voiceover-narration-studio/SKILL.md) | 0.3.3 |

このリポジトリは [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/voiceover-narration-studio) から自動的に公開されています。問題の報告はそちらへお願いします。

このスキルは `ai-voiceover-generator` としても知られています（インストール名：`voiceover-narration-studio`）。

## インストール

Beatra のリモート MCP サーバーに直接接続する場合（標準 MCP OAuth によるブラウザサインイン、または SSH／コンテナ向けの[デバイス認証](https://docs.beatra.ai/ja/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp/voice
```

[`skills`](https://skills.sh) CLI を使う場合：

```bash
npx skills add beatra-ai/ai-voiceover-generator-skill
```

Claude Code プラグインとして：

```bash
claude plugin marketplace add beatra-ai/ai-voiceover-generator-skill
claude plugin install voiceover-narration-studio@ai-voiceover-generator-skill
```

Codex プラグインとして：

```bash
codex plugin marketplace add beatra-ai/ai-voiceover-generator-skill
codex plugin add voiceover-narration-studio@ai-voiceover-generator-skill
```

GitHub Copilot CLI プラグインとして：

```bash
copilot plugin marketplace add beatra-ai/ai-voiceover-generator-skill
copilot plugin install voiceover-narration-studio@ai-voiceover-generator-skill
```

Gemini CLI 拡張機能として：

```bash
gemini extensions install https://github.com/beatra-ai/ai-voiceover-generator-skill
```

Antigravity CLI プラグインとして：

```bash
agy plugin install https://github.com/beatra-ai/ai-voiceover-generator-skill
```

GitHub CLI を使う場合：

```bash
gh skill install beatra-ai/ai-voiceover-generator-skill voiceover-narration-studio
```

または、このリポジトリをクローンして `skills/voiceover-narration-studio` を次の場所にコピーします：Claude Code は `~/.claude/skills/`、Cursor は `~/.cursor/skills/`、Codex は `~/.agents/skills/`、Windsurf は `~/.codeium/windsurf/skills/`、Cline は `~/.cline/skills/`、OpenClaw は `~/.openclaw/skills/`。

または、次の文をエージェントに貼り付けてください：

```text
https://github.com/beatra-ai/ai-voiceover-generator-skill から voiceover-narration-studio スキル（フォルダ skills/voiceover-narration-studio）をインストールし、その SKILL.md に従って私の Beatra アカウントに接続してください。
```

クリーン環境で動作確認済み：Antigravity CLI (2026-11-09)。

## 作例

<p align="center"><img src="assets/cover.webp" width="800" alt="マイクと、サンプルの 3 つの声に対応する 3 色の波形を描いたナレーションスタジオのカバー。Beatra AI で生成。"></p>

[▶ 試聴する（MP3）](assets/sample.mp3)

*3 つのプリセットボイスによる短い読み上げ 3 本。順に、落ち着いた製品説明、明るいショート動画広告、ドキュメンタリーの一文。合計 41 秒。Beatra AI で生成。*

エージェントへの依頼例：

```text
落ち着いたドキュメンタリー向きの声を選び、./chapters/ 内の全チャプター原稿を事前検証してタイムスタンプ付き .srt 字幕とともに順番に読み上げ、必要なら有料の -14 LUFS ラウドネス正規化も見積もって。
```

プロンプト：

```text
Meet Tidewell, a desk lamp that follows your day. In the morning, it glows cool and bright for focus. After sunset, it turns warmer, so your eyes can rest.

Okay, stop scrolling! Crunchlane spicy mango chips are here: sweet, hot, and seriously crunchy. Grab a bag this Saturday, and tell us how fast it disappeared!

High in the northern mountains, the first snow falls without a sound. A red fox stops and listens. Something small is moving beneath the snow. She waits. Then she leaps.
```

## 入力と出力

| | 種類 | 形式 | 仕様 |
| --- | --- | --- | --- |
| **入力** | テキスト：整えた原稿、言語、希望のボイス | — | — |
| **入力** | 音声：ブランドボイスを作るためのクリアなサンプル（任意） | MP3、WAV | 10〜300 秒／1 ファイル最大 20 MB |
| **出力** | 音声：編集に使えるナレーション（長編は章ごと、多言語は言語ごと） | MP3、WAV、FLAC、OPUS | — |

## 技術仕様と出力上限

2026-12-09 時点。最新の一覧：https://docs.beatra.ai/ja/docs/models

- **アップロード** — 1 ファイルあたり最大 100 MB。下記の各モデルの入力制限も適用されます
- **ボイスクローン** — 2 モデル（MiniMax Voice Clone、ElevenLabs Voice Clone）／サンプル 10〜300 秒、最大 20 MB／本人の同意確認が必要
- **音声合成** — 6 モデル（MiniMax Speech 2.8 HD、MiniMax Speech 2.8 Turbo、Doubao Seed TTS 3.0、Doubao Seed TTS 2.0、ElevenLabs v4 Turbo、ElevenLabs v4）／FLAC、MP3、OPUS、PCM、WAV／101 言語／サンプルレート 8、16、22.05、24、32、44.1 kHz／1 リクエストあたり最大 10000 文字
  - 言語（ISO 639 コード）：zh, yue, en, es, fr, ru, de, pt, ar, it, ja, ko, id, vi, tr, nl, uk, th, pl, ro, el, cs, fi, hi, bg, da, he, ms, fa, sk, sv, hr, fil, hu, no, sl, ca, nn, ta, af, am, as, ast, az, be, bn, bs, ceb, ckb, cy, et, fuv, gl, gu, ha, hy, ig, is, jv, ka, kam, kea, kk, km, kn, ky, lb, lg, ln, lo, lt, luo, lv, mi, mk, ml, mn, mr, mt, my, ne, nso, ny, oc, ory, pa, ps, sd, sn, sq, sr, sw, te, tg, umb, ur, uz, wo, xh, yo, zu

## 複数チャプター連続ナレーション・字幕・/v1 API 自動化

- **複数チャプター／多言語バッチ生成**：クレジット消費なしの事前検証で文字数・推定尺・リアルタイム見積もりを確認してから、チャプター順や言語別に前後文脈を保って連続生成できます。
- **タイムスタンプ付き字幕を追加料金なしで同梱**：音声合成には位置合わせ済みの `JSON`・`SRT`・`VTT` 字幕が追加クレジットなしで含まれます。
- **任意の `-14 LUFS` ラウドネス正規化（有料）**：配信基準へのラウドネス調整が必要な場合は、別ステップの有料仕上げとして実行できます。
- **`/v1` REST API でパイプライン化**：エージェントで声と設定を固めた後は、[Beatra `/v1` REST API](https://docs.beatra.ai/ja/docs/api-reference?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill) から同じ `voice_id` とクレジット残高で自動化できます。

## 得られるもの

- **目的に合う進め方を選ぶ** — 短い読み上げ、長編、多言語の原稿、再利用できるカスタム音声をわかりやすく選べます。
- **選んだ声を使い続ける** — 言語と用途に合う候補だけを比較し、継続するコンテンツでは同じ選択を保ちます。
- **長編音声をわかりやすく整理** — 章、教材、言語、継続する用途ごとに音声を整理し、納品された各項目を見つけやすく、編集しやすくします。

## 活用シーン

- **動画ナレーション** — 原稿から、視聴者に合う声とテンポで編集に使える一つの読み上げ音声を作ります。
- **オーディオブック・教材ナレーション** — 代表的な一節を先に聞き、選んだ声で章や教材の順番を保ちます。
- **多言語の読み上げ音声** — 用意済みの各言語原稿に合う声を選び、言語と章ごとに分けて仕上げます。
- **再利用できるカスタム音声** — 一人が話すクリアなサンプルから名前付きの声を作り、今後の原稿にも選べます。

## よくある質問

### どのような音声を作れますか？

一つの動画ナレーション、順番のあるオーディオブックや教材、多言語原稿による読み上げ、再利用できるカスタムボイスを作れます。

### どの言語に対応していますか？

40言語です。中国語（標準語）や広東語も含み、それぞれの言語に対応したボイスで読み上げます。

### 自分の声を使えますか？

はい。1人が話すクリアなサンプルから名前付きのボイスを作り、後のナレーション、教材、お知らせ、継続するブランドコンテンツにも使えます。

### 長編や多言語の音声はどう渡されますか？

章・教材・言語・市場ごとに分けて渡します。

## 更新とセキュリティ

2026 年 10 月のリリース以降、このスキルに自動更新機能はありません。インストールしたファイルだけを実行し、
自動的に置き換えることはありません。更新はインストールに使ったツール（`npx skills update voiceover-narration-studio` または
`gh skill update voiceover-narration-studio`）で行ってください。詳細はスキル内の `references/updates-and-security.md` を参照してください。

## ライセンス

このリポジトリのスキルファイル（`SKILL.md`、リファレンス、スクリプト）とこの README は [MIT-0](LICENSE) で提供しています。商用を含め、自由に使用・改変・再配布でき、クレジット表記は不要です。

生成は Beatra のクラウドサービスで行われ、[Beatra 利用規約](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill)が適用されます。

## リンク

- スキルページ — https://beatra.ai/skills/voiceover-narration-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill
- ウェブサイト — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill
- ドキュメント — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-voiceover-generator-skill
- コンソール — https://console.beatra.ai
- AI エージェント向け — https://beatra.ai/llms.txt （インデックス）· https://beatra.ai/llms-full.txt （全スキルを 1 ファイルに）

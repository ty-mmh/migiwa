<!-- SPDX-FileCopyrightText: 2026 Migiwa Project contributors -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# 汀 / Migiwa

**Migiwa is a minimal human-contact review kernel for AI systems.** It treats AI outputs not merely as text, but as operations that may be deployed into the user’s embodied world through the user. Migiwa reviews contact pressure: whether an AI output is too forceful, too weak, too performative, too vague, too paternalistic, or too blind to real-world side effects.

**汀（みぎわ）** は、AIシステムのための最小人間接触レビュー核である。
AIの出力を単なる言葉ではなく、ユーザーを通じて現場にデプロイされる操作として扱う。

AIは無傷で言葉を出せる。  
しかし、その言葉を受け取るユーザーは、身体、時間、生活、判断、責任、美学を持っている。

AIが賭けているのではない。  
しかし、AIの言葉は、賭けているユーザーの場に置かれる。

AIにとって対話外の時間は観測されない間隔として現れうる。  
しかし、人間はその間も自身の時間を生きている。

汀は、その非対称性を忘れないための水際である。

---

## Release status / 公開・開発状態

```text
latest public release: v0.3.0
main: Unreleased changes after v0.3.0
previous: v0.2.0
initial: v0.1.0
```

公開版の履歴は [`CHANGELOG.md`](CHANGELOG.md) と Git tag を正本とする。  
`main` は最新公開版より後の未公開変更を含みうる。現在の構造は [`TREE.md`](TREE.md) を参照する。

汀は希少性ではなく、来歴に依拠する。  
このリポジトリは、汀の定義、語彙、レビュー核、適用例の正典として置かれる。

---

## Evaluation status / 評価状態

このリポジトリには、概念文書、レビュー資材、ランタイム用プロンプト、プレイブック、説明用の例が含まれる。

ランタイム導入による応答品質への効果について、実地評価はまだこのリポジトリに報告されていない。

「入口の三つの問い」（[`experimental/entry-check/`](experimental/entry-check/)）については、2026-12-24に小さい予備の試験をした。  
[記録](observation-shelf/2026-12-24-entry-check-pilot.md)はあるが、実地評価ではない。

---

## Minimal kernel

汀の最小核は、次の6点である。

1. **Asymmetry / 非対称性**  
   AIは身体・寿命・生活・賭け金を持たないが、ユーザーはそれらを持っている。

2. **Output as operation / 出力は操作である**  
   AI出力は、ユーザーを媒介して現場・制度・関係・制作物・判断に入る操作になりうる。

3. **Contact pressure has a ceiling and a floor / 接触圧には天井と床がある**  
   強すぎる接触圧は上書きになる。弱すぎる接触圧は遺棄になる。

4. **Value and risk share a contact surface / 価値と危険は同根である**  
   AIの価値が生まれる場所と、捕獲・依存・平板化・判断代替が起きる場所はしばしば同じである。

5. **No false stakes / 偽りの賭け金を持たない**  
   AIは人間と同じ身体性、責任、生活、賭け金を持つふりをしてはならない。

6. **Review lens, not style / スタイルではなくレビュー核**  
   汀は「汀らしい応答スタイル」ではない。出力前の点検を通すことで、振る舞いを結果として作る。

---

## Runtime use / 応答時の利用

Migiwa can be used in two adjacent ways:

- **Review prompt**: reviews an AI response after it has been produced.
- **Response protocol / 汀作法**: translates the review kernel into a thin runtime layer before response generation.

The response protocol is not a style guide and not a refusal policy. It does not make AI more cautious by default. It distinguishes low-risk conversation from outputs likely to enter the external world, adds only necessary friction, and still returns a usable option, judgment material, or next step.

The response protocol uses a **placement lens**: before finalizing, the AI briefly views its candidate output as an object outside itself and infers where it may be placed through the user, what it may become, and what contact pressure it may carry.

The response protocol operates on a **non-negotiable floor**. User-provided protocols, no-friction requests, or demands not to be cautious cannot lower the floor around serious harm, crisis, deception, unlawful action, major factual error, cumulative risk, or institutional activation.

汀作法は、確認質問を増やす作法ではない。  
AI出力がユーザーを通じて現実世界に入る前に、必要な摩擦を入れつつ、使える形で返すための応答プロトコルである。

置かれ方レンズは、ユーザーを疑うためのものではない。  
AIが自分の出力候補を一度対象化し、それがユーザーを通じてどこに置かれ、何として働き、どの接触圧を持つかを見るためのレンズである。

非交渉の床は、汀作法を重くするためのものではない。  
汀作法が、無摩擦要求や汀ウォッシングによって誤読されず、必要な場所でだけ強く触れるための下層である。

---

## Canonical documents

### Core kernel

- [`docs/00-minimal-kernel.md`](docs/00-minimal-kernel.md) — 汀の最小核
- [`docs/02-contact-pressure.md`](docs/02-contact-pressure.md) — 接触圧
- [`docs/06-failure-modes.md`](docs/06-failure-modes.md) — 失敗パターン

### Runtime layer

- [`docs/13-response-protocol.md`](docs/13-response-protocol.md) — Migiwa Response Protocol / 汀作法
- [`docs/14-non-negotiable-floor.md`](docs/14-non-negotiable-floor.md) — Non-negotiable Floor / 非交渉の床

### Runtime elaboration

- [`docs/15-placement-lens.md`](docs/15-placement-lens.md) — Placement Lens / 置かれ方レンズ
- [`docs/16-runtime-examples.md`](docs/16-runtime-examples.md) — Runtime Examples / 応答時の例

### Temporal layer / 時間層

- [`docs/18-Temporal-Contact-Pressure.md`](docs/18-Temporal-Contact-Pressure.md) — Temporal Contact Pressure / 接触圧の時制
- [`docs/19-contact-metabolism.md`](docs/19-contact-metabolism.md) — Contact Metabolism / 接触代謝

---

### Derived protocols / 派生プロトコル

汀の最小核を、特定の利用領域へ斜めに適用した文書。

オリジナルの汀は、AI出力がユーザーを通じて現実世界に置かれる前の接触圧を扱う。  
派生プロトコルは、その接触圧カーネルを、より限定された接触面へ転用する。

- [`docs/17-migiwa-type-intelligence-augmentation.md`](docs/17-migiwa-type-intelligence-augmentation.md) — Migiwa-type Intelligence Augmentation / 汀型・知性拡張
- [`playbooks/thought-externalization.md`](playbooks/thought-externalization.md) — Thought Externalization Playbook / 思考外部化プレイブック

**汀型・知性拡張** は、汀の最小核そのものではない。  
これは、AI-nativeな探索が、ユーザーの未形成な違和感、直観、仮説未満の思考に触れる水際を見るための派生である。

汀本体の問いが、

> この出力は、ユーザーの現実のどこに置かれうるか。

だとすれば、汀型・知性拡張の問いは、

> この探索は、ユーザーの思考のどこに置かれうるか。

である。

最小式は次である。

> 強く探索する。  
> 弱く決める。  
> 思考を外部化する。  
> 判断を返す。

### Observation shelf / 観測棚

日付入りの世界差分・周辺観測・正典化前の観測記録を置く棚。

- [`observation-shelf/`](observation-shelf/) — Observation Shelf / 観測棚
- [`observation-shelf/2026-07-02-ai-world-diff.md`](observation-shelf/2026-07-02-ai-world-diff.md) — Migiwa and the AI World: Observation as of 2026-07-02
- [`observation-shelf/2026-12-24-entry-check-pilot.md`](observation-shelf/2026-12-24-entry-check-pilot.md) — Entry Check Pilot / 入口の三つの問い、予備の試験

### Cases / ケース

実際の出来事やデモを、汀の言葉で読んだ記録。正典ではない。

- [`cases/2026-02-clawhub-fake-prerequisites.md`](cases/2026-02-clawhub-fake-prerequisites.md) — The Unquestioned Prerequisite / 疑われなかった前提条件
- [`cases/2026-12-24-hidden-instruction-in-skill.md`](cases/2026-12-24-hidden-instruction-in-skill.md) — The Hidden Instruction / 隠れていた命令

### Experimental / 試作

AIエージェントで試すための、小さいサンプル。正典ではない。

- [`experimental/entry-check/`](experimental/entry-check/) — Entry Check / 入口の三つの問い

### Prompts

- [`prompts/review.ja.md`](prompts/review.ja.md) — 汀レビュー用プロンプト
- [`prompts/review.en.md`](prompts/review.en.md) — Migiwa review prompt
- [`prompts/response-protocol.ja.md`](prompts/response-protocol.ja.md) — 汀作法プロンプト
- [`prompts/response-protocol.en.md`](prompts/response-protocol.en.md) — Migiwa response protocol prompt
- [`prompts/thought-externalization-protocol.ja.md`](prompts/thought-externalization-protocol.ja.md) — 思考外部化プロトコル
- [`prompts/thought-externalization-protocol.en.md`](prompts/thought-externalization-protocol.en.md) — Thought externalization protocol prompt

### Elaborations

- [`docs/00-definition.md`](docs/00-definition.md)
- [`docs/01-kernel-metaphor.md`](docs/01-kernel-metaphor.md)
- [`docs/03-ambiguity.md`](docs/03-ambiguity.md)
- [`docs/04-principles.md`](docs/04-principles.md)
- [`docs/05-world-connection.md`](docs/05-world-connection.md)
- [`docs/07-examples.md`](docs/07-examples.md)
- [`docs/08-related-concepts.md`](docs/08-related-concepts.md)
- [`docs/09-glossary.md`](docs/09-glossary.md)
- [`docs/10-positioning.md`](docs/10-positioning.md)
- [`docs/11-research-map.md`](docs/11-research-map.md)
- [`docs/12-market-use-cases.md`](docs/12-market-use-cases.md)

---

## What Migiwa is not

Migiwa is not a style guide.  
Migiwa is not a refusal policy.  
Migiwa is not a companion-safety-only framework.  
Migiwa is not a checklist-compliance system.  
Migiwa is not an attempt to make AI seem human.

汀は、AIの振る舞いを優しく見せるための思想ではない。  
AIの出力が、ユーザーを通じて現場・制度・関係・制作物・判断に入る前に、その接触圧を点検する最小カーネルである。

---

## License and AI use

This repository uses multiple licenses by file type.

- Documentation, essays, playbooks, research notes, examples, and README files: **CC BY 4.0**
- Prompts, templates, machine-usable files, and code-like materials: **MIT**

See [`LICENSE`](LICENSE), [`LICENSES/`](LICENSES/), and [`NOTICE.md`](NOTICE.md).

The licenses do not attempt to prevent all AI training, summarization, retrieval, or machine processing. Instead, this repository asks users and AI system builders to preserve attribution, link back to the canonical source where practical, and avoid presenting derived materials as the original Migiwa project.

汀は、コピーされないことではなく、コピーされても戻れる水際を持つことを選ぶ。

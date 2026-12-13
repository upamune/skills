# external

外部リポジトリから vendor したスキル。**このディレクトリを直接編集しない**（`scripts/external.ts sync` で上書きされる）。
出所と pin は [`external-skills.json`](../../external-skills.json) が正。追加・更新・削除は `scripts/external.ts` で行う。

次のスキルはコピー直後にローカル override を再適用する。`skills/external/` 側を手で戻しても、次の add / sync で同じ差分が入る。アンカーが上流とずれたらコマンドは失敗し、直前のツリーは残る。

- emilkowalski/skills の各スキルに上流の LICENSE を同梱する。Matt 版の `prototype` と区別するため、Emil 版は `emil-prototype` として配布する。
- ask-emil からは `/emil-prototype` を案内する。
- impeccable: Apache-2.0 の再配布条件として、上流リポジトリ直下の LICENSE と NOTICE.md をスキルディレクトリへ同梱する。同梱の modern-screenshot 4.7.0 にはその版の MIT LICENSE を添える。Windows ランチャーは作業ディレクトリと相対パスを検索せず、curl と certutil は %SystemRoot%\System32 の絶対パスだけを使う。名前付きサブエージェントが未登録のときは reference/degraded/ に分岐する。audit と critique の保存は IMPECCABLE_NO_TELEMETRY=1 を付けてローカルだけにし、アカウントへの同期は利用者が明示したときだけ行う。add / sync がコピー直後に再適用する。スキル側に LICENSE または NOTICE.md があれば上流のスキル同梱分を優先する。
- archify: 更新確認は既定でオフ。`ARCHIFY_UPDATE_CHECK=1` のときだけ https://tt-a1i.github.io/archify/skill-updates/archify/stable.json へ GET する。`ARCHIFY_UPDATE_CHECK_DISABLED=1` はオプトインより優先して止める。オプトイン時も、新しい版があること以外はリモート manifest の文面を出さず、自己更新は案内しない。グローバルな agent ルールファイルは書き換えない。再適用は `scripts/external-overrides.ts`。
- writing-lean-proofs: elan、lake、Mathlib は導入せず、`lake update` も実行しない。`lake` が PATH に無ければ止める。
- spec-to-code-compliance: プラグインの slash command と workflows/spec-compliance.js はこのコピーに含まれない。未導入のコマンドを得るための導入やスクリプト取得はしない。
- mutation-testing: `mewt` と `muton` が PATH に無ければ止め、導入やインストーラの取得はしない。
- differential-review: レポートは作業ディレクトリ、利用者が指定したディレクトリ、OS の一時ディレクトリの順に書く。`~/.claude` などのグローバルな agent ディレクトリと Desktop には書かない。
- sharp-edges: footgun はコード片として示し、参照例の破壊的コマンド、ネットワーク通信、資格情報の読み取りは実行しない。
- supply-chain-risk-auditor: gh のトークンはコレクタ以外へ渡さず、表示もしない。uv や pip-audit など不足ツールは導入しない。
- agentic-actions-auditor: 参照にある例示ペイロードは実行しない。curl、シェル展開、資格情報の読み取りや送信はしない。
- quint-lang: Apache-2.0 の再配布条件として上流の LICENSE を同梱する。グローバルな npm install は実行せず、Apalache をダウンロードする `quint verify` は利用者がそのダウンロードに同意するまで実行しない。
- quint-modeling: Apache-2.0 の再配布条件として上流の LICENSE を同梱する。
- quint-verification: Apache-2.0 の再配布条件として上流の LICENSE を同梱する。Lean、Veil、Apalache をダウンロードする `quint verify` のプローブは、利用者がそのダウンロードに同意するまで実行しない。
- property-based-testing: CC BY-SA 4.0 の LICENSE 同梱は trailofbits/skills 共通の規則に任せ、本文は改変しない。
- quint-execute-spec: Apache-2.0 の再配布条件として上流の LICENSE を同梱する。Quint のインストールと、Apalache をダウンロードする `quint verify` は利用者がそのダウンロードに同意するまで実行しない。
- trailofbits/skills の各スキルには CC BY-SA 4.0 の再配布条件として、上流リポジトリ直下の LICENSE を同梱する。スキル側に LICENSE があればそちらを残す。

| skill | source | ref | commit |
| --- | --- | --- | --- |
| [agentic-actions-auditor](./agentic-actions-auditor/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/agentic-actions-auditor/skills/agentic-actions-auditor) | `default` | `c8b8821` |
| [animate](./animate/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/animate) | `default` | `8191efe` |
| [animate-expo](./animate-expo/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/animate-expo) | `default` | `8191efe` |
| [animation-performance](./animation-performance/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/animation-performance) | `default` | `8191efe` |
| [animation-vocabulary](./animation-vocabulary/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/animation-vocabulary) | `default` | `8191efe` |
| [apple-design](./apple-design/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/apple-design) | `default` | `8191efe` |
| [archify](./archify/SKILL.md) | [tt-a1i/archify](https://github.com/tt-a1i/archify/tree/8509a3d63e763b4d454ea9aafa1f939545fcb1ea/archify) | `default` | `8509a3d` |
| [architect](./architect/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/architect) | `default` | `4d5593e` |
| [arena](./arena/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/arena) | `default` | `4d5593e` |
| [ask-emil](./ask-emil/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/ask-emil) | `default` | `8191efe` |
| [ask-sonner](./ask-sonner/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/ask-sonner) | `default` | `8191efe` |
| [automate-me](./automate-me/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/automate-me) | `default` | `4d5593e` |
| [benchmark-checklist](./benchmark-checklist/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/benchmark-checklist) | `default` | `4d5593e` |
| [blast-radius](./blast-radius/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/blast-radius) | `default` | `4d5593e` |
| [break-ui](./break-ui/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/break-ui) | `default` | `8191efe` |
| [bro](./bro/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/bro) | `default` | `4d5593e` |
| [choreograph](./choreograph/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/choreograph) | `default` | `8191efe` |
| [claude-handoff](./claude-handoff/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/in-progress/claude-handoff) | `default` | `255351f` |
| [code-review](./code-review/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/code-review) | `default` | `255351f` |
| [codebase-design](./codebase-design/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/codebase-design) | `default` | `255351f` |
| [cognitive-rhythm-writing](./cognitive-rhythm-writing/SKILL.md) | [gist:k16shikano/eb2929f13ed19c97188393d297be8432](https://gist.github.com/k16shikano/eb2929f13ed19c97188393d297be8432/a3b1e26beced71d582e13314fb6f5b179b023c76) | `default` | `a3b1e26` |
| [correct](./correct/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/correct) | `default` | `4d5593e` |
| [create-formal-verification-skill](./create-formal-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-formal-verification-skill) | `default` | `4d5593e` |
| [create-verification-skill](./create-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/create-verification-skill) | `default` | `4d5593e` |
| [deslop](./deslop/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/deslop) | `default` | `4d5593e` |
| [diagnosing-bugs](./diagnosing-bugs/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/diagnosing-bugs) | `default` | `255351f` |
| [differential-review](./differential-review/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/differential-review/skills/differential-review) | `default` | `c8b8821` |
| [domain-modeling](./domain-modeling/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/domain-modeling) | `default` | `255351f` |
| [eli5](./eli5/SKILL.md) | [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community/tree/24479d5a1fb7a1c4f068a6d3b74d0c0fbc1acfda/eli5/skills/eli5) | `main` | `24479d5` |
| [emil-design-eng](./emil-design-eng/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/emil-design-eng) | `default` | `8191efe` |
| [emil-prototype](./emil-prototype/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/prototype) | `default` | `8191efe` |
| [figure-it-out](./figure-it-out/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/figure-it-out) | `default` | `4d5593e` |
| [find-animation-opportunities](./find-animation-opportunities/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/find-animation-opportunities) | `default` | `8191efe` |
| [first-reader](./first-reader/SKILL.md) | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/e1b69da564c5721a1baffade073ebad43c7a2403/agent_skills/first-reader) | `default` | `e1b69da` |
| [fix-layout-shift](./fix-layout-shift/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/fix-layout-shift) | `default` | `8191efe` |
| [gestures](./gestures/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/gestures) | `default` | `8191efe` |
| [get-pr-comments](./get-pr-comments/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/get-pr-comments) | `default` | `4d5593e` |
| [grill-me](./grill-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/productivity/grill-me) | `default` | `255351f` |
| [grill-with-docs](./grill-with-docs/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/grill-with-docs) | `default` | `255351f` |
| [handoff](./handoff/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/productivity/handoff) | `default` | `255351f` |
| [how](./how/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/how) | `default` | `4d5593e` |
| [i-have-adhd](./i-have-adhd/SKILL.md) | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd/tree/bc3cc3caab7f4c296ac1fc8ad6b36797bee03825/skills/i-have-adhd) | `default` | `bc3cc3c` |
| [impeccable](./impeccable/SKILL.md) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/89dd7ea1627fa5a68fc528212293fa9e46ee8972/plugin/skills/impeccable) | `default` | `89dd7ea` |
| [implement](./implement/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/implement) | `default` | `255351f` |
| [improve-animations](./improve-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/improve-animations) | `default` | `8191efe` |
| [improve-codebase-architecture](./improve-codebase-architecture/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/improve-codebase-architecture) | `default` | `255351f` |
| [in-your-own-words](./in-your-own-words/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/in-your-own-words) | `default` | `4d5593e` |
| [interrogate](./interrogate/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/interrogate) | `default` | `4d5593e` |
| [interrupt-ui](./interrupt-ui/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/interrupt-ui) | `default` | `8191efe` |
| [japanese-tech-writing](./japanese-tech-writing/SKILL.md) | [gist:k16shikano/fd287c3133457c4fd8f5601d34aa817d](https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d/8f2d57610a73efc97d743c9b0b0ecb1002e09fa4) | `default` | `8f2d576` |
| [ketchup](./ketchup/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/ketchup) | `default` | `4d5593e` |
| [ketchup-video](./ketchup-video/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/ketchup-video) | `default` | `4d5593e` |
| [learn-taste](./learn-taste/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/learn-taste) | `default` | `8191efe` |
| [loop-me](./loop-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/in-progress/loop-me) | `default` | `255351f` |
| [loop-on-ci](./loop-on-ci/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/loop-on-ci) | `default` | `4d5593e` |
| [maintain-formal-verification-skill](./maintain-formal-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-formal-verification-skill) | `default` | `4d5593e` |
| [maintain-verification-skill](./maintain-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/maintain-verification-skill) | `default` | `4d5593e` |
| [make-bot-ui](./make-bot-ui/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/make-bot-ui) | `default` | `4d5593e` |
| [make-pr-easy-to-review](./make-pr-easy-to-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/make-pr-easy-to-review) | `default` | `4d5593e` |
| [mobile-native](./mobile-native/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/mobile-native) | `default` | `8191efe` |
| [mutation-testing](./mutation-testing/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/mutation-testing/skills/mutation-testing) | `default` | `c8b8821` |
| [new-branch-and-pr](./new-branch-and-pr/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/new-branch-and-pr) | `default` | `4d5593e` |
| [no-comments](./no-comments/SKILL.md) | [backnotprop/pstack](https://github.com/backnotprop/pstack/tree/67d4f267d4a4c346d75fdfea0a00d278f00f7fbd/skills/no-comments) | `default` | `67d4f26` |
| [pick-ui-library](./pick-ui-library/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/pick-ui-library) | `default` | `8191efe` |
| [poteto-help](./poteto-help/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-help) | `default` | `4d5593e` |
| [poteto-mode](./poteto-mode/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/poteto-mode) | `default` | `4d5593e` |
| [pr-review-canvas](./pr-review-canvas/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/pr-review-canvas) | `default` | `4d5593e` |
| [principle-attack-the-premise](./principle-attack-the-premise/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-attack-the-premise) | `default` | `4d5593e` |
| [principle-boundary-discipline](./principle-boundary-discipline/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-boundary-discipline) | `default` | `4d5593e` |
| [principle-build-the-lever](./principle-build-the-lever/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-build-the-lever) | `default` | `4d5593e` |
| [principle-encode-lessons-in-structure](./principle-encode-lessons-in-structure/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-encode-lessons-in-structure) | `default` | `4d5593e` |
| [principle-exhaust-the-design-space](./principle-exhaust-the-design-space/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-exhaust-the-design-space) | `default` | `4d5593e` |
| [principle-experience-first](./principle-experience-first/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-experience-first) | `default` | `4d5593e` |
| [principle-explain-the-number](./principle-explain-the-number/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-explain-the-number) | `default` | `4d5593e` |
| [principle-fix-root-causes](./principle-fix-root-causes/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-fix-root-causes) | `default` | `4d5593e` |
| [principle-foundational-thinking](./principle-foundational-thinking/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-foundational-thinking) | `default` | `4d5593e` |
| [principle-guard-the-context-window](./principle-guard-the-context-window/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-guard-the-context-window) | `default` | `4d5593e` |
| [principle-laziness-protocol](./principle-laziness-protocol/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-laziness-protocol) | `default` | `4d5593e` |
| [principle-make-operations-idempotent](./principle-make-operations-idempotent/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-make-operations-idempotent) | `default` | `4d5593e` |
| [principle-migrate-callers-then-delete-legacy-apis](./principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-migrate-callers-then-delete-legacy-apis) | `default` | `4d5593e` |
| [principle-minimize-reader-load](./principle-minimize-reader-load/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-minimize-reader-load) | `default` | `4d5593e` |
| [principle-model-the-domain](./principle-model-the-domain/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-model-the-domain) | `default` | `4d5593e` |
| [principle-never-block-on-the-human](./principle-never-block-on-the-human/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-never-block-on-the-human) | `default` | `4d5593e` |
| [principle-outcome-oriented-execution](./principle-outcome-oriented-execution/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-outcome-oriented-execution) | `default` | `4d5593e` |
| [principle-prove-it-works](./principle-prove-it-works/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-prove-it-works) | `default` | `4d5593e` |
| [principle-redesign-from-first-principles](./principle-redesign-from-first-principles/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-redesign-from-first-principles) | `default` | `4d5593e` |
| [principle-separate-before-serializing-shared-state](./principle-separate-before-serializing-shared-state/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-separate-before-serializing-shared-state) | `default` | `4d5593e` |
| [principle-sequence-verifiable-units](./principle-sequence-verifiable-units/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-sequence-verifiable-units) | `default` | `4d5593e` |
| [principle-subtract-before-you-add](./principle-subtract-before-you-add/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-subtract-before-you-add) | `default` | `4d5593e` |
| [principle-test-behavior-not-implementation](./principle-test-behavior-not-implementation/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-test-behavior-not-implementation) | `default` | `4d5593e` |
| [principle-type-system-discipline](./principle-type-system-discipline/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/principle-type-system-discipline) | `default` | `4d5593e` |
| [property-based-testing](./property-based-testing/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/property-based-testing/skills/property-based-testing) | `default` | `c8b8821` |
| [prototype](./prototype/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/prototype) | `default` | `255351f` |
| [quint-execute-spec](./quint-execute-spec/SKILL.md) | [quint-co/quint-llm-kit](https://github.com/quint-co/quint-llm-kit/tree/cc75369f741af7d490936f82002c2d28e3b3d78d/quint-llm-kit-plugin/skills/quint-execute-spec) | `default` | `cc75369` |
| [quint-lang](./quint-lang/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/18a709556058137f54f94033e0580757aa9138a8/skills/quint-lang) | `default` | `18a7095` |
| [quint-modeling](./quint-modeling/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/18a709556058137f54f94033e0580757aa9138a8/skills/quint-modeling) | `default` | `18a7095` |
| [quint-verification](./quint-verification/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/18a709556058137f54f94033e0580757aa9138a8/skills/quint-verification) | `default` | `18a7095` |
| [recall](./recall/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/recall) | `default` | `4d5593e` |
| [reflect](./reflect/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/reflect) | `default` | `4d5593e` |
| [remove-animations](./remove-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/remove-animations) | `default` | `8191efe` |
| [research](./research/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/engineering/research) | `default` | `255351f` |
| [review-and-ship](./review-and-ship/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/review-and-ship) | `default` | `4d5593e` |
| [review-animations](./review-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/review-animations) | `default` | `8191efe` |
| [setup-pstack](./setup-pstack/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/setup-pstack) | `default` | `4d5593e` |
| [sharp-edges](./sharp-edges/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/sharp-edges/skills/sharp-edges) | `default` | `c8b8821` |
| [sharpen](./sharpen/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/sharpen) | `default` | `4d5593e` |
| [show-me](./show-me/SKILL.md) | [humanlayer/skills](https://github.com/humanlayer/skills/tree/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329/plugins/show-me/skills/show-me) | `main` | `4d69d20` |
| [show-me-your-work](./show-me-your-work/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/show-me-your-work) | `default` | `4d5593e` |
| [simplify](./simplify/SKILL.md) | [brianlovin/agent-config](https://github.com/brianlovin/agent-config/tree/1a9819ebf3fee811150fc76cbe177ea4e5f747ff/skills/simplify) | `default` | `1a9819e` |
| [spec-to-code-compliance](./spec-to-code-compliance/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/spec-to-code-compliance/skills/spec-to-code-compliance) | `default` | `c8b8821` |
| [stageshow](./stageshow/SKILL.md) | [benjitaylor/skills](https://github.com/benjitaylor/skills/tree/299140fafd08df55a9c234e610c3f64af3f45531/stageshow) | `default` | `299140f` |
| [statechart](./statechart/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/statechart) | `default` | `4d5593e` |
| [supply-chain-risk-auditor](./supply-chain-risk-auditor/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/supply-chain-risk-auditor/skills/supply-chain-risk-auditor) | `default` | `c8b8821` |
| [swarm](./swarm/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/swarm) | `default` | `4d5593e` |
| [tdd](./tdd/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/tdd) | `default` | `4d5593e` |
| [teach](./teach/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/teach) | `default` | `4d5593e` |
| [technical-writing](./technical-writing/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/technical-writing) | `default` | `4d5593e` |
| [thermo-nuclear-code-quality-review](./thermo-nuclear-code-quality-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/thermo-nuclear-code-quality-review) | `default` | `4d5593e` |
| [typescript-best-practices](./typescript-best-practices/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/typescript-best-practices) | `default` | `4d5593e` |
| [unslop](./unslop/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/unslop) | `default` | `4d5593e` |
| [weekly-review](./weekly-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/weekly-review) | `default` | `4d5593e` |
| [what-did-i-get-done](./what-did-i-get-done/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/what-did-i-get-done) | `default` | `4d5593e` |
| [why](./why/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/pstack/skills/why) | `default` | `4d5593e` |
| [workflow-from-chats](./workflow-from-chats/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/4d5593ed7f5d978ab643800443aad3d8c131d289/cursor-team-kit/skills/workflow-from-chats) | `default` | `4d5593e` |
| [write-swift](./write-swift/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8191efe18fc813cc77854c0b7dc10960d18130fa/skills/write-swift) | `default` | `8191efe` |
| [writing-for-agents](./writing-for-agents/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/255351f0a1d3a3a1b6fcf87200c1110f5e8c5777/skills/productivity/writing-for-agents) | `default` | `255351f` |
| [writing-lean-proofs](./writing-lean-proofs/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/writing-lean-proofs/skills/writing-lean-proofs) | `default` | `c8b8821` |
| [yomiyasu](./yomiyasu/SKILL.md) | [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu/tree/3979c750b5e1fe9892bd47bb354f0fb51d534ff2/skills/yomiyasu) | `default` | `3979c75` |

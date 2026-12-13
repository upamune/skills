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
| [animate](./animate/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/animate) | `default` | `8660ace` |
| [animate-expo](./animate-expo/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/animate-expo) | `default` | `8660ace` |
| [animation-performance](./animation-performance/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/animation-performance) | `default` | `8660ace` |
| [animation-vocabulary](./animation-vocabulary/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/animation-vocabulary) | `default` | `8660ace` |
| [apple-design](./apple-design/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/apple-design) | `default` | `8660ace` |
| [archify](./archify/SKILL.md) | [tt-a1i/archify](https://github.com/tt-a1i/archify/tree/8509a3d63e763b4d454ea9aafa1f939545fcb1ea/archify) | `default` | `8509a3d` |
| [architect](./architect/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/architect) | `default` | `67f6abc` |
| [arena](./arena/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/arena) | `default` | `67f6abc` |
| [ask-emil](./ask-emil/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/ask-emil) | `default` | `8660ace` |
| [ask-sonner](./ask-sonner/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/ask-sonner) | `default` | `8660ace` |
| [automate-me](./automate-me/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/automate-me) | `default` | `67f6abc` |
| [benchmark-checklist](./benchmark-checklist/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/benchmark-checklist) | `default` | `67f6abc` |
| [blast-radius](./blast-radius/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/blast-radius) | `default` | `67f6abc` |
| [break-ui](./break-ui/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/break-ui) | `default` | `8660ace` |
| [bro](./bro/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/bro) | `default` | `67f6abc` |
| [choreograph](./choreograph/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/choreograph) | `default` | `8660ace` |
| [claude-handoff](./claude-handoff/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/in-progress/claude-handoff) | `default` | `7dd7987` |
| [code-review](./code-review/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/code-review) | `default` | `7dd7987` |
| [codebase-design](./codebase-design/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/codebase-design) | `default` | `7dd7987` |
| [cognitive-rhythm-writing](./cognitive-rhythm-writing/SKILL.md) | [gist:k16shikano/eb2929f13ed19c97188393d297be8432](https://gist.github.com/k16shikano/eb2929f13ed19c97188393d297be8432/a3b1e26beced71d582e13314fb6f5b179b023c76) | `default` | `a3b1e26` |
| [correct](./correct/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/correct) | `default` | `67f6abc` |
| [create-formal-verification-skill](./create-formal-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/create-formal-verification-skill) | `default` | `67f6abc` |
| [create-verification-skill](./create-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/create-verification-skill) | `default` | `67f6abc` |
| [deslop](./deslop/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/deslop) | `default` | `67f6abc` |
| [diagnosing-bugs](./diagnosing-bugs/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/diagnosing-bugs) | `default` | `7dd7987` |
| [differential-review](./differential-review/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/differential-review/skills/differential-review) | `default` | `c8b8821` |
| [domain-modeling](./domain-modeling/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/domain-modeling) | `default` | `7dd7987` |
| [eli5](./eli5/SKILL.md) | [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community/tree/0e5d6c4c598f7e2d8d8086874e07964b1c49fde8/eli5/skills/eli5) | `main` | `0e5d6c4` |
| [emil-design-eng](./emil-design-eng/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/emil-design-eng) | `default` | `8660ace` |
| [emil-prototype](./emil-prototype/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/prototype) | `default` | `8660ace` |
| [figure-it-out](./figure-it-out/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/figure-it-out) | `default` | `67f6abc` |
| [find-animation-opportunities](./find-animation-opportunities/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/find-animation-opportunities) | `default` | `8660ace` |
| [first-reader](./first-reader/SKILL.md) | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/8d0e5935981dc6f65842d5c6c734ce42f6e47c75/agent_skills/first-reader) | `default` | `8d0e593` |
| [fix-layout-shift](./fix-layout-shift/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/fix-layout-shift) | `default` | `8660ace` |
| [gestures](./gestures/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/gestures) | `default` | `8660ace` |
| [get-pr-comments](./get-pr-comments/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/get-pr-comments) | `default` | `67f6abc` |
| [grill-me](./grill-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/grill-me) | `default` | `7dd7987` |
| [grill-with-docs](./grill-with-docs/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/grill-with-docs) | `default` | `7dd7987` |
| [handoff](./handoff/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/handoff) | `default` | `7dd7987` |
| [how](./how/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/how) | `default` | `67f6abc` |
| [i-have-adhd](./i-have-adhd/SKILL.md) | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd/tree/658a9d0ff51e087300d864d8fa3569426337f997/skills/i-have-adhd) | `default` | `658a9d0` |
| [impeccable](./impeccable/SKILL.md) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/6a5c946804d4429fbc04662917b5f1d1cd276be9/plugin/skills/impeccable) | `default` | `6a5c946` |
| [implement](./implement/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/implement) | `default` | `7dd7987` |
| [improve-animations](./improve-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/improve-animations) | `default` | `8660ace` |
| [improve-codebase-architecture](./improve-codebase-architecture/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/improve-codebase-architecture) | `default` | `7dd7987` |
| [in-your-own-words](./in-your-own-words/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/in-your-own-words) | `default` | `67f6abc` |
| [interrogate](./interrogate/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/interrogate) | `default` | `67f6abc` |
| [interrupt-ui](./interrupt-ui/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/interrupt-ui) | `default` | `8660ace` |
| [japanese-tech-writing](./japanese-tech-writing/SKILL.md) | [gist:k16shikano/fd287c3133457c4fd8f5601d34aa817d](https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d/8f2d57610a73efc97d743c9b0b0ecb1002e09fa4) | `default` | `8f2d576` |
| [ketchup](./ketchup/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/ketchup) | `default` | `67f6abc` |
| [ketchup-video](./ketchup-video/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/ketchup-video) | `default` | `67f6abc` |
| [learn-taste](./learn-taste/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/learn-taste) | `default` | `8660ace` |
| [loop-me](./loop-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/in-progress/loop-me) | `default` | `7dd7987` |
| [loop-on-ci](./loop-on-ci/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/loop-on-ci) | `default` | `67f6abc` |
| [maintain-formal-verification-skill](./maintain-formal-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/maintain-formal-verification-skill) | `default` | `67f6abc` |
| [maintain-verification-skill](./maintain-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/maintain-verification-skill) | `default` | `67f6abc` |
| [make-bot-ui](./make-bot-ui/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/make-bot-ui) | `default` | `67f6abc` |
| [make-pr-easy-to-review](./make-pr-easy-to-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/make-pr-easy-to-review) | `default` | `67f6abc` |
| [mobile-native](./mobile-native/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/mobile-native) | `default` | `8660ace` |
| [mutation-testing](./mutation-testing/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/mutation-testing/skills/mutation-testing) | `default` | `c8b8821` |
| [new-branch-and-pr](./new-branch-and-pr/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/new-branch-and-pr) | `default` | `67f6abc` |
| [no-comments](./no-comments/SKILL.md) | [backnotprop/pstack](https://github.com/backnotprop/pstack/tree/a1940ee2ebf6759bf801878b114f895d40dd0e50/skills/no-comments) | `default` | `a1940ee` |
| [pick-ui-library](./pick-ui-library/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/pick-ui-library) | `default` | `8660ace` |
| [poteto-help](./poteto-help/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/poteto-help) | `default` | `67f6abc` |
| [poteto-mode](./poteto-mode/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/poteto-mode) | `default` | `67f6abc` |
| [pr-review-canvas](./pr-review-canvas/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/pr-review-canvas) | `default` | `67f6abc` |
| [principle-attack-the-premise](./principle-attack-the-premise/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-attack-the-premise) | `default` | `67f6abc` |
| [principle-boundary-discipline](./principle-boundary-discipline/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-boundary-discipline) | `default` | `67f6abc` |
| [principle-build-the-lever](./principle-build-the-lever/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-build-the-lever) | `default` | `67f6abc` |
| [principle-encode-lessons-in-structure](./principle-encode-lessons-in-structure/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-encode-lessons-in-structure) | `default` | `67f6abc` |
| [principle-exhaust-the-design-space](./principle-exhaust-the-design-space/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-exhaust-the-design-space) | `default` | `67f6abc` |
| [principle-experience-first](./principle-experience-first/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-experience-first) | `default` | `67f6abc` |
| [principle-explain-the-number](./principle-explain-the-number/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-explain-the-number) | `default` | `67f6abc` |
| [principle-fix-root-causes](./principle-fix-root-causes/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-fix-root-causes) | `default` | `67f6abc` |
| [principle-foundational-thinking](./principle-foundational-thinking/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-foundational-thinking) | `default` | `67f6abc` |
| [principle-guard-the-context-window](./principle-guard-the-context-window/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-guard-the-context-window) | `default` | `67f6abc` |
| [principle-laziness-protocol](./principle-laziness-protocol/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-laziness-protocol) | `default` | `67f6abc` |
| [principle-make-operations-idempotent](./principle-make-operations-idempotent/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-make-operations-idempotent) | `default` | `67f6abc` |
| [principle-migrate-callers-then-delete-legacy-apis](./principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-migrate-callers-then-delete-legacy-apis) | `default` | `67f6abc` |
| [principle-minimize-reader-load](./principle-minimize-reader-load/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-minimize-reader-load) | `default` | `67f6abc` |
| [principle-model-the-domain](./principle-model-the-domain/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-model-the-domain) | `default` | `67f6abc` |
| [principle-never-block-on-the-human](./principle-never-block-on-the-human/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-never-block-on-the-human) | `default` | `67f6abc` |
| [principle-outcome-oriented-execution](./principle-outcome-oriented-execution/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-outcome-oriented-execution) | `default` | `67f6abc` |
| [principle-prove-it-works](./principle-prove-it-works/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-prove-it-works) | `default` | `67f6abc` |
| [principle-redesign-from-first-principles](./principle-redesign-from-first-principles/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-redesign-from-first-principles) | `default` | `67f6abc` |
| [principle-separate-before-serializing-shared-state](./principle-separate-before-serializing-shared-state/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-separate-before-serializing-shared-state) | `default` | `67f6abc` |
| [principle-sequence-verifiable-units](./principle-sequence-verifiable-units/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-sequence-verifiable-units) | `default` | `67f6abc` |
| [principle-subtract-before-you-add](./principle-subtract-before-you-add/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-subtract-before-you-add) | `default` | `67f6abc` |
| [principle-test-behavior-not-implementation](./principle-test-behavior-not-implementation/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-test-behavior-not-implementation) | `default` | `67f6abc` |
| [principle-type-system-discipline](./principle-type-system-discipline/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/principle-type-system-discipline) | `default` | `67f6abc` |
| [property-based-testing](./property-based-testing/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/property-based-testing/skills/property-based-testing) | `default` | `c8b8821` |
| [prototype](./prototype/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/prototype) | `default` | `7dd7987` |
| [quint-execute-spec](./quint-execute-spec/SKILL.md) | [quint-co/quint-llm-kit](https://github.com/quint-co/quint-llm-kit/tree/cc75369f741af7d490936f82002c2d28e3b3d78d/quint-llm-kit-plugin/skills/quint-execute-spec) | `default` | `cc75369` |
| [quint-lang](./quint-lang/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/18a709556058137f54f94033e0580757aa9138a8/skills/quint-lang) | `default` | `18a7095` |
| [quint-modeling](./quint-modeling/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/18a709556058137f54f94033e0580757aa9138a8/skills/quint-modeling) | `default` | `18a7095` |
| [quint-verification](./quint-verification/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/18a709556058137f54f94033e0580757aa9138a8/skills/quint-verification) | `default` | `18a7095` |
| [recall](./recall/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/recall) | `default` | `67f6abc` |
| [reflect](./reflect/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/reflect) | `default` | `67f6abc` |
| [remove-animations](./remove-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/remove-animations) | `default` | `8660ace` |
| [research](./research/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/research) | `default` | `7dd7987` |
| [review-and-ship](./review-and-ship/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/review-and-ship) | `default` | `67f6abc` |
| [review-animations](./review-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/review-animations) | `default` | `8660ace` |
| [setup-pstack](./setup-pstack/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/setup-pstack) | `default` | `67f6abc` |
| [sharp-edges](./sharp-edges/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/sharp-edges/skills/sharp-edges) | `default` | `c8b8821` |
| [sharpen](./sharpen/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/sharpen) | `default` | `67f6abc` |
| [show-me](./show-me/SKILL.md) | [humanlayer/skills](https://github.com/humanlayer/skills/tree/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329/plugins/show-me/skills/show-me) | `main` | `4d69d20` |
| [show-me-your-work](./show-me-your-work/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/show-me-your-work) | `default` | `67f6abc` |
| [simplify](./simplify/SKILL.md) | [brianlovin/agent-config](https://github.com/brianlovin/agent-config/tree/1a9819ebf3fee811150fc76cbe177ea4e5f747ff/skills/simplify) | `default` | `1a9819e` |
| [spec-to-code-compliance](./spec-to-code-compliance/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/spec-to-code-compliance/skills/spec-to-code-compliance) | `default` | `c8b8821` |
| [stageshow](./stageshow/SKILL.md) | [benjitaylor/skills](https://github.com/benjitaylor/skills/tree/299140fafd08df55a9c234e610c3f64af3f45531/stageshow) | `default` | `299140f` |
| [statechart](./statechart/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/statechart) | `default` | `67f6abc` |
| [supply-chain-risk-auditor](./supply-chain-risk-auditor/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/supply-chain-risk-auditor/skills/supply-chain-risk-auditor) | `default` | `c8b8821` |
| [swarm](./swarm/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/swarm) | `default` | `67f6abc` |
| [tdd](./tdd/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/tdd) | `default` | `67f6abc` |
| [teach](./teach/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/teach) | `default` | `67f6abc` |
| [technical-writing](./technical-writing/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/technical-writing) | `default` | `67f6abc` |
| [thermo-nuclear-code-quality-review](./thermo-nuclear-code-quality-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/thermo-nuclear-code-quality-review) | `default` | `67f6abc` |
| [typescript-best-practices](./typescript-best-practices/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/typescript-best-practices) | `default` | `67f6abc` |
| [unslop](./unslop/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/unslop) | `default` | `67f6abc` |
| [weekly-review](./weekly-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/weekly-review) | `default` | `67f6abc` |
| [what-did-i-get-done](./what-did-i-get-done/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/what-did-i-get-done) | `default` | `67f6abc` |
| [why](./why/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/pstack/skills/why) | `default` | `67f6abc` |
| [workflow-from-chats](./workflow-from-chats/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/67f6abcbeaa4b549c30f7fd7074424b3f747dcab/cursor-team-kit/skills/workflow-from-chats) | `default` | `67f6abc` |
| [write-swift](./write-swift/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/8660acef2380863cd8a6f40febd208e4f396d0d2/skills/write-swift) | `default` | `8660ace` |
| [writing-for-agents](./writing-for-agents/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/productivity/writing-for-agents) | `default` | `7dd7987` |
| [writing-lean-proofs](./writing-lean-proofs/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/writing-lean-proofs/skills/writing-lean-proofs) | `default` | `c8b8821` |
| [yomiyasu](./yomiyasu/SKILL.md) | [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu/tree/f0b626fd7f7a4d466e0f6c6abb31dcd282c1164b/skills/yomiyasu) | `default` | `f0b626f` |

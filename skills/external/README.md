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
| [animate](./animate/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/animate) | `default` | `82d613b` |
| [animate-expo](./animate-expo/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/animate-expo) | `default` | `3ee2f06` |
| [animation-performance](./animation-performance/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/animation-performance) | `default` | `82d613b` |
| [animation-vocabulary](./animation-vocabulary/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/animation-vocabulary) | `default` | `3ee2f06` |
| [apple-design](./apple-design/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/apple-design) | `default` | `3ee2f06` |
| [archify](./archify/SKILL.md) | [tt-a1i/archify](https://github.com/tt-a1i/archify/tree/8509a3d63e763b4d454ea9aafa1f939545fcb1ea/archify) | `default` | `8509a3d` |
| [architect](./architect/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/architect) | `default` | `515153c` |
| [arena](./arena/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/arena) | `default` | `515153c` |
| [ask-emil](./ask-emil/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/ask-emil) | `default` | `3ee2f06` |
| [ask-sonner](./ask-sonner/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/ask-sonner) | `default` | `3ee2f06` |
| [automate-me](./automate-me/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/automate-me) | `default` | `515153c` |
| [benchmark-checklist](./benchmark-checklist/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/benchmark-checklist) | `default` | `515153c` |
| [blast-radius](./blast-radius/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/blast-radius) | `default` | `515153c` |
| [break-ui](./break-ui/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/break-ui) | `default` | `3ee2f06` |
| [bro](./bro/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/bro) | `default` | `515153c` |
| [choreograph](./choreograph/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/choreograph) | `default` | `3ee2f06` |
| [claude-handoff](./claude-handoff/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/in-progress/claude-handoff) | `default` | `558baad` |
| [code-review](./code-review/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/code-review) | `default` | `558baad` |
| [codebase-design](./codebase-design/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/codebase-design) | `default` | `558baad` |
| [cognitive-rhythm-writing](./cognitive-rhythm-writing/SKILL.md) | [gist:k16shikano/eb2929f13ed19c97188393d297be8432](https://gist.github.com/k16shikano/eb2929f13ed19c97188393d297be8432/a3b1e26beced71d582e13314fb6f5b179b023c76) | `default` | `a3b1e26` |
| [correct](./correct/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/correct) | `default` | `515153c` |
| [create-formal-verification-skill](./create-formal-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/create-formal-verification-skill) | `default` | `515153c` |
| [create-verification-skill](./create-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/create-verification-skill) | `default` | `515153c` |
| [deslop](./deslop/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/deslop) | `default` | `515153c` |
| [diagnosing-bugs](./diagnosing-bugs/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/diagnosing-bugs) | `default` | `558baad` |
| [differential-review](./differential-review/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/differential-review/skills/differential-review) | `default` | `c8b8821` |
| [domain-modeling](./domain-modeling/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/domain-modeling) | `default` | `558baad` |
| [eli5](./eli5/SKILL.md) | [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community/tree/d384e89be45cda3353221d11b877b9b2c869d7b6/eli5/skills/eli5) | `main` | `d384e89` |
| [emil-design-eng](./emil-design-eng/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/emil-design-eng) | `default` | `3ee2f06` |
| [emil-prototype](./emil-prototype/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/prototype) | `default` | `3ee2f06` |
| [figure-it-out](./figure-it-out/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/figure-it-out) | `default` | `515153c` |
| [find-animation-opportunities](./find-animation-opportunities/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/find-animation-opportunities) | `default` | `82d613b` |
| [first-reader](./first-reader/SKILL.md) | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/b841b09c0a22de02ddccf9cd35ecfaf78eb26a8e/agent_skills/first-reader) | `default` | `b841b09` |
| [fix-layout-shift](./fix-layout-shift/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/fix-layout-shift) | `default` | `3ee2f06` |
| [gestures](./gestures/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/gestures) | `default` | `3ee2f06` |
| [get-pr-comments](./get-pr-comments/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/get-pr-comments) | `default` | `515153c` |
| [grill-me](./grill-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/productivity/grill-me) | `default` | `558baad` |
| [grill-with-docs](./grill-with-docs/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/grill-with-docs) | `default` | `558baad` |
| [handoff](./handoff/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/productivity/handoff) | `default` | `558baad` |
| [how](./how/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/how) | `default` | `515153c` |
| [i-have-adhd](./i-have-adhd/SKILL.md) | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd/tree/658a9d0ff51e087300d864d8fa3569426337f997/skills/i-have-adhd) | `default` | `658a9d0` |
| [impeccable](./impeccable/SKILL.md) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/4216d6b1d942f86182a098b63badabaff4019138/plugin/skills/impeccable) | `default` | `4216d6b` |
| [implement](./implement/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/implement) | `default` | `558baad` |
| [improve-animations](./improve-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/improve-animations) | `default` | `3ee2f06` |
| [improve-codebase-architecture](./improve-codebase-architecture/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/improve-codebase-architecture) | `default` | `558baad` |
| [in-your-own-words](./in-your-own-words/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/in-your-own-words) | `default` | `515153c` |
| [interrogate](./interrogate/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/interrogate) | `default` | `515153c` |
| [interrupt-ui](./interrupt-ui/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/interrupt-ui) | `default` | `82d613b` |
| [japanese-tech-writing](./japanese-tech-writing/SKILL.md) | [gist:k16shikano/fd287c3133457c4fd8f5601d34aa817d](https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d/8f2d57610a73efc97d743c9b0b0ecb1002e09fa4) | `default` | `8f2d576` |
| [ketchup](./ketchup/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/ketchup) | `default` | `515153c` |
| [ketchup-video](./ketchup-video/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/ketchup-video) | `default` | `515153c` |
| [learn-taste](./learn-taste/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/learn-taste) | `default` | `3ee2f06` |
| [loop-me](./loop-me/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/in-progress/loop-me) | `default` | `558baad` |
| [loop-on-ci](./loop-on-ci/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/loop-on-ci) | `default` | `515153c` |
| [maintain-formal-verification-skill](./maintain-formal-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/maintain-formal-verification-skill) | `default` | `515153c` |
| [maintain-verification-skill](./maintain-verification-skill/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/maintain-verification-skill) | `default` | `515153c` |
| [make-bot-ui](./make-bot-ui/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/make-bot-ui) | `default` | `515153c` |
| [make-pr-easy-to-review](./make-pr-easy-to-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/make-pr-easy-to-review) | `default` | `515153c` |
| [mobile-native](./mobile-native/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/mobile-native) | `default` | `3ee2f06` |
| [mutation-testing](./mutation-testing/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/mutation-testing/skills/mutation-testing) | `default` | `c8b8821` |
| [new-branch-and-pr](./new-branch-and-pr/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/new-branch-and-pr) | `default` | `515153c` |
| [no-comments](./no-comments/SKILL.md) | [backnotprop/pstack](https://github.com/backnotprop/pstack/tree/8b6f0a1f7f2bb11009816b76701f03ed5ebb56c7/skills/no-comments) | `default` | `8b6f0a1` |
| [pick-ui-library](./pick-ui-library/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/pick-ui-library) | `default` | `3ee2f06` |
| [poteto-help](./poteto-help/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/poteto-help) | `default` | `515153c` |
| [poteto-mode](./poteto-mode/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/poteto-mode) | `default` | `515153c` |
| [pr-review-canvas](./pr-review-canvas/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/pr-review-canvas) | `default` | `515153c` |
| [principle-attack-the-premise](./principle-attack-the-premise/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-attack-the-premise) | `default` | `515153c` |
| [principle-boundary-discipline](./principle-boundary-discipline/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-boundary-discipline) | `default` | `515153c` |
| [principle-build-the-lever](./principle-build-the-lever/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-build-the-lever) | `default` | `515153c` |
| [principle-encode-lessons-in-structure](./principle-encode-lessons-in-structure/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-encode-lessons-in-structure) | `default` | `515153c` |
| [principle-exhaust-the-design-space](./principle-exhaust-the-design-space/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-exhaust-the-design-space) | `default` | `515153c` |
| [principle-experience-first](./principle-experience-first/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-experience-first) | `default` | `515153c` |
| [principle-explain-the-number](./principle-explain-the-number/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-explain-the-number) | `default` | `515153c` |
| [principle-fix-root-causes](./principle-fix-root-causes/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-fix-root-causes) | `default` | `515153c` |
| [principle-foundational-thinking](./principle-foundational-thinking/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-foundational-thinking) | `default` | `515153c` |
| [principle-guard-the-context-window](./principle-guard-the-context-window/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-guard-the-context-window) | `default` | `515153c` |
| [principle-laziness-protocol](./principle-laziness-protocol/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-laziness-protocol) | `default` | `515153c` |
| [principle-make-operations-idempotent](./principle-make-operations-idempotent/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-make-operations-idempotent) | `default` | `515153c` |
| [principle-migrate-callers-then-delete-legacy-apis](./principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-migrate-callers-then-delete-legacy-apis) | `default` | `515153c` |
| [principle-minimize-reader-load](./principle-minimize-reader-load/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-minimize-reader-load) | `default` | `515153c` |
| [principle-model-the-domain](./principle-model-the-domain/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-model-the-domain) | `default` | `515153c` |
| [principle-never-block-on-the-human](./principle-never-block-on-the-human/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-never-block-on-the-human) | `default` | `515153c` |
| [principle-outcome-oriented-execution](./principle-outcome-oriented-execution/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-outcome-oriented-execution) | `default` | `515153c` |
| [principle-prove-it-works](./principle-prove-it-works/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-prove-it-works) | `default` | `515153c` |
| [principle-redesign-from-first-principles](./principle-redesign-from-first-principles/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-redesign-from-first-principles) | `default` | `515153c` |
| [principle-separate-before-serializing-shared-state](./principle-separate-before-serializing-shared-state/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-separate-before-serializing-shared-state) | `default` | `515153c` |
| [principle-sequence-verifiable-units](./principle-sequence-verifiable-units/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-sequence-verifiable-units) | `default` | `515153c` |
| [principle-subtract-before-you-add](./principle-subtract-before-you-add/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-subtract-before-you-add) | `default` | `515153c` |
| [principle-test-behavior-not-implementation](./principle-test-behavior-not-implementation/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-test-behavior-not-implementation) | `default` | `515153c` |
| [principle-type-system-discipline](./principle-type-system-discipline/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/principle-type-system-discipline) | `default` | `515153c` |
| [property-based-testing](./property-based-testing/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/property-based-testing/skills/property-based-testing) | `default` | `c8b8821` |
| [prototype](./prototype/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/prototype) | `default` | `558baad` |
| [quint-execute-spec](./quint-execute-spec/SKILL.md) | [quint-co/quint-llm-kit](https://github.com/quint-co/quint-llm-kit/tree/333489a49e744558d828d75aaf6e640e46a09427/quint-llm-kit-plugin/skills/quint-execute-spec) | `default` | `333489a` |
| [quint-lang](./quint-lang/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/6cd3bec2566995f74690dd2cb89766ddf2715284/skills/quint-lang) | `default` | `6cd3bec` |
| [quint-modeling](./quint-modeling/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/6cd3bec2566995f74690dd2cb89766ddf2715284/skills/quint-modeling) | `default` | `6cd3bec` |
| [quint-verification](./quint-verification/SKILL.md) | [quint-co/quint](https://github.com/quint-co/quint/tree/6cd3bec2566995f74690dd2cb89766ddf2715284/skills/quint-verification) | `default` | `6cd3bec` |
| [recall](./recall/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/recall) | `default` | `515153c` |
| [reflect](./reflect/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/reflect) | `default` | `515153c` |
| [remove-animations](./remove-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/remove-animations) | `default` | `82d613b` |
| [research](./research/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/research) | `default` | `558baad` |
| [review-and-ship](./review-and-ship/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/review-and-ship) | `default` | `515153c` |
| [review-animations](./review-animations/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95/skills/review-animations) | `default` | `82d613b` |
| [setup-pstack](./setup-pstack/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/setup-pstack) | `default` | `515153c` |
| [sharp-edges](./sharp-edges/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/sharp-edges/skills/sharp-edges) | `default` | `c8b8821` |
| [sharpen](./sharpen/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/sharpen) | `default` | `515153c` |
| [show-me](./show-me/SKILL.md) | [humanlayer/skills](https://github.com/humanlayer/skills/tree/4d69d20f6e9b57b4fcf0d501ccfb1be961f0f329/plugins/show-me/skills/show-me) | `main` | `4d69d20` |
| [show-me-your-work](./show-me-your-work/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/show-me-your-work) | `default` | `515153c` |
| [simplify](./simplify/SKILL.md) | [brianlovin/agent-config](https://github.com/brianlovin/agent-config/tree/1a9819ebf3fee811150fc76cbe177ea4e5f747ff/skills/simplify) | `default` | `1a9819e` |
| [spec-to-code-compliance](./spec-to-code-compliance/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/spec-to-code-compliance/skills/spec-to-code-compliance) | `default` | `c8b8821` |
| [stageshow](./stageshow/SKILL.md) | [benjitaylor/skills](https://github.com/benjitaylor/skills/tree/299140fafd08df55a9c234e610c3f64af3f45531/stageshow) | `default` | `299140f` |
| [statechart](./statechart/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/statechart) | `default` | `515153c` |
| [supply-chain-risk-auditor](./supply-chain-risk-auditor/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/supply-chain-risk-auditor/skills/supply-chain-risk-auditor) | `default` | `c8b8821` |
| [swarm](./swarm/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/swarm) | `default` | `515153c` |
| [tdd](./tdd/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/tdd) | `default` | `515153c` |
| [teach](./teach/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/teach) | `default` | `515153c` |
| [technical-writing](./technical-writing/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/technical-writing) | `default` | `515153c` |
| [thermo-nuclear-code-quality-review](./thermo-nuclear-code-quality-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/thermo-nuclear-code-quality-review) | `default` | `515153c` |
| [typescript-best-practices](./typescript-best-practices/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/typescript-best-practices) | `default` | `515153c` |
| [unslop](./unslop/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/unslop) | `default` | `515153c` |
| [weekly-review](./weekly-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/weekly-review) | `default` | `515153c` |
| [what-did-i-get-done](./what-did-i-get-done/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/what-did-i-get-done) | `default` | `515153c` |
| [why](./why/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/pstack/skills/why) | `default` | `515153c` |
| [workflow-from-chats](./workflow-from-chats/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins/tree/515153c48278e228906827ef27ff4b20584603b8/cursor-team-kit/skills/workflow-from-chats) | `default` | `515153c` |
| [write-swift](./write-swift/SKILL.md) | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/3ee2f065beba5b627beba0217d79d17b9c2a8423/skills/write-swift) | `default` | `3ee2f06` |
| [writing-for-agents](./writing-for-agents/SKILL.md) | [mattpocock/skills](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581/skills/productivity/writing-for-agents) | `default` | `558baad` |
| [writing-lean-proofs](./writing-lean-proofs/SKILL.md) | [trailofbits/skills](https://github.com/trailofbits/skills/tree/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/plugins/writing-lean-proofs/skills/writing-lean-proofs) | `default` | `c8b8821` |
| [yomiyasu](./yomiyasu/SKILL.md) | [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu/tree/c39bffbcac7461f8d93c4f7c0c379d691ad947bc/skills/yomiyasu) | `default` | `c39bffb` |

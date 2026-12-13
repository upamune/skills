# 外部スキルの vendor 管理

出所と commit pin は `external-skills.json` が正。操作は repo ルートで行う。

| 作業 | コマンド |
| --- | --- |
| 候補を見る | `bun scripts/external.ts add <owner/repo> --list` |
| 追加 | `bun scripts/external.ts add <owner/repo> <skill>...` |
| ref / パスを指定 | `bun scripts/external.ts add <owner/repo> <skill> --ref <ref> --path <path>` |
| gist を追加 | `bun scripts/external.ts add https://gist.github.com/<user>/<id>` |
| 更新 | `bun scripts/external.ts sync [<skill>...]` |
| pin のまま再取得 | `bun scripts/external.ts sync [<skill>...] --frozen` |
| 削除 | `bun scripts/external.ts remove <skill>...` |
| 一覧 | `bun scripts/external.ts list` |

skill 名省略時は対話選択。TTY がない場合は名前を指定する。GitHub の tree URL も使える。gist はルートに `SKILL.md` が必要で、1 スキルなら自動選択される。

`add` / `sync` / `remove` は `skills/external/README.md` と `SKILLS.md` も再生成する。manifest の名前・pin、実ディレクトリ、生成一覧が一致し、取得差分が意図した内容なら完了。特に description と invocation policy の変化を見る。

一時 checkout は `core.autocrlf=false` をそのリポジトリだけに設定する。利用者のグローバル設定が `true` でも、Markdown や JS は上流 blob の改行のままになる。上流の `.gitattributes` は適用されたままなので、`*.cmd text eol=crlf` のような指定は残る。

外部スキルを独自に修正する場合は fork への出所変更か、自作バケットへの別名コピーを選ぶ。同期時に消える手修正や、依頼されていない一括更新・削除を行わない。再適用する差分だけは下のローカル override に載せる。

## ローカル override

`skills/external/` への手修正は `sync` で消える。残したい差分は `scripts/external-overrides.ts` に置き、`add` / `sync` がコピー直後へ再適用する。対象スキルは一時ディレクトリで差分を当て、成功してから `skills/external/<name>/` を置き換える。アンカーが上流と一致しない場合は失敗し、置き換えない。

- emilkowalski/skills の各スキルには上流の LICENSE を同梱する。Matt 版の `prototype` を保つため、`add emilkowalski/skills prototype` は `emil-prototype` として取り込む。以後の更新は `sync emil-prototype ask-emil`。上流のパスは `skills/prototype` のまま、frontmatter と `ask-emil` の案内を揃える。
- trailofbits/skills の各スキルには CC BY-SA 4.0 の LICENSE を同梱する。writing-lean-proofs は elan / lake / Mathlib を導入せず `lake update` もしない。spec-to-code-compliance は同梱されない slash command を取りに行かない。mutation-testing は mewt / muton を導入しない。differential-review は `~/.claude` や Desktop にレポートを書かない。sharp-edges と agentic-actions-auditor は参照の破壊的な例やペイロードを実行しない。supply-chain-risk-auditor は gh トークンをコレクタ以外へ渡さず、不足ツールを導入しない。
- impeccable: Apache-2.0 で再配布するため、上流リポジトリ直下の `LICENSE` と `NOTICE.md` をスキルディレクトリへ同梱する。同梱の `scripts/modern-screenshot.umd.js` は modern-screenshot 4.7.0 の `dist/index.js` とバイト一致するときだけ、その版の MIT `LICENSE` を `scripts/modern-screenshot.LICENSE` として添える。Windows ランチャーは作業ディレクトリと相対パスを検索せず、`curl.exe` と `certutil.exe` は `%SystemRoot%\System32` だけを使う。名前付きサブエージェントが未登録のときは `reference/degraded/` に分岐する。audit と critique の保存コマンドは `IMPECCABLE_NO_TELEMETRY=1` を付けてローカルだけにし、アカウントへの同期は利用者が明示したときだけ行う。`add` / `sync` がコピー直後に再適用する。スキル側に `LICENSE` または `NOTICE.md` があれば、そちらの内容を残す。
- archify: 更新確認を既定で止める。`finalize` / `deliver` と `scripts/check-update.mjs` は `ARCHIFY_UPDATE_CHECK=1` のときだけ `https://tt-a1i.github.io/archify/skill-updates/archify/stable.json` を GET する。`ARCHIFY_UPDATE_CHECK_DISABLED=1` はオプトインより優先する。オプトイン時の通知は、新しい版があることまでで、リモート manifest の `summary` や文面は出さず、自己更新は案内しない。グローバルな agent ルールファイル（`~/.claude/CLAUDE.md` など）への書き込みも案内もしない。上流の `updatesDisabled()`、`startDeliveryUpdateCheck`、通知文、または SKILL.md の該当箇所が変わったら、override のアンカーを合わせてから `bun scripts/external.ts sync archify --frozen` する。上流の更新確認テストは変数未設定で通信する前提なので、このツリーでは失敗する。
- quint-co/quint: `quint-lang`、`quint-modeling`、`quint-verification` に上流の Apache-2.0 `LICENSE` を同梱する。`quint-lang` はグローバルな `npm i -g` を実行せず、Apalache をダウンロードする `quint verify` は利用者の同意まで走らせない。`quint-verification` は Lean、Veil、Apalache をダウンロードするプローブを、そのダウンロードへの同意まで走らせない。上流のインストール節、Apalache の文、Veil の文、またはプローブの入口が変わったら、override のアンカーを合わせてから `bun scripts/external.ts sync quint-lang quint-modeling quint-verification --frozen` する。
- quint-execute-spec: `quint-co/quint-llm-kit` の Apache-2.0 `LICENSE` を同梱する。Quint のインストールと、Apalache をダウンロードする `quint verify` は利用者の同意まで走らせない。`quint typecheck`、`quint test`、`quint run` はそのダウンロードを始めない。上流の該当文が変わったら、override のアンカーを合わせてから `bun scripts/external.ts sync quint-execute-spec --frozen` する。
- property-based-testing: LICENSE 同梱は trailofbits/skills 共通の規則に任せ、本文は改変しない。

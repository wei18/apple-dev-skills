# apple-dev-skills

> Claude Codeを使ってiOSとAppleエコシステムのアプリをvibe codingするためのスキル集
> ——そして、それらを作り上げるagentを操るためのスキル集でもある。
>
> 言語：[English](README.md) · [繁體中文](README.zh-Hant.md) · [简体中文](README.zh-Hans.md) · [日本語](README.ja.md)

apple-dev-skillsは、**iOS 26 / macOS 26を下限**とした新規（greenfield）アプリを、アイデアから
App Storeへのリリースまで導く個人開発者や小規模チームのための**マーケットプレイス**です。
ファーストパーティのスキルは大きく二つに分かれています。作っているものそのものを担う
**Apple/Swift**スキルと、**harness engineering**スキル（Claude Code自体の操り方——ディスパッチ、
レビュー、リリース）です。どのスキルも実際にリリースまで漕ぎ着けた実戦のエピソードに裏打ち
された、立場のある既定値であり、一貫性ゲートによって守られています。あわせて、他に類を
見ない**外部**スキルプラグインを**参照という形で集約**し——ここでは書かず、リンクと著者
クレジットのみで——決してコピーせずに並べています。

## クイックスタート

> スキルは頼んだ内容から自動的にトリガーされます——インストールしたら、あとはタスクを
> 説明するだけです。

Claude Codeのsession内で実行します。

```
/plugin marketplace add wei18/apple-dev-skills
/plugin install apple-dev-skills@apple-dev-skills          # 28 Apple/Swift skills
/plugin install collaboration-skills@apple-dev-skills      # 13 harness-engineering skills
```

インストールするたびに詳細ペインが開きます——**User**スコープを選んでください。形式は
`plugin@marketplace`で、このmarketplaceはたまたま最初のpluginと同じ名前です。

インストール結果に`Run /reload-plugins to activate.`と表示された場合、Claude Codeが自動的に
実行します。次のメッセージで会話を再読み込みすると警告された場合は、`/reload-plugins --force`
を実行してください。

どちらか一方でも両方でもインストール可能です。外部プラグインも同じ方法でインストールできます。
例：`/plugin install swiftui-expert@apple-dev-skills`。

あとはやりたいことを説明するだけです。

- *「新しいiOSアプリを始めたい」* → `apple-platform-targets`が最低デプロイターゲットを決め、
  続けてパッケージ構成、言語モード、テストのベースラインへと順に引き継ぎます。
- *「App Reviewでguideline 5.1.2に引っかかった」* → `app-store-review-rejections`がそのガイド
  ラインを該当する修正方法にマッピングします。

特定のスキルを強制的に呼び出すにはスラッシュコマンドを使います：
`/apple-dev-skills:swift6-concurrency`。`/skills`でインストール済みのスキル一覧と、それぞれが
どのプラグイン由来かを確認できます。

> 両方のプラグインをインストールすると、ファーストパーティの説明文が全41件——5,000
> トークン超——読み込まれます。これはデフォルトの1%スキル一覧予算（200kコンテキストモデルで
> 2,000トークン）の約3倍で、外部プラグインを含めない数字です。スキル一覧の予算はcontext
> windowの1%です（1Mコンテキストモデルなら約10,000トークンで、ファーストパーティの2プラグインだけなら
> 収まります——ただし外部プラグインや自分のスキルも同じ予算を共有します）。溢れると、Claude Codeは呼び出し頻度が低いスキルから順に説明文を落とし
> ます。実際には、まだ呼び出し履歴のない新しくインストールしたスキルがそれに当たりがちです。`/doctor`で一覧のコストを確認し、
> 厳しければ`skillListingBudgetFraction`（例：200kコンテキストモデルなら`0.04`——この41件の名前と説明文だけで`0.03`をわずかに超えます）を上げるか、使わないpluginを
> `/plugin`から無効化してください。

## カタログ

- **Spec**（仕様策定）のフロー → `spec-phase-orchestration`
- プロジェクトを**Bootstrap**（起動） → `apple-platform-targets`
- UIを**Build**（構築） → `swiftui-navigation-architecture`
- **Test**（テスト） → `swift-testing-baseline`
- **Ship**（出荷） → `asc-api-automation`
- **Operate**（運用） → `apple-three-piece-analytics`

完全な索引は以下の表を参照してください。

### apple-dev-skills（28）—— Apple/Swift

| Skill | 一言でいうと |
|---|---|
| `swift6-concurrency` | Swift 6言語モード + 完全なconcurrencyチェック；デフォルトのactor isolationは`MainActor`、`nonisolated` / actorへ跨る箇所のみSendableが必要 |
| `apple-platform-targets` | デフォルトはiOS 26 / macOS 26、Xcode 26.x；既存ユーザーが旧バージョンの場合のみiOS 18 / macOS 15（または17 / 14）へ下げる |
| `swiftpm-modularization` | 単一Package、マルチtarget、薄いApp、DI composition root、テストは1対1 |
| `swift-testing-baseline` | swift-testing + pointfreeco snapshot；protocol fake；厳格/寛容なsnapshotゲート |
| `xcode-cloud-single-track-ci` | シングルトラックのXcode Cloud；PR / Main / Release / Periodic；merge前のPR CI |
| `local-archive-export-upload` | Xcode Cloudが使えない場合のローカル`xcodebuild archive` → export → `altool`によるTestFlightアップロード |
| `mise-tool-management` | miseでCLIツールのバージョンを固定（swiftlint、xcbeautify…）——ローカル開発とCIで同じバージョンを使う |
| `oslog-logger-defaults` | デフォルトのlogging設定：Apple純正の`os.Logger`、サードパーティ不使用、opt-inしない限りログ値はprivate |
| `apple-three-piece-analytics` | App Store Connect (ASC) Analytics + MetricKit + Game Center；サードパーティトラッキング不使用；PrivacyInfoは必須 |
| `telemetry-facade-pattern` | `observe(event)` 呼び出し1つをOSLog / tracking / Game Centerの各sinkへファンアウト。MetricKitのpayloadは逆にイベントとして流し込む——呼び出し側を変えずにsinkを差し替えられる |
| `ai-translated-localization` | デフォルトで7言語；AI翻訳フロー；`Localizable.xcstrings`；網羅性ゲート |
| `ios-accessibility-engineering` | SwiftUIとUIKitにおけるVoiceOver / Dynamic Type / タップ領域 / Reduce Motion；WCAG 2.2 |
| `swift-dependency-injection` | テストのためにサービスを差し替え可能にする——protocol注入 + composition root（environment vs constructor、`@TaskLocal`、Sendable） |
| `ios-performance-engineering` | Instruments / xctrace / hang-hitch予算 / 起動 / メモリ / バイナリサイズ / MetricKit |
| `apple-public-repo-security` | 公開iOS/macOS repoのための三重防御 + rotate-firstな漏洩対応SOP |
| `build-time-secret-injection` | xcconfig + Info.plist `$()` + `Bundle.main`——バイナリには含めつつdiffには出さないID管理 |
| `storekit2-iap-defaults` | StoreKit 2の非消耗型IAPデフォルト；bridge protocolのテストシーム、entitlements、restore |
| `monetization-sdk-integration` | マネタイズSDKの追加／アップグレード／監査；`import`を単一のbridgeファイルに隔離 |
| `app-store-review-rejections` | 無料 + 広告 + IAP + CloudKit + Game Center (GC)におけるApp Review却下パターンの診断と事前対策 |
| `asc-api-automation` | `.p8`からES256 JWTを生成 + curlでASC REST APIを叩く——TestFlight、metadata、審査提出、レポート；fastlane不使用 |
| `swiftui-interaction-footguns` | 純粋なコードレビューでは見逃されがちな既知のSwiftUIインタラクションバグ |
| `swiftui-navigation-architecture` | SwiftUI向けの型付きルートナビゲーション——`@Observable`router一つ、`NavigationStack`、ディープリンク、macOSフォールバックも対応済み |
| `ios-design-mockup` | specから単一HTMLファイルのiOSデザインモックアップを生成——iPhoneフレーム + トークン |
| `interactive-simulator-ux-audit` | `idb`（tap/describe/screenshot）で起動中のSimulatorを操作し、スナップショットでは見つからないナビゲーション／モーダル／safe-areaのバグを検出 |
| `simulator-runtime-verification` | Simulator上でpushトークン、Universal Links、Keychain、事前投入した`UserDefaults`、アップグレードインストールを検証し、偽の結果を生む罠を避ける |
| `parallel-agent-xcode-hygiene` | 複数のエージェントが1台のMacを共有：自前のsimulatorをUDIDで指定、worktreeごとのDerivedData、負荷と空き容量のゲート、`df`でクリーンアップを証明 |
| `host-driven-xcuitest-e2e` | Tuist経由でアプリを起動しXCUITest E2Eを実行——専用scheme配線 + macOSウィンドウ座標でのクリック操作 |
| `cloudkit-schema-source-of-truth` | バージョン管理された`.ckdb` + `cktool`によるDevelopmentへのexport／validate／import；ProductionはConsoleのみのユーザー管理ゲート |

#### エージェント

このpluginはsubagentも同梱しています。独自のcontextで動き、EditとWriteのツールを持たず、
ファイルを変更しないよう指示されています。指摘を報告するだけです。レビューの依頼に合えばClaudeが委任します。名前で
呼び出すこともできます：Agentツールの`subagent_type`に`apple-dev-skills:swift-staff-reviewer`を
指定するか、プロンプトに`@agent-apple-dev-skills:swift-staff-reviewer`と書きます。

| エージェント | 一言でいうと |
|---|---|
| `swift-staff-reviewer` | Staffレベルで Swift/iOS の diff をレビュー —— concurrency、ライフサイクル、プラットフォームAPIの誤用、エラー処理、設計；指摘1件につき1行、重大度付き |

### collaboration-skills（13）—— harness engineering：ディスパッチ、レビュー、リリース

| Skill | 一言でいうと |
|---|---|
| `spec-phase-orchestration` | 実装前のドキュメントパイプライン；セクションごとの承認 |
| `subagent-review-cycles` | Leader / Developer / Code-Reviewerのトライアド；ラウンド数と却下の基準 |
| `leader-developer-handoff-contract` | sub-agentへのディスパッチ時に必須の6要素 |
| `agent-impl-notes-log`† | sub-agentタスク進行中のリアルタイムimpl-notes——意思決定、逸脱、未解決の疑問 |
| `subagent-conflict-detection` | 新しいsub-agentの作業対象が進行中のworktreeと重複していないか確認 |
| `methodology-pattern-extractor`† | 会議記録から3回以上繰り返されるパターンを抽出 |
| `session-to-meeting-log`† | Claude Codeのsessionを会議記録にまとめる；逐語録ではなく要約 |
| `pr-diff-verification` | push／PR作成前に`git show --stat --summary HEAD`がcommitの主張と一致することを確認 |
| `backlog-routing-by-topic`† | 散発的なアイデアをトピックごとに対応するspecファイルの§Backlogへ振り分け |
| `claude-skill-plugin-packaging` | Claude Codeスキルの配布／インストール——depth-1ルール、plugin + marketplace、プロジェクト単位で固定インストール、参照による集約 |
| `skill-authoring-patterns` | `superpowers:writing-skills`の上に重なるApple/Swiftカタログ層——routerの説明文、bookendセクション、二層のreferences、エビデンスベースのCR |
| `github-contribution-workflow` | gh-CLIによるコントリビューションループ——PR、issue、GitHubファイル操作、secrets；規約 |
| `github-repo-settings-baseline` | 新規または既存のrepoの設定を同系統のrepoの基準に合わせる——mergeオプション、rulesets、アクセス権；参照repoの現状を読み、差分を出し、適用し、読み戻して確認 |

† `spec-phase-orchestration`のドキュメント構成（`design.md` / `plan.md` / `meetings/`）を前提とします。

### 外部プラグイン集約（7）—— 参照によるクレジット付き集約

ここに掲載されているだけで、**ここで書かれたものではありません**——それぞれ著者自身のrepoから
インストールされ（最新版が手に入ります）、著者名を完全にクレジットしています。**集約であって、
我が物にすることではありません**：MIT互換で重複のないプラグインのみを、本当にギャップがある
場合に限って掲載します——このチェックは掲載する時点で一度だけ行われ、上流のcommitのたびに
再審査するわけではないため、外部プラグインの範囲やライセンスは掲載後に変わることがあります
（`caveman`はすでに変わっています）。外部プラグインは幅広い**リファレンス**です——「これが
APIです、Xはこう作ります」。ファーストパーティのスキルはより狭く、トピックごとに立場のある
デフォルト値が一つだけあります（iOS 26を下限に、単一Package、swift-testing + snapshot、
OSLogのみ、避けるべき既知の実行時バグ）。トピックが重なる箇所でも、両者は重複ではなく、
答える詳細度のレベルが違うだけです。

| Plugin | 作者 | 対象範囲 |
|---|---|---|
| [`apple-skills`](https://github.com/Prisma-Labs-Dev/apple-skills) | Prisma Labs (vabole), MIT | 幅広いAppleフレームワーク——SwiftUI、SwiftData、App Intents、WidgetKit、StoreKit、HealthKit、`apple-aso`、`hig`……に加え、SwiftUIパフォーマンス監査ガイドも収録。`ios-performance-engineering`のInstruments / MetricKit計測と相補的。さらに`xcuitest`も収録（このカタログのSimulator／XCUITestスキルとの役割分担は下記参照）。一部のスキルは`disabled-skills/`に置かれており、リポジトリには残るもののagentには読み込まれません |
| [`swiftui-expert`](https://github.com/AvdLee/SwiftUI-Agent-Skill) | Antoine van der Lee (MIT) | SwiftUIパターン、Swift Charts、Liquid Glass、Instrumentsツールチェーン |
| [`swiftui-pro`](https://github.com/twostraws/SwiftUI-Agent-Skill) | Paul Hudson (MIT) | SwiftUIの落とし穴、非推奨APIのウォッチリスト、iOS 26 / Liquid Glass |
| [`caveman`](https://github.com/JuliusBrussee/caveman) | JuliusBrussee (Apache-2.0) | 超圧縮されたコミュニケーションモード——出力トークンを約65%削減（著者による計測）。`SessionStart`／`UserPromptSubmit`フックを追加インストール（PATH上に`node`が必要、毎回のプロンプトで実行）（汎用的なagentの振る舞い） |
| [`ponytail`](https://github.com/DietrichGebert/ponytail) | DietrichGebert (MIT) | 「怠け者のシニア開発者」モード——最もシンプルで最短の解法を強制する（汎用的なagentの振る舞い） |
| [`i-have-adhd`](https://github.com/ayghri/i-have-adhd) | Ayoub G. (MIT) | 常時ONのADHDフレンドリーな出力モード——番号付きステップ、毎ターン状態を再掲示（汎用的なagentの振る舞い） |
| [`xcode-build-skill`](https://github.com/pzep1/xcode-build-skill) | pz (MIT) | `xcodebuild`/`xcrun simctl` CLIチートシート——scheme → simulator → build → install → launch → screenshot |

`caveman`のライセンス：3.0.0以降はrepo全体がApache-2.0です。それ以前のリリースはskillsがMIT、engineがBSL-1.1でした。
`caveman`はその後22スキルからなるスイートへと成長しました。そのうち4つ（`caveman-discover`、
`caveman-manage`、`caveman-evidence-review`、`caveman-setup`）は、著者自身がホストする商用
サービスCaveman Cloudについて説明したものです。

`i-have-adhd`は`caveman`（トークン圧縮）や`ponytail`（解法の単純化）とは異なり、構造を
形作ります。

`xcode-build-skill`（`xcodebuild`/`simctl`のループ）はCLIリファレンスです。
`interactive-simulator-ux-audit`は探索的な監査のために`idb`を操作し、`host-driven-xcuitest-e2e`はCI向けにTuist schemeを配線します——
`apple-skills:xcuitest`はそれが前提とするAPIリファレンスです。

`apple-skills`は`vabole`の個人アカウントから`Prisma-Labs-Dev`organizationへ移管されました。
この表には移管後のrepoを掲載しています。

## 他のインストール方法

（Aは上記のクイックスタートです。）

### B —— チーム向けの固定バージョン

`.claude/settings.json`でmarketplaceをリリース済みのtagに直接固定できます——submoduleは
不要です：

```json
{
  "extraKnownMarketplaces": {
    "apple-dev-skills": {
      "source": { "source": "github", "repo": "wei18/apple-dev-skills", "ref": "v2.2.0" }
    }
  },
  "enabledPlugins": {
    "apple-dev-skills@apple-dev-skills": true,
    "collaboration-skills@apple-dev-skills": true
  }
}
```

これをcommitしておけば、コラボレーターがそのプロジェクトフォルダを信頼した時点で、追加の
確認なしに自動的にこのmarketplaceが使えるようになります。2つのファーストパーティプラグイン
は相対パスのエントリなので、この時点でインストール済みです。外部プラグインはGitHubソース
のため、`enabledPlugins`は他の人には自動インストールされません——各コラボレーターは、
Claude Codeが表示する`claude plugin install …`の行を一度実行する必要があります。

### C —— `npx skills`（フラット、プラグイン不使用）

```bash
npx skills add wei18/apple-dev-skills --list
npx skills add wei18/apple-dev-skills --skill swift6-concurrency
```

> **経路Cには集約された外部プラグインは含まれません。** `npx skills`はこのrepoの
> `marketplace.json` / `plugin.json`を読み込みますが、ローカルで宣言されたスキルのパスしか
> 辿りません。外部プラグインのリモートの`github` / `git-subdir`ソースは取得しません。その
> ため上記のコマンドは41のファーストパーティスキルしかインストールしません——7つの外部
> プラグインは黙って読み飛ばされます。カタログ全体（外部プラグインを含め、著者のrepoから
> 取得）をフラットにインストールするには：

```bash
scripts/install-flat.sh -g          # user-level; drop -g for project-level
scripts/install-flat.sh --dry-run   # preview the `npx skills add` commands
```

経路Cはスキルのみをインストールします。`swift-staff-reviewer`エージェントを使うには、plugin（AまたはB）をインストールしてください。

## コントリビューション

貢献する方法は3つあります：外部プラグインを**集約する**、ファーストパーティのスキルを
**追加する**、または現場のフィールドノートを**報告する**——詳しくは
[CONTRIBUTING.md](CONTRIBUTING.md)を参照してください。

## 由来

ファーストパーティのスキルは[`wei18/Sudoku`](https://github.com/wei18/Sudoku)の
`.claude/skills/`から抽出・汎用化されたものです——spec-first、AIのLeader/Developerによって
作られ実際にリリースされたApple platformゲームのポートフォリオです——それに加えて、公開
されているApple / WCAG / Swiftの標準についてのオリジナルの解説を組み合わせています。集約
された外部プラグインは、あくまでその著者自身の作品であり、ここでは参照という形でのみ
紹介しています。このrepoの2プラグイン構成を生み出した設計specと計画は元々
`docs/superpowers/`にありました——現在は廃止され、git履歴として保存されています。
`git log -- docs/`で見つけることができます。MIT——[LICENSE](LICENSE)を参照してください。

<!-- src-sha: 03b19d1df7b9d8603ccc128d48f394f2cce36f37 -->

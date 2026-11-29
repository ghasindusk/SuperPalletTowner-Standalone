<img src="docs/images/logo.png" width="128" align="right" alt="超マサラ人のアイコン">

# 超マサラ人（Super Pallet Towner）

**Cobblemon 向けのアドオンです。** 手持ちポケモンのタイプから最大3つを選ぶと、トレーナーとポケモンが互いに力を分け合います。

- **Cobblemon だけで遊ぶ場合：** すべてのプレイヤーが下の能力を使えます。NeoOrigins は必要ありません。
- **NeoOrigins も入れる場合（NeoForge）：** NeoOrigins のビーストテイマー（Monster Tamer）を置き換えるオリジン「超マサラ人」になります。このオリジンを選んだプレイヤーが能力を使えます。
- **Fabric：** Fabric 版もあります。NeoOrigins なしの NeoForge 版と同じく、すべてのプレイヤーが能力を使えます。

Minecraft 1.21.1 / NeoForge または Fabric・バージョン 1.3.5・[English](README.md)

![砂浜でピカチュウ・ヒトカゲ・ゼニガメを出し、HUD にほのお・みず・でんきの共鳴が表示されている](docs/images/gameplay.png)

*Cobblemon だけ（NeoOrigins なし）の環境。手持ちのほのお・みず・でんきが共鳴中（右下の HUD）。*

## 能力

| 能力 | 内容 |
|---|---|
| **タイプ共鳴** | 元気な手持ちポケモンのタイプから最大3つを選ぶ。移動速度・攻撃速度・採掘速度・防具・炎の無効化など、タイプごとの恩恵を受ける |
| **ポケモンへの返礼** | 選んだタイプを持つ手持ちポケモンにも効果が届く。主に Minecraft の Mob との戦闘が対象で、通常のポケモン同士のバトルには原則として影響しない |
| **共鳴リンクと重奏** | 選んだタイプのうち2つまたは3つをリンクすると、組み合わせの効果が発動する。名前付きのリンクが24種類あり、それ以外の組み合わせでも小さな標準効果がある |
| **トレーナーの素質** | 捕獲率 +3% |
| **仲間が倒れた時** | 手持ちが全員瀕死になると、安全なリスポーン地点へ帰還し、手持ちが回復する。手持ちが0匹のときは発動しない |

効果にはそれぞれ上限があり、他の MOD と組み合わせても強くなりすぎないようにしています。

## タイプ共鳴画面

「タイプ共鳴を開く」キー（初期設定は **Y**。操作設定で変えられます）で開きます。タイプの選択、効果の確認、リンクの設定ができます。

![共鳴の効果](docs/images/resonance_effects.png)
![共鳴リンク](docs/images/resonance_links.png)

### キー設定（初期設定）

| キー | できること |
|---|---|
| **Y** | タイプ共鳴画面を開きます。操作設定では「**超マサラ人**」の欄の「**タイプ共鳴を開く**」です。 |

Y は Minecraft・Cobblemon・NeoOrigins では使われていません。ほかのアドオンが同じキーを使うことがあります（例：Cobblemon Raid Dens はレイドの承諾に Y を使います）。キーが重なると操作設定で赤く表示されるので、どちらかを別のキーに変えてください。1.2.0 より前はこのキーが未割り当てでした。すでに自分でキーを設定している人は、その設定のままです。

タイプ共鳴画面の中：

| キー | できること |
|---|---|
| クリック | タイプを追加／外す（リンクのタブではリンクを適用／解除） |
| 1～3 | その共鳴枠を外す（HUD タブ以外） |
| Tab | 次のタブ（Shift＋Tab で前のタブ） |
| Enter | 完了（画面を閉じる）。テンキーの Enter でも同じ |
| Shift（押している間） | カーソルのタイプの詳しい説明（返礼・条件） |
| Esc | 画面を閉じる |

### 名前付きのリンク

| 2タイプ | リンク | 3タイプ | 重奏 |
|---|---|---|---|
| いわ＋はがね | 鉱脈共鳴 | ほのお＋いわ＋はがね | 匠の神炉 |
| ほのお＋はがね | 鍛造共鳴 | こおり＋いわ＋じめん | 絶対防壁 |
| ほのお＋いわ | マグマ共鳴 | ドラゴン＋ほのお＋ひこう | 紅蓮竜翔 |
| みず＋くさ | 生命水脈 | フェアリー＋くさ＋みず | 生命讃歌 |
| こおり＋みず | 凍土親水 | あく＋ゴースト＋エスパー | 深淵幻影 |
| むし＋くさ | 豊穣共鳴 | フェアリー＋ライト＋エスパー \* | 聖光重奏 |
| でんき＋はがね | 電磁誘導 | エア＋でんき＋ひこう \* | 天嵐駆動 |
| あく＋ゴースト | 深淵潜航 | でんき＋サウンド＋はがね \* | 共鳴機関 |
| ドラゴン＋かくとう | 覇王共鳴 | | |
| エスパー＋フェアリー | 霊光結界 | | |
| ノーマル＋かくとう | 練気共鳴 | | |
| エア＋ひこう \* | 噴流共鳴 | | |
| エア＋でんき \* | 雷雲共鳴 | | |
| フェアリー＋ライト \* | 光輝共鳴 | | |
| でんき＋サウンド \* | 増幅共鳴 | | |
| サウンド＋はがね \* | 響鋼共鳴 | | |

\* エア・ライト・サウンドは、他の Cobblemon 系 MOD が追加するタイプです。それらの MOD を入れている場合にだけ表示されます。

## アイコン

オリジンには専用のアイコン「トレーナーの紋章」（赤白の帽子をかぶったボール）を使っています。`/give @s super_pallet_towner:trainer_emblem` でアイテムとして入手することもできます。

## HUD

画面の隅の小さな HUD に、共鳴中のタイプとリンクが表示されます。位置と大きさはタイプ共鳴画面の「HUD」タブで変えられます（NeoOrigins がある場合は、その HUD 編集画面からも変えられます）。新しいタイプのポップイン、リンク発動時に広がるリング、リンクを流れる光などのアニメーションがあり、クライアント設定（`hudAnimations`）、または NeoOrigins がある場合は HUD 編集画面でオフにできます。

![HUD](docs/images/hud.png)

## 必要な MOD

クライアントとサーバーの両方に入れてください。ローダーに合った jar を使います。

| | NeoForge 版 | Fabric 版 |
|---|---|---|
| jar | `super_pallet_towner-neoforge-1.3.5.jar` | `super_pallet_towner-fabric-1.3.5.jar` |
| ローダー（Minecraft 1.21.1） | NeoForge 21.1.251 以降の 21.1.x | Fabric Loader 0.17.2 以降 ＋ Fabric API 0.116.6 以降 |
| Cobblemon | 1.8.1 – 1.8.4（NeoForge 版） | 1.8.1 – 1.8.4（Fabric 版） |
| NeoOrigins | 任意、2.2.29 以降（2.2.42 まで確認済み） | 使えません |

NeoForge では、Kotlin for Forge が Cobblemon に必要です。NeoOrigins を入れる場合は 2.2.29 以降にしてください。この MOD は NeoOrigins のメインのオリジン一覧を、2.2.42 のものを元にした一覧に置き換えます。NeoOrigins の新しい版でこの一覧が変わった場合、この MOD を更新するまで、新しく追加されたオリジンが出ないことがあります。

## 導入

1. ワールドをバックアップします。
2. [Releases](https://github.com/ghasindusk/SuperPalletTowner-Standalone/releases) から、ローダーに合った jar（`super_pallet_towner-neoforge-1.3.5.jar` または `super_pallet_towner-fabric-1.3.5.jar`）をダウンロードし、`mods` に入れます。
3. **Y** キー（タイプ共鳴を開く）でタイプを選びます。キーは操作設定で変えられます。
4. NeoOrigins がある場合のみ：オリジン選択画面で「超マサラ人」を選びます。ビーストテイマーを選んでいたプレイヤーは、自動で超マサラ人に移ります。

### NeoOrigins なしの場合（Fabric も同じ）

すべてのプレイヤーが超マサラ人になります。全員を対象外にしたいときは、`config/super_pallet_towner-common.toml` の `allPlayersWithoutNeoOrigins = false` にします。エスパータイプの「オリジン能力のクールダウン短縮」だけは NeoOrigins の能力が対象なので、NeoOrigins がないと効果がありません。

Fabric 版では、HUD はホットバーのすぐ上ではなく、バニラの HUD の後に描かれます。

### NeoOrigins ありの場合

オリジンのデータは jar に入っているので、データパックは別に必要ありません。ビーストテイマーを置き換えるために NeoOrigins のメインのオリジン一覧を上書きしているため、同じ一覧を上書きする他のアドオンとは競合することがあります。

![NeoOrigins のオリジン選択画面の超マサラ人](docs/images/origin_select.png)

## 確認状況

- 自動テスト：168件すべて成功（NeoOrigins を参照するのが専用のクラスだけであることの確認を含む）
- ゲーム内：オリジン選択画面、タイプ共鳴画面、HUD を確認済み
- 1.2.0 を NeoOrigins なし（NeoForge、Cobblemon、Kotlin for Forge だけ）で確認：専用サーバーがエラーなしで起動・停止。ゲーム内でタイプ共鳴画面が開き、スロットが有効になり、HUD が表示される
- 1.2.0 を NeoOrigins 2.2.30 ありで確認：専用サーバーがエラーなしで起動し、オリジンを読み込む
- 専用サーバーで動作確認済み（1.1.1より前の版にあったサーバークラッシュは修正済み）
- 1.3.5（NeoOrigins の版の上限なし）を Cobblemon 1.8.4・NeoOrigins 2.2.42 で確認：専用サーバーは Fabric・NeoForge（NeoOrigins あり・なし）ともこの MOD 由来のエラーなしで起動。2.2.42 より新しい NeoOrigins ではまだ確認していません
- 1.3.4 を Cobblemon 1.8.4・NeoOrigins 2.2.42 で確認：専用サーバーは Fabric・NeoForge（NeoOrigins あり・なし）ともこの MOD 由来のエラーなしで起動。NeoOrigins 2.2.42 のゲーム内で、オリジンと保存したタイプを持つプレイヤーがワールドに入るとはがね・いわの効果がかかることを確認。1.3.3 は NeoOrigins 2.2.42 では起動しない
- 1.3.3 を Cobblemon 1.8.4・NeoOrigins 2.2.32 で確認：専用サーバーは Fabric・NeoForge（NeoOrigins あり・なし）ともこの MOD 由来のエラーなしで起動。ゲーム内で、オリジンと保存したタイプを持つプレイヤーがワールドに入ると共鳴の効果がかかることを確認（NeoForge＋NeoOrigins でははがね・いわ、Fabric ではノーマル）。1.3.2 は NeoOrigins 2.2.32 では起動しない
- 1.3.1 を Cobblemon 1.8.3 で確認：専用サーバーは Fabric・NeoForge（NeoOrigins あり・なし）とも 1.8.2 のときと同じく起動。両ローダーのゲーム内で、Y キーの画面、保存したタイプの有効化、ほのおの炎ダメージ無効を確認。Fabric ではノーマルの移動速度、フェアリーの毒短縮、Cobblemon のサマリー画面のタイプアイコンの光も確認
- 1.3.0 Fabric 版（Fabric Loader 0.17.2、Fabric API 0.116.7、Cobblemon 1.8.2）：専用サーバーがこの MOD 由来のエラーなしで起動。ゲーム内で、Y キーでタイプ共鳴画面が開く、スロットの有効化、HUD の表示、ワールドに入り直しても選んだタイプが残る、ノーマルで移動速度が上がる、ほのおで炎ダメージを受けない、フェアリーで毒の時間が短くなる、を確認
- 1.3.0 NeoForge 版：専用サーバーが NeoOrigins あり・なしとも 1.2.0 と同じく起動
- NeoOrigins のオリジン一覧を上書きする他のアドオンとの併用は未確認

不具合は [Issues](https://github.com/ghasindusk/SuperPalletTowner-Standalone/issues) へお願いします。

## ビルド

Java 21 が必要です。ソースは `common`（共通部分。ローダーの API が混ざらないよう、素の Minecraft だけでコンパイル）、`neoforge`、`fabric` の3つに分かれています。

1. NeoForge 版 Cobblemon 1.8.4 と NeoOrigins 2.2.42 の jar を `libs/` に、Fabric 版 Cobblemon 1.8.4 の jar を `downloads_cobblemon_1.8.4/`（版は `gradle.properties` の `cobblemon_version`） に置きます（コンパイル時のみ使い、同梱はしません。実行時の NeoOrigins は任意のままです）。
2. `gradlew build` を実行します。jar は `neoforge/build/libs/` と `fabric/build/libs/` にできます。

## 支援

超マサラ人を気に入っていただけたら、[Ko-fi](https://ko-fi.com/ghasindusk) から開発を支援していただけます。支援は任意で、MOD はこれからも無料です。

## ライセンス

MIT。非公式のファン制作物で、Cobblemon・NeoOrigins の開発者による承認は受けていません。これらの MOD の素材は含んでいません。詳しくは [THIRD_PARTY.md](THIRD_PARTY.md) を見てください。

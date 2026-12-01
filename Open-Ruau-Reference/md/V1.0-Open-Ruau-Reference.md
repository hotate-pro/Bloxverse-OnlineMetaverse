# BloxVerse — Luau 言語 & Studio (Web IDE) 完全技術リファレンス

> [!IMPORTANT]
> 本ドキュメントは **BloxVerse** プラットフォーム上で動作する **独自実装 Luau 仮想マシン (VM)**、**Roblox 互換 DataModel エンジン API**、**3D物理・描画・音響仕様**、および **BloxVerse Studio (Web IDE)** の完全仕様書です。人間による開発リファレンスとしてはもちろん、**他の生成AI（ChatGPT / Claude / Gemini 等）にそのまま渡すことで、100%動作互換の Luau スクリプトやワールドデータを生成させるための厳密仕様書**として設計されています。

---

## 1. AI・開発者向け最重要ルール（エンジン実行モデルと制約）

他のAIにスクリプトを生成させる際、一般的な本家 Roblox との微妙な差異でエラーを出さないよう、以下の**10の鉄則**を厳守してください。

1. **自動実行されるスクリプトの配置場所**:
   - ゲーム開始時（本番 Play または Studio の `Play (F5)` / `Run (F8)`）に自動実行されるのは、`Disabled == false` の **`Script`** および **`LocalScript`** のうち、以下の配下にあるものです：
     - `game:GetService("ServerScriptService")`（推奨：ゲーム全体ロジック）
     - `workspace`（推奨：個別ギミックパーツの子スクリプト `script.Parent`）
     - `game:GetService("StarterPlayer")` / `StarterPlayerScripts`
     - `game:GetService("StarterPack")` 内の `Tool` の子スクリプト（プレイヤーのホットバーに複製された時点で自動起動）
   - **`ModuleScript`** は単体では自動実行されず、`require(moduleScript)` で呼び出された際に1度評価され結果がキャッシュされます。
2. **無限ループ防止バジェット（150,000 ステップ制限）**:
   - 1回の同期実行フレームで `150,000` ASTステップを超えると、ブラウザフリーズ防止のため `Script timeout: exhausted allowed execution time (missing task.wait() in loop?)` エラーで強制停止します。
   - `while true do ... end` や長時間のポーリングループ内では **必ず `task.wait()`（最低16ms待機）** を入れてください。
3. **真偽値（Truthiness）は本家 Luau 準拠**:
   - 偽（falsy）と判定されるのは **`false`** と **`nil`** のみです。**数値の `0` や空文字列 `""` は真（truthy）** です。
4. **プレイヤーキャラクター (`player.Character`) の構造**:
   - スポーン時、`workspace` 直下にプレイヤー名の `Model` が生成されます。
   - その子要素は **`Humanoid`** と **`HumanoidRootPart`**（`Part`, `Size = Vector3.new(2, 2, 1)`）です（※ `Head`, `Torso` 等の6部位メッシュと帽子・顔は WebGL2 レンダラーが `HumanoidRootPart` の座標から直接関節描画するため、`Character` の `Instance` 子要素としては存在しません。位置取得・テレポート・速度付与は必ず **`HumanoidRootPart`** に対して行ってください）。
   - 座標基準：`HumanoidRootPart.Position` が腰（中心）位置で、足裏は `Y - 3.0`、頭頂部は `Y + 2.3`（全高約 `5.3` studs）です。
5. **プレイヤーのジャンプ・ノックバック付与方法**:
   - `BodyVelocity` や `LinearVelocity` インスタンスは存在しません。代わりに **`HumanoidRootPart.Velocity = Vector3.new(vx, vy, vz)`** を直接代入してください（物理エンジンが毎フレーム読み取ってジャンプ台やノックバックとして反映します）。
6. **2D 画面 UI (`ScreenGui`) の更新方法**:
   - 本家 Roblox の `player.PlayerGui` への複製方式ではなく、**`game:GetService("StarterGui")` 直下の `ScreenGui` がそのまま全プレイヤーの画面 HUD にリアルタイム描画**されます。
   - スクリプトから UI テキストを書き換える際は、`StarterGui:FindFirstChild("MyHud").MyLabel.Text = "Score: 10"` のように `StarterGui` 内のインスタンスを直接変更してください。
7. **3D 頭上看板 (`BillboardGui`) の構造**:
   - `BasePart` の子として `BillboardGui` を置き、さらにその子として **`TextLabel`** を1つ配置すると、パーツ上方に `TextLabel.Text` が常時3D投影表示されます。
8. **移動床（Moving Platform）とコンベアベルト**:
   - `Anchored = true` のパーツを `TweenService` または `RunService.Heartbeat` で `Position` / `CFrame` 更新すると、上に乗っているプレイヤーも自動的に追従移動します。
   - `Anchored = true` のパーツに `part.Velocity = Vector3.new(0, 0, 15)` を設定すると、上に乗ったプレイヤーや非固定パーツを運ぶ**コンベアベルト**として機能します。
9. **物理演算パーツ（Unanchored Part）**:
   - `part.Anchored = false` にすると重力（`workspace.Gravity = 196.2`）に従って落下・衝突し、`Shape = Enum.PartType.Ball` の場合は高い反発係数（バウンド）を持ちます。
10. **メソッド呼び出し記法（`:` と `.`）**:
    - `Instance`・サービス・`Vector3`・`CFrame`・`Color3`・`RBXScriptSignal`・`Tween` のメソッドはすべて第1引数に `self` を受け取るため、**必ずコロン記法 `obj:Method(...)`** で呼び出してください（コンストラクタ `Instance.new`, `Vector3.new`, `CFrame.Angles`, `Color3.fromRGB`, `BrickColor.new`, `TweenInfo.new` 等はドット記法 `.` です）。

---

## 2. アーキテクチャ概要図

```mermaid
flowchart TD
    Studio["BloxVerse Studio (Web IDE)"] -->|"Save / Publish (JSON)"| DB[("SQLite DataModel Store")]
    Studio -->|"Upload .mp3/.wav/.obj"| Assets[("public/uploads/")]
    DB -->|"Load Place"| DM["GameDataModel (Instance Tree)"]
    Assets --> Renderer["WebGL2 Shadow & Material Renderer"]
    Assets --> Audio["WorkspaceSoundController (2D/3D Audio)"]
    Luau["Luau Lexer -> Parser -> Async VM"] <-->|"Properties / Methods / Signals"| DM
    DM <--> Physics["PhysicsWorld (OBB / Wedge / Seat / Dynamic Parts)"]
    DM --> Renderer
    DM --> Audio
```

---

## 3. Luau 言語仕様（対応構文・演算子・型システム）

BloxVerse は Lua 5.1 ベースではなく、**Roblox 独自の Luau 構文仕様**をネイティブに字句解析・構文解析して実行します。

### 3.1 リテラルとコメント
| 機能 | 記法例 | 備考 |
| :--- | :--- | :--- |
| 行コメント / ブロックコメント | `-- comment` / `--[[ multi ]]` / `--[=[ nested ]=]` | `--!strict`, `--!nonstrict`, `--!native` プラグマ記述可 |
| 数値リテラル | `42`, `3.14`, `1e-5`, `1_000_000`, `0xFF_00`, `0b1010_0101` | アンダースコア区切り、16進数 `0x`、2進数 `0b` 対応 |
| 通常の文字列 | `"hello\n"`, `'world'`, `[[複数行文字列]]`, `\x41`, `\u{3042}` | 標準エスケープシーケンス完全対応 |
| **補間文字列 (String Interpolation)** | `` `Hello {player.Name}, coins = {coins + 10}!` `` | バッククォート `` ` `` 内で `{式}` を自動 `tostring` 展開（`\{` でエスケープ） |

### 3.2 演算子と優先順位（高い順）
1. べき乗: `^`（右結合）
2. 単項演算子: `not`, `#`（文字列長・テーブル配列長）, `-`（数値反転および `-Vector3`）
3. 乗除余: `*`, `/`, **`//`（Luau 整数床除算）**, `%`（Lua 床剰余）
4. 加減算: `+`, `-`（`Vector3`, `Vector2`, `CFrame`, `UDim2` のオーバーロード対応）
5. 文字列連結: `..`（右結合）
6. 比較演算子: `<`, `>`, `<=`, `>=`, `~=`, `==`
7. 論理積: `and`（短絡評価）
8. 論理和: `or`（短絡評価）

### 3.3 Luau 拡張構文
```lua
-- 1. 複合代入演算子 (+=, -=, *=, /=, //=, %=, ^=, ..=)
score += 10
part.Position += Vector3.new(0, 2, 0)
part.Orientation += Vector3.new(0, 90 * dt, 0)
msg ..= "!"

-- 2. インライン if-then-else 式（三項演算子相当）
local rank: string = if score >= 100 then "S" elseif score >= 50 then "A" else "B"

-- 3. ループ内の continue 文 と break 文
for i = 1, 10 do
    if i % 2 == 0 then
        continue
    end
    if i > 7 then
        break
    end
    print(i)
end

-- 4. 一般化イテレーション（pairs / ipairs なしでテーブルを直接 for-in 可能）
for index, child in workspace:GetChildren() do
    print(index, child.Name)
end

-- 5. 漸進的型注釈 (Gradual Type Annotations) と型アサーション (::)
type PlayerStats = { Coins: number, Stage: number? }
export type Handler<T> = (item: T, dt: number) -> boolean

local pad = workspace:WaitForChild("Pad") :: BasePart
local function boost(target: BasePart, power: number?): Vector3
    local p = power or 50
    return Vector3.new(0, p, 0)
end
```
> **備考**: 型注釈（`: Type`, `:: Type`, `type Alias = ...`, ジェネリクス `<T>`, ユニオン `A | B`, 交差 `A & B`, オプショナル `T?`, `typeof(expr)`）はパーサーで完全検証され、実行時にはオーバーヘッドゼロで評価されます。

---

## 4. Luau 標準ライブラリ & グローバル関数一覧

### 4.1 基本グローバル関数
| 関数 / 変数 | 説明 |
| :--- | :--- |
| `_VERSION` | `"Luau"` |
| `_G` | 同一ランタイム内の全スクリプト間で共有されるグローバル `table` |
| `print(...)` | Studio の Output に白色（info）で出力（特定の達成ログはチャット System 通知にも連携） |
| `warn(...)` | Studio の Output に黄色（warn）で出力 |
| `error(message)` | 実行時エラーを送出しスクリプト／コルーチンを中断（Output に赤色で行番号付き表示） |
| `assert(cond, msg?)` | `cond` が偽なら `msg` でエラー送出、真なら `cond` を返す |
| `type(v)` | 基本型名を返す（`"nil"`, `"boolean"`, `"number"`, `"string"`, `"function"`, `"table"`, `"userdata"`） |
| `typeof(v)` | Roblox 拡張型名を返す（`"Instance"`, `"Vector3"`, `"Vector2"`, `"CFrame"`, `"Color3"`, `"BrickColor"`, `"UDim"`, `"UDim2"`, `"TweenInfo"`, `"Enum"`, `"EnumItem"`, `"RBXScriptSignal"`, `"RBXScriptConnection"`, `"RaycastResult"` 等） |
| `tostring(v)` / `tonumber(v, base?)` | 文字列変換 / 数値変換（変換不可時は `nil`） |
| `select(indexOrHash, ...)` | `"#"` で可変長引数の個数、数値 `i` で `i` 番目以降の多値返却 |
| `pairs(t)` / `ipairs(t)` / `next(t, k?)` | テーブル反復子 |
| `unpack(t, i?, j?)` | テーブル要素の多値展開 |
| `pcall(fn, ...)` / `xpcall(fn, errHandler, ...)` | 非同期（`task.wait` 含む）関数にも対応した保護呼び出し。`ok, resultOrErr` を返す |
| `setmetatable(t, mt)` / `getmetatable(t)` | メタテーブル設定・取得（`__index`, `__newindex`, `__tostring`, `__call`, `__add`, `__sub`, `__mul`, `__div`, `__pow`, `__mod` 対応） |
| `rawget(t, k)` / `rawset(t, k, v)` / `rawequal(a, b)` / `rawlen(v)` | メタメソッドを介さない直接テーブル操作 |
| `require(moduleScript)` | `ModuleScript` を実行して返り値を取得（キャッシュあり） |
| `tick()` / `time()` / `elapsedTime()` | `tick()` は UNIX 秒（小数付き）、`time()` / `elapsedTime()` は起動後経過秒数 |

### 4.2 `task` ライブラリ（非同期スケジューラ）
| 関数 | 説明 |
| :--- | :--- |
| `task.wait(seconds?: number): (number, number)` | 指定秒数（省略時約1フレーム `0.016s`）待機し、`実測経過秒数, 総経過秒数` を返す |
| `task.spawn(fn, ...): ThreadHandle` | 新しい非同期スレッドで即座に `fn(...)` を起動 |
| `task.defer(fn, ...): ThreadHandle` | 次のティックで `fn(...)` を非同期実行 |
| `task.delay(seconds: number, fn, ...): ThreadHandle` | `seconds` 秒後に `fn(...)` を実行 |
| `task.cancel(handle)` | `spawn` / `defer` / `delay` の未完了ハンドルをキャンセル |
| ※レガシー互換グローバル | `wait(sec?)`, `spawn(fn)`, `delay(sec, fn)` も利用可能 |

### 4.3 `math` / `table` / `string` / `bit32` / `os` / `coroutine`
- **`math`**: `pi`, `huge`, `abs`, `acos`, `asin`, `atan`, `atan2`, `ceil`, **`clamp(x, min, max)`**, `cos`, `cosh`, `deg`, `exp`, `floor`, `fmod`, **`lerp(a, b, t)`**, `log`, `log10`, `max`, `min`, `modf`, **`noise(x, y?, z?)`（3D Perlin ノイズ）**, `pow`, `rad`, `random(m?, n?)`, `randomseed`, **`round(x)`**, **`sign(x)`**, `sin`, `sinh`, `sqrt`, `tan`, `tanh`
- **`table`**: `create(count, value?)`, `insert(t, [pos,] val)`, `remove(t, pos?)`, `find(t, needle, init?)`, `clear(t)`, `clone(t)`, `freeze(t)`, `isfrozen(t)`, `concat(t, sep?, i?, j?)`, `sort(t, comp?)`, `pack(...)`, `unpack(t, i?, j?)`
- **`string`**: `len`, `upper`, `lower`, `reverse`, `rep(s, n, sep?)`, `sub(s, i, j?)`, `byte(s, i?, j?)`, `char(...)`, **`split(s, sep?)`**, `format(fmt, ...)`（`%s, %q, %d, %i, %0Nd, %.Nf, %x, %X, %o, %%`）, `find`, `match`, `gmatch`, `gsub`（Lua パターン `%a, %d, %l, %u, %w, %s, %p` 対応）
- **`bit32`**: `band`, `bor`, `bxor`, `bnot`, `btest`, `lshift`, `rshift`, `arshift`
- **`os`**: `os.clock()`, `os.time()`, `os.difftime(t2, t1)`, `os.date()`
- **`coroutine`**: `create`, `resume`, `status`, `wrap`, `yield`

---

## 5. Roblox データ型（DataTypes）と列挙型（`Enum`）

### 5.1 `Vector3` / `Vector2` / `UDim2`
- **`Vector3`**:
  - コンストラクタ・定数: `Vector3.new(x?, y?, z?)`, `Vector3.zero`, `Vector3.one`, `Vector3.xAxis`, `Vector3.yAxis`, `Vector3.zAxis`
  - プロパティ: `.X`, `.Y`, `.Z`（小文字 `.x`, `.y`, `.z` も読取可）, `.Magnitude`, `.Unit`
  - 演算子: `v1 + v2`, `v1 - v2`, `v1 * v2`, `v * num`, `num * v`, `v / num`, `v1 / v2`, `-v`, `v1 == v2`
  - メソッド: `v1:Lerp(v2, alpha)`, `v1:Dot(v2)`, `v1:Cross(v2)`
- **`Vector2`**: `Vector2.new(x?, y?)`, `Vector2.zero`, `Vector2.one`, `.X`, `.Y`, `.Magnitude`, `+`, `-`, `*`
- **`UDim2`**（2D GUI 座標・サイズ指定）:
  - コンストラクタ: `UDim2.new(xScale, xOffset, yScale, yOffset)`, `UDim2.fromScale(xs, ys)`, `UDim2.fromOffset(xo, yo)`
  - プロパティ・メソッド: `.X.Scale`, `.X.Offset`, `.Y.Scale`, `.Y.Offset`, `u1 + u2`, `u1:Lerp(u2, alpha)`

### 5.2 `CFrame`（3次元位置＋3×3回転行列）
- **コンストラクタ・定数**:
  - `CFrame.new()` / `CFrame.identity`
  - `CFrame.new(x, y, z)` / `CFrame.new(posVec3)`
  - `CFrame.new(posVec3, lookAtVec3)` / `CFrame.lookAt(atVec3, lookVec3, upVec3?)`
  - `CFrame.Angles(rxRad, ryRad, rzRad)`（ラジアン指定！角度から変換する場合は `math.rad(deg)` を使用）
  - `CFrame.fromEulerAnglesXYZ(rx, ry, rz)` / `CFrame.fromEulerAnglesYXZ(rx, ry, rz)` / `CFrame.fromOrientation(rx, ry, rz)`
- **プロパティ**: `.Position`（または `.p`）, `.X`, `.Y`, `.Z`, `.LookVector`（前方 `-Z` 単位ベクトル）, `.RightVector`（右方 `+X`）, `.UpVector`（上方 `+Y`）
- **演算子・メソッド**:
  - `cf1 * cf2`（CFrame 合成）, `cf * vec3`（ローカル座標をワールド座標へ変換）, `cf + vec3`, `cf - vec3`
  - `cf:Inverse()`, `cf:ToWorldSpace(cf2)`, `cf:PointToWorldSpace(vec3)`, `cf:Lerp(goalCF, alpha)`

### 5.3 `Color3` & `BrickColor`
- **`Color3`**:
  - コンストラクタ: `Color3.new(r, g, b)`（`0..1`）, `Color3.fromRGB(r, g, b)`（`0..255`）, `Color3.fromHSV(h, s, v)`（`0..1`）, `Color3.fromHex("#FF8800")`
  - プロパティ・メソッド: `.R`, `.G`, `.B`, `c:Lerp(goalColor, alpha)`, `c:ToHex()`
- **`BrickColor`**:
  - コンストラクタ: `BrickColor.new("Bright red")`, `BrickColor.Random()`, `BrickColor.Red()`, `BrickColor.Blue()`, `BrickColor.Green()`, `BrickColor.Yellow()`, `BrickColor.White()`, `BrickColor.Black()`
  - プロパティ: `.Name`, `.Color`（対応する `Color3`）
  - **全35色の公式対応 `BrickColor` 名一覧**:
    `Institutional white`, `White`, `Light stone grey`, `Medium stone grey`, `Dark stone grey`, `Black`, `Really black`, `Bright red`, `Really red`, `Crimson`, `Neon orange`, `Bright orange`, `Bright yellow`, `New Yeller`, `Gold`, `Brick yellow`, `Sand yellow`, `Burlap`, `Reddish brown`, `Lime green`, `Bright green`, `Br. yellowish green`, `Shamrock`, `Mint`, `Toothpaste`, `Cyan`, `Pastel Blue`, `Electric blue`, `Bright blue`, `Really blue`, `Storm blue`, `Royal purple`, `Alder`, `Hot pink`, `Pink`

### 5.4 `TweenInfo` / `RaycastParams` / `RBXScriptSignal`
- **`TweenInfo.new(time?, easingStyle?, easingDirection?, repeatCount?, reverses?, delayTime?)`**:
  - `repeatCount` に `-1` を指定すると無限ループ再生、`reverses = true` で往復アニメーションになります。
- **`RaycastParams.new()`**:
  - `.FilterDescendantsInstances = { charModel }`（除外するインスタンス配列）, `.FilterType = Enum.RaycastFilterType.Exclude`
- **`RBXScriptSignal`（イベントオブジェクト）**:
  - `signal:Connect(callback): RBXScriptConnection`（解除は `conn:Disconnect()`, 状態確認は `conn.Connected`）
  - `signal:Once(callback): RBXScriptConnection`（1回だけ発火して自動切断）
  - `signal:Wait()`（次の発火までコルーチンを待機し、イベント引数を返す）

### 5.5 対応 `Enum` 一覧
- **`Enum.PartType`**: `Block`, `Ball`, `Cylinder`, `Wedge`, `CornerWedge`
- **`Enum.Material`**: `Plastic`, `SmoothPlastic`, `Neon`, `Wood`, `WoodPlanks`, `Slate`, `Concrete`, `Brick`, `Granite`, `Metal`, `DiamondPlate`, `CorrodedMetal`, `Grass`, `Sand`, `Ice`, `Glass`, `ForceField`, `Water`
- **`Enum.SurfaceType`**: `Smooth`, `Studs`, `Inlet`, `Weld`, `Hinge`
- **`Enum.EasingStyle`**: `Linear`, `Sine`, `Back`, `Quad`, `Quart`, `Quint`, `Bounce`, `Elastic`, `Exponential`, `Circular`, `Cubic`
- **`Enum.EasingDirection`**: `In`, `Out`, `InOut`
- **`Enum.RaycastFilterType`**: `Exclude`, `Include`, `Blacklist`, `Whitelist`
- **`Enum.KeyCode`**: `W`, `A`, `S`, `D`, `E`, `F`, `Q`, `R`, `Space`, `LeftShift`, `RightShift`, `One`, `Two`, `Three`, `Four`, `Five`, `Return`, `Escape`, `Up`, `Down`, `Left`, `Right`
- **`Enum.UserInputType`**: `MouseButton1`, `MouseButton2`, `Touch`, `Keyboard`, `MouseMovement`
- **`Enum.HumanoidStateType`**: `Running`, `Jumping`, `Freefall`, `Seated`, `Dead`, `Climbing`

---

## 6. DataModel サービスと全 `Instance` クラス仕様

### 6.1 全 `Instance` 共通のプロパティ・メソッド・イベント
`Instance.new(className, optionalParent)` で生成されるすべてのオブジェクトは以下の共通機能を持ちます（存在しないプロパティ名でアクセスすると、自動的にその名前の最初の子要素 `FindFirstChild` を探索します）。

- **共通プロパティ**: `Name: string`, `ClassName: string`（読取専用）, `Parent: Instance?`
- **共通メソッド**:
  - `:IsA(className: string): boolean`（継承関係を考慮して判定。例: `SpawnLocation:IsA("BasePart") == true`）
  - `:FindFirstChild(name: string, recursive?: boolean): Instance?`
  - `:FindFirstChildOfClass(className: string): Instance?`
  - `:FindFirstChildWhichIsA(className: string, recursive?: boolean): Instance?`
  - `:FindFirstAncestor(name: string): Instance?` / `:FindFirstAncestorWhichIsA(className: string): Instance?`
  - `:WaitForChild(name: string, timeoutSec?: number): Instance?`
  - `:GetChildren(): { Instance }` / `:GetDescendants(): { Instance }`
  - `:Clone(): Instance` / `:Destroy()` / `:ClearAllChildren()` / `:GetFullName(): string`
  - `:GetAttribute(key: string): any` / `:SetAttribute(key: string, val: any)` / `:GetAttributes(): { [string]: any }`
  - `:GetPropertyChangedSignal(propName: string): RBXScriptSignal`
- **共通イベント (`RBXScriptSignal`)**:
  - `Changed(propName)`, `ChildAdded(child)`, `ChildRemoved(child)`, `DescendantAdded(desc)`, `Destroying()`

### 6.2 サービス一覧（`game:GetService("...")`）
| サービス名 | 主なプロパティ・メソッド・イベント |
| :--- | :--- |
| **`Workspace`** (`workspace`) | `Gravity: number` (`196.2`), `FallenPartsDestroyHeight: number` (`-120`), `:Raycast(origin: Vector3, direction: Vector3, params?: RaycastParams): RaycastResult?`（戻り値は `.Instance`, `.Position`, `.Normal`, `.Distance`, `.Material` を持つ） |
| **`Players`** | `LocalPlayer: Player`, `RespawnTime: number` (`2.5`), `:GetPlayers(): { Player }`, `:GetPlayerFromCharacter(model): Player?`, イベント: `PlayerAdded(player)`, `PlayerRemoving(player)` |
| **`Lighting`** | `ClockTime: number` (`0..24` 太陽・夕焼け・星空と連動), `Brightness: number` (`2.0`), `Ambient: Color3`, `FogStart: number`, `FogEnd: number`, `FogColor: Color3` |
| **`RunService`** | イベント: `Heartbeat(dt)`, `Stepped(time, dt)`, `RenderStepped(dt)` / メソッド: `:IsStudio()`, `:IsClient()`, `:IsServer()` |
| **`TweenService`** | `:Create(instance: Instance, tweenInfo: TweenInfo, goalTable: table): Tween`（`Tween` は `:Play()`, `:Pause()`, `:Cancel()`, イベント `.Completed` を持つ。`number`, `Vector3`, `Color3`, `CFrame`, `UDim2` を補間可能） |
| **`UserInputService`** | `:IsKeyDown(Enum.KeyCode.E): boolean`, イベント: `InputBegan(inputObj, processed)`, `InputEnded(inputObj, processed)`, `JumpRequest()` |
| **`Debris`** | `:AddItem(instance: Instance, lifetimeSeconds?: number)`（指定秒数後に自動 `:Destroy()`） |
| **`ReplicatedStorage`** / **`ServerScriptService`** / **`StarterGui`** / **`StarterPack`** / **`StarterPlayer`** / **`SoundService`** | コンテナサービス（`SoundService.MasterVolume` 等） |

### 6.3 生成・配置可能なクラス別リファレンス

| クラス名（継承元） | 固有プロパティ | 固有メソッド・イベント・挙動 |
| :--- | :--- | :--- |
| **`Part`** (`BasePart`) | `Position: Vector3`, `Size: Vector3`, `Orientation: Vector3` (度), `CFrame: CFrame`, `Color: Color3`, `BrickColor: BrickColor`, `Material: string`, `Shape: string` (`"Block" \| "Ball" \| "Cylinder" \| "Wedge"`), `Transparency: number` (`0..1`), `Reflectance: number` (`0..1`), `Anchored: boolean`, `CanCollide: boolean`, `CastShadow: boolean`, `TopSurface: string` (`"Studs" \| "Smooth"`), `Locked: boolean`, `Velocity: Vector3` | イベント: `Touched(otherPart)`, `TouchEnded(otherPart)`（※ `CanCollide = false` のトリガー領域でも `Touched` は発火します） |
| **`WedgePart`** (`BasePart`) | `BasePart` と同一（既定 `Shape = "Wedge"`） | `+Z` 下端から `-Z` 上端へ向かって登るスロープ衝突判定を持つ |
| **`SpawnLocation`** (`Part`) | `Part` と同一 | スポーン紋章が上面に描画され、プレイヤーの初期出現・リスポーン地点になる |
| **`Seat`** (`BasePart`) | `BasePart` 全属性 ＋ `Disabled: boolean` (`false`), `Occupant: Humanoid?`（読取） | プレイヤーが触れると自動で90度着席姿勢で座り、移動・回転する `Seat` にも追従。ジャンプで離席。メソッド `:Sit(humanoid)` で強制着席も可能 |
| **`MeshPart`** (`BasePart`) | `BasePart` 全属性 ＋ `MeshId: string`（`.obj` の URL 例: `"/uploads/mesh_xxx.obj"` または `"/assets/meshes/crystal_gem.obj"`） | Wavefront `.obj` を自動正規化して `Size` スタッド寸法・指定 `Color` / `Material`・影付きで描画 |
| **`Sound`** (`Instance`) | `SoundId: string`（`.mp3/.wav/.ogg` URL）, `Volume: number` (`0..4`), `PlaybackSpeed: number` (`0.2..4`), `Looped: boolean`, `Playing: boolean`, `IsPlaying: boolean`, `RollOffMaxDistance: number` (`90`), `RollOffMinDistance: number` (`8`) | メソッド: `:Play()`, `:Stop()`, `:Pause()`, `:Resume()` / イベント: `Ended(soundId)`。`BasePart` の子なら3D距離減衰、`Workspace` 直下なら全体2D BGMとして再生 |
| **`Model`** (`PVInstance`) / **`Folder`** (`Instance`) | `Name`, `Parent` | `Model` は `:MoveTo(vec3)` および `:PivotTo(cframe)` で配下の全 `BasePart` を一括平行移動可能 |
| **`Player`** (`Instance`) | `UserId: number`, `DisplayName: string`, `Character: Model?` | イベント: `CharacterAdded(charModel)`, `Chatted(message)`。子に `Folder` 名 `"leaderstats"` を作り `IntValue` 等を入れると右上のリーダーボードに自動表示！ |
| **`Humanoid`** (`Instance`) | `Health: number` (`100`), `MaxHealth: number` (`100`), `WalkSpeed: number` (`16`), `JumpPower: number` (`50`), `Sit: boolean`, `SeatPart: Seat?` | メソッド: `:TakeDamage(amount)` / イベント: `Died()`, `HealthChanged(newHealth)`, `Jumping(active)`, `Seated(active, seatPart)` |
| **`Tool`** (`Model`) | `ToolTip: string`, `CanBeDropped: boolean` | `StarterPack` に入れると画面下部ホットバー（`1`〜`9`キー）に表示。子に `Part` 名 `"Handle"` を置くと右手に描画。イベント: `Equipped()`, `Unequipped()`, `Activated()`（装備中クリック/タップ時） |
| **`ClickDetector`** (`Instance`) | `MaxActivationDistance: number` (`32`) | `BasePart` の子に配置。プレイヤーがパーツをクリック/タップすると `MouseClick(player)` が発火 |
| **`ProximityPrompt`** (`Instance`) | `ActionText: string`, `ObjectText: string`, `KeyboardKeyCode: string` (`"E"`), `MaxActivationDistance: number` (`12`), `Enabled: boolean` | `BasePart` の子に配置。近づくと3D空間に `[E]` ボタンUIが出現し、押すと `Triggered(player)` が発火 |
| **`PointLight`** (`Instance`) | `Color: Color3`, `Brightness: number` (`2.0`), `Range: number` (`16`), `Enabled: boolean` | `BasePart` の子に配置すると周囲を照らすリアルタイム点光源（シーン内最大8灯） |
| **`ParticleEmitter`** (`Instance`) | `Color: Color3`, `Rate: number` (`20`), `Lifetime: number` (`1.5`), `Speed: number` (`8`), `Size: number` (`0.45`), `Enabled: boolean` | `BasePart` の子に配置すると3Dネオンパーティクルを放出 |
| **`Explosion`** (`Instance`) | `Position: Vector3`, `BlastRadius: number` (`14`), `BlastPressure: number` | `Parent = workspace` にした瞬間、指定座標に爆発パーティクルを発生させる（`Debris:AddItem(exp, 2)` 併用推奨） |
| **`BillboardGui`** (`Instance`) | `StudsOffset: Vector3` (`0, 3, 0`), `Enabled: boolean` | `BasePart` の子に置き、さらに子に `TextLabel` を入れるとパーツ頭上に常時テキスト表示 |
| **`ScreenGui`** / **`Frame`** / **`TextLabel`** / **`TextButton`** | `Position: UDim2`, `Size: UDim2`, `BackgroundColor3: Color3`, `BackgroundTransparency: number`, `Text: string`, `TextColor3: Color3`, `TextSize: number`, `Visible: boolean` | `StarterGui` 内の `ScreenGui` 配下に配置。`TextButton` はクリック時に `MouseButton1Click()` / `Activated()` イベントが発火 |
| **`IntValue` / `NumberValue` / `StringValue` / `BoolValue` / `ObjectValue`** | `Value: number \| string \| boolean \| Instance?` | `ValueBase` 派生クラス。`leaderstats` のスコア管理やスクリプト間データ共有に使用 |
| **`RemoteEvent`** / **`BindableEvent`** | — | `RemoteEvent`: `:FireServer(...)`, `:FireClient(plr, ...)`, `:FireAllClients(...)`, `OnServerEvent`, `OnClientEvent` / `BindableEvent`: `:Fire(...)`, `Event` |

---

## 7. BloxVerse Studio (Web IDE) 操作・機能リファレンス

### 7.1 画面構成（5ペイン・ドック構造）
1. **上部リボンツールバー (Ribbon Bar)**:
   - **履歴・編集**: `Undo (Ctrl+Z)`, `Redo (Ctrl+Y)`, `複製 (Ctrl+D)`, `削除 (Delete / Backspace)`
   - **3D ギズモツール**: `Select`（選択枠のみ）、`Move`（XYZ 3軸矢印ドラッグ移動）、`Scale`（6面ハンドル拡縮）、`Rotate`（3軸リング回転）＋ **グリッドスナップ設定**（`Move` スタッド刻み / `Rot` 角度刻み）
   - **ワンクリック挿入 & インポーター**:
     - 基本形状: `Block`, `Sphere`, `Wedge`, `Cylinder`
     - **`🪑 Seat`**: 座れるブロックをカメラ前方に即座に配置
     - **`📦 OBJ読込`**: ローカルの `.obj` 3Dファイルをサーバーへアップロードし、アスペクト比を維持した `MeshPart` を自動生成
     - **`🎵 音声追加`**: ローカルの `.mp3` / `.wav` / `.ogg` / `.m4a` 等をアップロードし、`Sound` インスタンスとして配置（選択中のパーツがあれば3D音源としてその子に、なければ `Workspace` 全体BGMとして配置）
     - **`📜 Luau Script`**: 選択中のパーツまたは `ServerScriptService` に Luau スクリプトを追加しエディタを開く
   - **外観・物理クイック変更**: 35色 `BrickColor` ポップオーバー、`Material` セレクタ、`⚓ Anchor` 固定切替、`📦 Group`（`Model` 化）
   - **シミュレーション制御**:
     - **`▶ Play (F5)`**: 現在の編集状態をスナップショット保存し、自キャラをスポーンさせて全 Luau スクリプト・物理・音響を実機テスト
     - **`▶▶ Run (F8)`**: 自キャラを出さずフリーカメラのまま物理演算と Luau スクリプトのみを実行
     - **`⏹ Stop (Shift+F5)`**: 全コルーチンと音声を停止し、テスト開始前の正確なシーン状態へ自動復元
   - **公開・権限管理**: **`☁ 保存・公開 (Ctrl+S)`**、およびオーナー専用の **`👥 共同編集者`**（他の `@Username` や `User ID` に編集権限を付与・解除）
2. **左ドック — Toolbox**:
   - ワンクリックでスクリプト組み込み済みアセットを配置可能：`Chair (Seat)`, `Park Bench (2 Seats)`, `Jukebox + Sound`, `Crystal Gem (.OBJ)`, `Lava KillBrick`, `Moving Platform`, `Fading Neon Pad`, `Jump Booster`, `Gold Coin`, `Pine Tree`, `Day/Night Luau`
3. **中央ドック — 3D Workspace タブ & マルチタブ Luau エディタ**:
   - **3D 視点操作**: `WASD` / 矢印キー（前後左右）、`E` / `Space`（上昇）、`Q`（下降）、`Shift`（低速微調整）、右ドラッグ（視点回転）、中ドラッグまたは `Shift + 右ドラッグ`（平行移動）、ホイール（ズーム）、`F` キー（選択パーツへフォーカス）、右上 `ViewCube`（Front / Top / Right / Iso）、左下オン・スクリーン `Fly Pad`
   - **Luau コードエディタ**: シンタックスハイライト、行番号、**リアルタイム Luau 構文チェッカー**（入力中に `parseLuau` で構文エラー行・列を即座に表示）、オートコンプリート（`game:`, `Instance.`, `Vector3.`, `CFrame.`, `Color3.`, `BrickColor.`, `Enum.`, `task.`）、定型スニペット挿入ボタン
4. **右ドック — Explorer（上段） & Properties（下段）**:
   - **Explorer**: `DataModel` 全階層のツリー検索・展開、`＋ 追加` モーダルからの全23クラス挿入、スクリプトのダブルクリックによるエディタ起動
   - **Properties**: 選択中オブジェクトのカテゴリ別リアルタイム双方向編集（`Sound` の試聴再生ボタンや `.obj` / 音声差し替えアップロード機能を含む）
5. **下ドック — Output コンソール & Luau Command Bar**:
   - `print` / `warn` / `error` のタイムスタンプ付き色分け出力と、編集中の `DataModel` に対して直接ワンライナー Luau（自動パーツ大量生成ループ等）を実行できる **`Luau >` コマンドバー**を搭載

---

## 8. シリアライズ Place `DataModel` JSON スキーマ仕様

他のAIにワールドデータ JSON 自体を生成・編集させる場合、各ノードは以下の再帰スキーマに従います（数値ベクトル・色・UDim2 は内部 JSON では数値配列で保持されます）。

```json
{
  "id": "part_a1b2c3d4e5",
  "className": "Part",
  "name": "MovingBridge",
  "properties": {
    "Position": [0, 8.5, -24],
    "Size": [10, 1.2, 10],
    "Orientation": [0, 45, 0],
    "Color": [0.15, 0.68, 1.0],
    "BrickColor": "Electric blue",
    "Material": "Neon",
    "Shape": "Block",
    "Transparency": 0,
    "Reflectance": 0,
    "Anchored": true,
    "CanCollide": true,
    "CastShadow": true,
    "TopSurface": "Smooth",
    "Locked": false,
    "Velocity": [0, 0, 0]
  },
  "attributes": {
    "Speed": 12
  },
  "children": [
    {
      "id": "scr_9988776655",
      "className": "Script",
      "name": "BridgeScript",
      "properties": {
        "Source": "local part = script.Parent :: BasePart\nprint(part.Name)\n",
        "Disabled": false
      },
      "attributes": {},
      "children": []
    }
  ]
}
```

---

## 9. AI がそのまま参考にできる実践 Luau スクリプト集

### 例1：リーダーボード＋チェックポイント＋回転トラップ＋勝利サウンド
```lua
--!strict
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local StarterGui = game:GetService("StarterGui")

-- 1. HUD を動的に構築
local gui = Instance.new("ScreenGui", StarterGui)
gui.Name = "GameHud"
local banner = Instance.new("TextLabel", gui)
banner.Size = UDim2.new(0, 380, 0, 36)
banner.Position = UDim2.new(0.5, -190, 0, 12)
banner.BackgroundColor3 = Color3.fromRGB(20, 24, 36)
banner.TextColor3 = Color3.fromRGB(255, 230, 120)
banner.Text = "ゴールを目指してコインを集めよう！"

-- 2. プレイヤー参加時に leaderstats を作成
local function setupPlayer(player: Player)
    local stats = Instance.new("Folder", player)
    stats.Name = "leaderstats"

    local coins = Instance.new("IntValue", stats)
    coins.Name = "Coins"
    coins.Value = 0
end

Players.PlayerAdded:Connect(setupPlayer)
for _, p in Players:GetPlayers() do
    setupPlayer(p)
end

-- 3. 回転するネオン障害物とゴール台を生成
local spinner = Instance.new("Part", workspace)
spinner.Name = "LaserSpinner"
spinner.Size = Vector3.new(18, 1.2, 1.2)
spinner.Position = Vector3.new(0, 3, -18)
spinner.Material = Enum.Material.Neon
spinner.BrickColor = BrickColor.new("Really red")

spinner.Touched:Connect(function(hit: BasePart)
    local hum = hit.Parent and hit.Parent:FindFirstChild("Humanoid") :: Humanoid?
    if hum and hum.Health > 0 then
        hum:TakeDamage(100)
    end
end)

-- 4. 近接プロンプト付きゴール宝箱 + 効果音
local chest = Instance.new("Part", workspace)
chest.Name = "TreasureChest"
chest.Size = Vector3.new(4, 3, 3)
chest.Position = Vector3.new(0, 2, -36)
chest.BrickColor = BrickColor.new("Gold")
chest.Material = Enum.Material.Metal

local winSound = Instance.new("Sound", chest)
winSound.SoundId = "/assets/sounds/blox_adventure_bgm.wav"
winSound.Volume = 1.0

local prompt = Instance.new("ProximityPrompt", chest)
prompt.ObjectText = "黄金の宝箱"
prompt.ActionText = "開けて +100 Coins 獲得"

prompt.Triggered:Connect(function(player: Player)
    winSound:Play()
    local stats = player:FindFirstChild("leaderstats")
    local coins = stats and stats:FindFirstChild("Coins") :: IntValue?
    if coins then
        coins.Value += 100
    end
    banner.Text = `🎉 {player.Name} が宝箱を開けました！ (Total: {coins and coins.Value or 0})`

    local exp = Instance.new("Explosion", workspace)
    exp.Position = chest.Position + Vector3.new(0, 3, 0)
    TweenService:Create(
        chest,
        TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out, 0, true),
        { Size = Vector3.new(5, 4, 4) }
    ):Play()
end)

-- 5. 毎フレーム更新
RunService.Heartbeat:Connect(function(dt: number)
    spinner.Orientation += Vector3.new(0, 90 * dt, 0)
end)
```

### 例2： Studio の `Luau >` コマンドバーで円形スタジアム＆観客席 (`Seat`) を自動生成するワンライナー
```lua
for i = 1, 12 do local a = (i / 12) * math.pi * 2 local s = Instance.new("Seat", workspace) s.Position = Vector3.new(math.cos(a) * 16, 1, math.sin(a) * 16) s.Orientation = Vector3.new(0, math.deg(math.atan2(-math.cos(a), -math.sin(a))), 0) s.BrickColor = BrickColor.Random() end
```

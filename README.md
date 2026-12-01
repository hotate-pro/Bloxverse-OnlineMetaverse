# BloxVerse — Web Roblox Platform & Luau Studio

様々なデバイス（PC・タブレット・スマートフォン）のブラウザ上で動作する、**Roblox** および **Roblox Studio（Luau言語対応）** を忠実に再現したバーチャル空間＆ゲーム制作プラットフォームです。

## 起動方法

ダブルクリックで [start.bat](start.bat) を実行するか、ターミナルで以下を実行してください（すでに起動中の場合は再起動すると最新の変更が反映されます）：

```powershell
python server.py
```

ブラウザで **http://localhost:8080** （同じWi-Fi内のスマホ・タブレットからは `http://<PCのローカルIP>:8080`）を開くとすぐに遊べます。

---

## 主な機能

### 1. 製作者＆許可ユーザー限定のバーチャル空間編集権限
- **厳密な編集アクセス制御**: 各バーチャル空間を **Roblox Studio** で開いて編集・保存できるのは、**その空間の製作者（オーナー）** と **製作者が許可した共同編集者（Collaborators）** のみです。
- **新規ワールド作成**: 「制作・Studio」タブのテンプレートカード（Classic Baseplate / Sky Tower Obby Kit / Tycoon & Cafe Plaza / Lava Survival Kit）をクリックすると、あなたがオーナーの空間が即座に作成され、Studioが開きます。
- **共同編集者の招待・解除**: 自分の作品の「👥 権限管理（共同編集者）」ボタンから、フレンドの `@Username` または `User ID` を追加・解除できます。

### 2. Roblox Studio 視点操作 & インポーター（OBJ / 音声 / Seat）
- **快適な3D視点移動**:
  - `WASD` / 矢印キー: 前後左右へ視点移動（日本語IMEオン時も自動認識）
  - `E` / `Q` キー: 上昇 / 下降（`Shift` キーで低速微調整）
  - 右ドラッグ: 視点回転 / 中ボタンドラッグ（または `Shift + 右ドラッグ`）: 平行移動 / ホイール: ズーム / `F` キー: 選択パーツへフォーカス
  - 画面左下の **オン・スクリーン Fly Pad (`W▲ A◄ S▼ D► Q↓ E↑`)** でもマウス・タッチ操作で移動可能
- **カスタム `.obj` 3Dモデルのアップロード (`MeshPart`)**:
  - Studioリボンの **「📦 OBJ読込」** ボタン（または `MeshPart` の Properties）から任意の `.obj` ファイルをアップロードすると、自動スケーリング＆法線計算された3Dモデルとして空間内に配置・色やマテリアル変更・物理衝突設定が可能です。
- **カスタムオーディオ（`.mp3`, `.wav`, `.ogg`, `.m4a` 等）の再生 (`Sound`)**:
  - Studioリボンの **「🎵 音声追加」** ボタンから好きな音楽・効果音ファイルをアップロードして `Sound` インスタンスとして配置可能。
  - `Workspace` 直下に置けば空間全体のBGMに、`Part` の子として配置すれば **3D距離減衰付きの空間オーディオ** として再生されます。Luauから `sound:Play()`, `sound:Stop()` でも制御可能です。
- **プレイヤーが座れるブロック (`Seat`)**:
  - Studioリボンの **「🪑 Seat」** ボタンやToolboxの「Chair (Seat)」「Park Bench」から配置可能。プレイヤーが触れると90度脚を曲げた着席ポーズで座り、ジャンプ（`Space` / `⤴`）で離席します。Luauの `seat.Occupant` や `humanoid.Seated` イベントにも対応しています。
- **ジャンプ音 & Oof音**:
  - ジャンプ時（通常ジャンプ・離席ジャンプ）の軽快なジャンプ音と、ダメージ撃破・落下時のクラシックな「Oof!」サウンド（44.1kHz PCM WAV）を搭載しています。

### 3. 本格 Luau 言語エンジン搭載
- **Luau固有構文にネイティブ対応**: 漸進的型注釈 (`local part: BasePart = ...`, `function f(x: number): string`, `::`, `type`)、複合代入 (`+=`, `-=`, `*=`, `..=`)、バッククォート文字列補間 (`` `Score: {score}` ``)、インライン `if cond then a else b` 式、`continue` 文、一般化 `for k, v in tbl do` ループ、整数除算 `//`。
- **Roblox Engine API**: `game:GetService(...)`、`Instance.new("Part" | "Seat" | "Sound" | "MeshPart" | ...)`、`Vector3`、`CFrame`、`Color3`、`BrickColor`、`UDim2`、`Enum`、`task.wait` / `task.spawn` / `task.delay`、`Touched`、`ProximityPrompt.Triggered`、`ClickDetector.MouseClick`、`Workspace:Raycast()`。

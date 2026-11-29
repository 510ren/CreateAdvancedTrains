# 類似MOD調査 週次ブリーフ

利用者が添付するMuseの週次調査結果を、このファイルに記録する。CAT要件との比較は[共通13.16](../../整理3/共通方針と責任分担.md#weekly-mod-brief-review)に従う。

## 最新の調査

**2026-11-27付ブリーフ（2026-11-20・2026-11-27の調査）**

- 出典は利用者添付の `cat-differentiation-brief-for-chatgpt.md`。対象環境はMinecraft 1.20.1／Forge／Create 6.0.x。各MODの対象版・対応状況・併用動作は、添付から個別に確認できる範囲が限られる。
- Create Realismは11月26日の更新を報告。新バージョンと変更内容は未確認。Railway Evolutionは11月27日にModrinthのページが見つからなかったとの報告。削除・改名の別は未確認。
- 添付の仮称は単数形の `System`。CAT本文で保存した仮称は [Create: Japanese Advanced Railway Systems](../../整理3/追加構想と文書整備.md#s-13-14)。

| MOD | 添付の類似度 | 添付が報告する比較点・掲載先 |
| --- | --- | --- |
| Create: Managed Railways | 8 | ETCS・PZB、制動曲線、信号、運転台、連結・分離、ダイヤ。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-managed-railways) |
| Create: Station Ahead | 7 | 駅までの自動運転、速度・残距離・残時間・信号待ちのHUD。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-station-ahead) |
| Create: Let's become a real train controller | 7 | P／B／Nのノッチ入力。[Modrinth](https://modrinth.com/mod/create-lets-become-a-real-train-controller) |
| Create: Railward | 7 | 連結・分離、双方向の運転台操作、車内信号表示。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-railward) |
| Create Realism | 6 | 速度、軌道状況、ETCS・制動曲線の表示、編成両数に応じた加速度変化。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-realism) |
| Ultimate Railway | 6 | 信号表示、速度制限、運転台、赤信号時の非常ブレーキ。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/ultimative-railway) |
| Create: Railway Evolution | 5 | 列車交通管制・衝突回避・分岐器での優先権調整。[添付掲載先](https://modrinth.com/mod/create-railway-evolution) |
| Create: Steam 'n' Rails | 5 | 信号、連結・分離、車掌笛による速度調整。[Modrinth](https://modrinth.com/mod/create-steam-n-rails) |
| Power Grid Railway Experiments | 5 | 電力・VVVF・動力台車、実験段階としてのATOへの言及。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/power-grid-railway-experiments) |
| Create: Immersive Signals | 5 | Createの列車信号拡張。[Modrinth](https://modrinth.com/mod/create-immersive-signals) |
| Create: Optimized Rails | 4 | 線路敷設、勾配・曲線・抵抗・空転・保持に関する走行物理。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-optimized-rails) |
| Create: Train Cruise Control | 4 | 速度維持。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-train-cruise-control) |
| Create: Accelerate | 3 | スケジュールによる自動運転、列車種別ごとの速度・加速度設定。[Modrinth](https://modrinth.com/mod/create-accelerate) |
| Create: Individual Train Speeds | 2 | 列車ごとの加速度・最高速度設定。[Modrinth](https://modrinth.com/mod/create-individual-train-speeds) |
| Create: Tramways | 2 | 速度制限標識・TTS案内。[Modrinth](https://modrinth.com/mod/create-tramways) |
| Create Railways Navigator | 2 | 発車標・経路検索等の案内。[Modrinth](https://modrinth.com/mod/create-railways-navigator) |
| Create Dispatcher | 2 | 時刻表シミュレーター。[Modrinth](https://modrinth.com/mod/create-dispatcher) |
| Create Optimized Trains | 2 | 分岐器の競合・区間予約を含む優先度。[CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-optimized-trains) |
| Control Flex x Create | 2 | コントローラー入力の橋渡し。[Modrinth](https://modrinth.com/mod/cfx-x-create) |

今回の[役割別HUD](../../整理3/マスコン操作とHUD.md#hud-role-display)では、Station Aheadの運行・待機情報、Create RealismとManaged Railwaysの制動・運転台情報が比較対象になった。CATの要件では、待機の内訳を見てからの明示的な担当取得、権限に応じた操作と制限理由の表示、実効制動と表示の対応まで整理した。他MODで同じ操作・表示が可能かは添付の範囲では未確認。掲載先の再確認、ソース確認、併用・性能の実機検証は今回の保存に含まれない。

## 更新時の記載項目

- 調査日と対象期間
- 前回からの変化（新規公開・更新・互換性・配布状況など）
- 対象MODの版、Minecraft・ローダー・Createの対象版、出典
- CATへの影響候補、確認できた範囲と未確認点

比較の前提は[調査資料索引13.15](../../整理3/調査資料索引.md#s-13-15)を参照する。過去の調査資料は[2026-10-21の精査最終報告書](類似MOD調査_精査最終報告書_2026-10-21.md)にある。

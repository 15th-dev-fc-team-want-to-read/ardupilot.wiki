# 概要

巡行中のスナップロール飛行をGuidedモードで実行するLuaスクリプト。

回転軸は進行方向とする。従ってロールのみの回転ではなくロールレートとヨーレートを同時に入れ、下記のような円錐の表面をなぞるようなマヌーバとなる。

![snap-roll drawio](https://github.com/15th-dev-fc-team-want-to-read/ardupilot/assets/80562175/91a658fc-a223-430b-b729-e20eec8d9264)

# シーケンス

1. テイクオフ
2. 高度30mまで上昇
3. 北方向に10m/secで巡行。Guidedモードの角度ターゲットを使用。ピッチ角-30deg。同時に高度60mまで上昇（スナップロール中に急激に高度が低下するため）
4. ピッチ角-30度を維持したまま連続スナップロール。回転軸は進行方向に(1, 0, cos(30))*180度/秒。高度30mまで降下した時点で終了、(3)に戻る

Mission Plannerイメージ（ロール飛行中）
![image](https://github.com/15th-dev-fc-team-want-to-read/ardupilot/assets/80562175/5789f75b-ccd0-43d6-975f-3a8dc8c7f5f7)



# 依存関係

Copter.cppにレートターゲットI/Fを追加。

https://github.com/ArduPilot/ardupilot/compare/master...15th-dev-fc-team-want-to-read:ardupilot:loop_flying_asakuma#diff-352b5b71f52200b52b47c27affe81d92b10aba9de10379b2b9b1f6b2c3f914a3

# ブランチ

https://github.com/ArduPilot/ardupilot/compare/master...15th-dev-fc-team-want-to-read:ardupilot:loop_flying_asakuma

Luaスクリプトは以下を使用する。

ArduCopter/libraries/AP_Scripting/examples/copter-fly-snap-roll.lua

# 実行方法
## Luaスクリプトの配置（初回のみ）
`cd ardupilot/ArduCopter`

`mkdir scripts`

`cp ../libraries/AP_Scripting/examples/copter-fly-snap-roll.lua scripts/`

## SITLを実行
`sim_vehicle.py --console`

## Luaスクリプトを有効化（初回のみ）
Mavproxyコンソールで以下を実行

`param set SCR_ENABLE 1`

## sim_vehicle.pyを再起動（初回のみ）
`sim_vehicle.py --console`

## Mavproxyグラフを表示（オプション）
Mavproxyコンソールで以下を実行

`script commands/graph`

## Mission Plannerを起動

## GPSが有効になるまで待つ

## アーミング
Mavproxyコンソールで以下を実行

`script commands/arm`

# 課題

1. ロール中にInternalError 0x100000が発生する。原因未調査。その後の飛行に問題があるわけではない。
2. SITLにおいてもピッチレートや高度の微調整が必要で、実機で試すのは非常に危険。
3. ロール中に高度が速やかに低下する。回転軸を水平からやや上に向けることで解消できるかもしれない。
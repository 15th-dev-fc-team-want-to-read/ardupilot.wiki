# 概要

ループ飛行をGuidedモードで実行するLuaスクリプト。直径約20mの横長のループ飛行。

イメージ
https://ja.wikipedia.org/wiki/%E6%9B%B2%E6%8A%80%E9%A3%9B%E8%A1%8C#/media/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB:Loop1.gif

# シーケンス

![loop drawio](https://github.com/15th-dev-fc-team-want-to-read/ardupilot/assets/80562175/a0f961b7-4743-4f2e-a430-ce4b1fbb2936)


1. テイクオフ
2. 高度20mまで上昇
3. 北方向に10m/secで巡行。Guidedモードの角度ターゲットを使用。ピッチ角-30deg
4. 48deg/secでピッチアップ。ピッチ角+30degに移行。Guidedモードのレートターゲットを使用（新規追加I/F）
5. 南方向に10m/secで巡行。Guidedモードの角度ターゲットを使用。ピッチ角+30deg
6. 160deg/secでピッチアップ。背面飛行。ピッチ角-30degに移行。Guidedモードのレートターゲットを使用（新規追加I/F）
7. (3)に戻る

![image](https://github.com/15th-dev-fc-team-want-to-read/ardupilot/assets/80562175/f92ef121-2899-46ab-93eb-a75902de5174)


# Commits
* https://github.com/ArduPilot/ardupilot/commit/5c1e4776a3753b01634bfd3cebd36edae070902e
* https://github.com/ArduPilot/ardupilot/commit/82110497a1ca3c727c334311b57897fd3f12f376

# 実行方法
## Linux console
`cd ardupilot/ArduCopter`

`mkdir scripts`

`cp ../libraries/AP_Scripting/examples/copter-fly-loop.lua scripts/`

`sim_vehicle.py --console`

## Mavproxy console
`param set SCR_ENABLE 1`

Reboot sim_vehicle.py

`script commands/graph`

`script commands/arm`

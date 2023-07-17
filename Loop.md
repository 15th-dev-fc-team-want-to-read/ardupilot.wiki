# 概要

ループ飛行（いわゆる宙返り）をGuidedモードで実行するLuaスクリプト。直径約20mのループ飛行。

ループ飛行イメージ：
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

Mission Plannerイメージ（背面飛行中）
![image](https://github.com/15th-dev-fc-team-want-to-read/ardupilot/assets/80562175/d1a24ab2-906d-49b9-892b-b0a3735ff3d0)

Mavproxy graphイメージ
![image](https://github.com/15th-dev-fc-team-want-to-read/ardupilot/assets/80562175/f92ef121-2899-46ab-93eb-a75902de5174)

# 依存関係

Copter.cppにレートターゲットI/Fを追加。

https://github.com/ArduPilot/ardupilot/compare/master...15th-dev-fc-team-want-to-read:ardupilot:loop_flying_asakuma#diff-352b5b71f52200b52b47c27affe81d92b10aba9de10379b2b9b1f6b2c3f914a3

# ブランチ

https://github.com/ArduPilot/ardupilot/compare/master...15th-dev-fc-team-want-to-read:ardupilot:loop_flying_asakuma

Luaスクリプトは以下を使用する。

ArduCopter/libraries/AP_Scripting/examples/copter-fly-loop.lua

# 実行方法
## Luaスクリプトの配置（初回のみ）
`cd ardupilot/ArduCopter`

`mkdir scripts`

`cp ../libraries/AP_Scripting/examples/copter-fly-loop.lua scripts/`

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

1. 最初のピッチアップ（背面飛行でない部分）でInternalError 0x100000が発生する。原因未調査。その後の飛行に問題があるわけではない。
2. SITLにおいてもピッチレートや高度の微調整が必要で、実機で試すのは非常に危険。今後の展開参照。
3. Gazeboでは全く異なる挙動となる（墜落）。Gazebo側のダイナミクスが未対応と思われるが原因未調査。
4. ループ形状がきれいな円にならない。今後の展開参照。

# 今後の展開

現状ではピッチレートを微調整して宙返りさせているのみで、位置・速度をフィードバックしていないため、Circleモード等とは異なり、ループの形状を制御することはできない。現在位置速度と目標位置速度を結ぶ最適マヌーバをLuaスクリプトで計算し、今回追加したレートとThrustレベルを指定するI/Fで出力することで位置速度フィードバックが実現できると思われる（いわゆる誘導）。

ドローンレースにおいてフラッグ間を最短時間で結ぶようなユースケースを想定している。かなり危険な飛行となるので、100g未満の機体かつ室内飛行（非GPS環境）から始めるのがよいと思われる。以下のような技術要素が必要

1. 高速演算可能な軽量FC（Kakute H7など？）
2. 高速な誘導計算（C++ or Lua or 軽量コンパニオンコンピュータ or 地上計算+通信？）
3. GPSに依らない位置速度航法（UWB or 画像航法？）
4. 目標位置（フラッグ等）の認識（画像認識 or LiDAR？）

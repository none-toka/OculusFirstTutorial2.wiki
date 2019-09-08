Oculus Sample Framework メモ

## Step 0

* 下記ページを参考に、Oculus Integration Asset のサンプルを実行
  * [Unity＋Oculus Quest 開発メモ](https://framesynthesis.jp/tech/unity/oculusquest/)
* リリース: [step-0](https://github.com/none-toka/OculusFirstTutorial2/releases/tag/step-0)

![スクリーンショット](https://raw.githubusercontent.com/none-toka/OculusFirstTutorial2/master/Screenshots/step-0.gif)

## Step 1

* 下記ページを参考に、Oculus Integration の Sample Framework の AvatarGrab を実行
  * [AvatarGrab Sample Scene](https://developer.oculus.com/documentation/unity/latest/concepts/unity-sf-avatargrab/)
  * 手が表示されない問題への対応: [【Oculus Quest開発メモ】ALVR実行時にAvatarGrabの手が出ない問題 Hand編【Unity】](https://raspberly.hateblo.jp/entry/OculusQuestHand)
* リリース: [step-1](https://github.com/none-toka/OculusFirstTutorial2/releases/tag/step-1)

![スクリーンショット](https://raw.githubusercontent.com/none-toka/OculusFirstTutorial2/master/Screenshots/step-1.gif)

## Step 2

* 下記ページを参考に、上記以外の Sample Framework の Scene を実行。
  * [Unity Sample Framework](https://developer.oculus.com/documentation/unity/latest/concepts/unity-sample-framework/)
* 書いてある通りに動作しないものが結構あった。設定が悪いのか、それとも、いくつかのブログで見た、Oculus Quest のアップデートのせいなのか、、、 (TODO: 要調査)

以下、実行したもののうち興味深かったもの:

![スクリーンショット](https://raw.githubusercontent.com/none-toka/OculusFirstTutorial2/master/Screenshots/step-2_1.gif)
* [CustomHands Sample Scene](https://developer.oculus.com/documentation/unity/latest/concepts/unity-sf-customhands/)
* 細かく指の動きを制御するのに参考になる。

![スクリーンショット](https://raw.githubusercontent.com/none-toka/OculusFirstTutorial2/master/Screenshots/step-2_2.gif)
* [DistanceGrab Sample Scene](https://developer.oculus.com/documentation/unity/latest/concepts/unity-sf-distancegrab/)
* 遠くにあるものを掴むサンプル。壁を透過して掴んだりする事例もあり。
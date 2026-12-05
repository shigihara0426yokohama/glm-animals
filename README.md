# animals/

ベイサイドタウンの どうぶつ glb（Blender bpy で作成、ローポリ・頂点カラー）。

## 12階 どうぶつ保護区・ふわもこ で使う（全22ファイル、全部ゲームで使用中）
meshopt 圧縮、6つの動き Idle/Walk/Run/Eat/Jump/Sit、耳・しっぽは形ごとの別メッシュ。
大きさはゲーム側（lp2data.js LP2_TH）で合わせる。ファイル名は変えないこと（lp2.js が読む）。

| ファイル | 動物 |
|---|---|
| dog.glb | 犬 |
| cat.glb | 猫 |
| squirrel.glb | リス |
| wolf.glb | オオカミ |
| husky.glb | ハスキー（乗れる） |
| horse.glb | 馬（乗れる） |
| fox.glb | キツネ |
| redpanda.glb | レッサーパンダ |
| snowleo.glb | ユキヒョウ |
| piglet| dog_pomeranian.glb ほか dog_*.glb | 犬7種（ポメラニアン・チワワ・しば・コーギー・トイプードル・ダックス・ゴールデン） |
| cat_calico.glb ほか cat_*.glb | 猫5種（三毛・スコティッシュ・シャム・はちわれ・茶トラ） |

品種の子は毛色・もようが glb に入っているので塗りかえない。保護区の広場に1匹ずつ、ふわもこで1匹ずつ買える。
（圧縮なし・実寸メートルの品種 glb は project-files/animals/breeds/ にある）

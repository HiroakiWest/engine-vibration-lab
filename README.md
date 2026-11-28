# エンジン振動ラボ

直列４気筒と水平対向４気筒の振動源と、マウント・車体を介した振動応答を比較する、ブラウザ上で動作するシミュレーションです。

## 使い方

`engine-vibration-lab.html` をブラウザで開いてください。インストール、ビルド、ネットワーク接続は不要です。回転数、エンジン寸法、マウントや車体の条件を変更し、車体加速度と振動源の波形を比較できます。

## ファイル

- `engine-vibration-lab.html` — HTML、CSS、JavaScript をすべて含む単体版。
- `dist/index.html` — 元の Sites で配信されるページ。単体版と同じ内容です。
- `.openai/hosting.json` — 元の Sites プロジェクトにひも付くホスティング設定。別のサイトにデプロイする場合は、その環境に合わせて設定してください。

## モデルの範囲

理想化した往復慣性の一次・二次成分と、マウントおよび車体の柔軟性を表す線形２自由度モデルを使います。燃焼圧、トルク変動、回転部品、音響、実機固有の構造は含まれません。比較値は仮定に依存し、実車の測定値ではありません。詳しい式と仮定はページ内の「計算モデルと仮定を見る」を参照してください。

参考文献：

- [Eindhoven University of Technology: Engine vibrations](https://research.tue.nl/files/205983348/658524.pdf)
- [University of Waterloo: Hydraulic engine mount](https://uwaterloo.ca/mechatronic-vehicle-systems-lab/sites/default/files/uploads/files/aaron_geisberger.pdf)

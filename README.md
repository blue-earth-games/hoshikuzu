# 星屑シューター 極

攻撃なし・残機なし。7つの弾幕を被弾ゼロで避けきる弾幕避けゲーム（PWA）。

**遊ぶ：https://blue-earth-games.github.io/hoshikuzu/**

- `index.html` ゲーム本体（HTML / CSS / JavaScript、音もすべてWeb Audioで合成）
- `manifest.webmanifest` ホーム画面に追加したときの名前・アイコン・表示方法
- `sw.js` オフラインで遊ぶためのサービスワーカー（更新時は `VERSION` を上げる）
- `icon.svg` / `maskable.svg` アイコンの元絵（変更すると GitHub Actions が `icons/` のPNGを自動で作り直す）

## 遊び方
- PC：矢印キー / WASD で移動、Shift で低速、P で一時停止、M で音のON/OFF
- スマホ：画面をなぞって移動

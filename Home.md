# Welcome to the `MusiQ` wiki!

## 必要ライブラリ
>numpy<br>
>scipy<br>
>matplotlib<br>
>pyaudio(再生に必要)<br>
>sklearn(関数delta()使用時に必要)

## 機能と使用方法
### `MusiQ.data`クラス
>音に関するデータを保持する．

| メンバ変数名 | 説明 | 型 |
|:-----------|:----------- |:------------:|
| self.path| 音声データのパス| str |
| self.fs| サンプリングレート| int |
| self.data| 音声データ| numpy.array |
| self.window_data| 窓で区切ったデータ(self.windowing後)| numpy.array |
<br><br>

`MusiQ.data.__init__(self, path, fs, graph)`<br>
>音声を読み込み，サンプリングレート等を含めて保存しておく

| 引数名 | 説明 | 型 |
|:-----------|:----------- |:------------:|
| path | 音声データのパス(*.wavも可)| str |
| fs   | サンプリングレート(*.wavの場合自動で読み込む) *[default: 16000]*| int |
| graph | グラフの描画 *[default: False]*| bool |
<br><br>

`MusiQ.data.windowing(self, length, shift, silent_cut, last_cut, cut_val, data)`<br>
>窓を切る関数
>返り値: 分割結果の2次元numpy.array

| 引数名 | 説明 | 型 |
|:-----------|:----------- |:------------:|
| length | 窓長| int |
| shift　 | 窓シフト長 *[default: 窓長]*| int |
| silent_cut | 無音削除 *[default: False]*| bool |
| last_cut | 最後の半端部分の削除 *[default: True]*| bool |
| cut_val　 | 無音削除閾値 *[default: 1000]*| int |
| data | データ *[default: None]*|  |
<br><br>

`MusiQ.data.play(self, data)`<br>
>音声の再生を行う．<br>
>`pyaudio`が必要

| 引数名 | 説明 | 型 |
|:-----------|:----------- |:------------:|
| data | データ *[default: self.data]* | list |
<br><br>

### delta特徴量関係の関数
`MusiQ.delta(data)`<br>
>隣接5データをもちいてdeltaパラメータの算出をおこなう<br>
>返り値: deltaパラメータの2次元numpy.array

| 引数名 | 説明 | 型 |
|:-----------|:----------- |:------------:|
| data | デルタを計算したいデータ | 1次元もしくは2次元のlist |


### FFT関係の関数
`fft(data, fs, graph, save_name)`
>フーリエ変換を行う<br>
>返り値: FFTの周波数, FFT結果

| 引数名 | 説明 | 型 |
|:-----------|:----------- |:------------:|
| data | データ | MusiQ.data (もしくは2次元リスト) |
| fs | dataが2次元リストの際のサンプリングレート *[default: None]*| int |
| graph　 | グラフ描画 *[default: False]*| bool |
| save_name | グラフ保存名 *[default: None]*| str |





Editing now ...

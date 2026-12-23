# オルゴール・シミュレーター

曲をシリンダーのピン配列に変換し、櫛歯を弾いてオルゴールの音で再生するWebアプリです。

## 主な機能

- 読み込み：MusicXML（.mxl／.musicxml／.xml）、MIDI、音声（MP3・WAVなど）
- 音声はBasic Pitchで和音ごと採譜（ブラウザ内で処理し、ファイルは送信しません）
- 弁数（18・30・50）、移調、速さ、ぜんまいの減速、箱の響き
- 手回し、ガバナーの羽根を押さえて一時停止
- 保存：WAV、ピン展開図（SVG）、ピン配列（CSV）、採譜結果（MIDI）

## GitHub Pagesで公開する

1. リポジトリを作り、このフォルダーの中身をすべて最上位に置きます。
2. Settings → Pages で、Source を「Deploy from a branch」、Branch を `main`、フォルダーを `/ (root)` にして保存します。
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます。

## 手元で動かす

`index.html` を直接開くと、Basic Pitchの採譜だけ動きません。フォルダー内で次を実行し、`http://localhost:8000` を開いてください。

```
python -m http.server 8000
```

## 使用ライブラリ

| 名前 | 用途 | ライセンス |
|---|---|---|
| [OpenSheetMusicDisplay](https://opensheetmusicdisplay.org/) 3.0.0 | 五線譜の表示 | `osmd-LICENSE.txt` |
| [Basic Pitch](https://github.com/spotify/basic-pitch-ts) 1.0.1（Spotify） | 採譜 | Apache-2.0（`basic-pitch-LICENSE.txt`） |
| [TensorFlow.js](https://github.com/tensorflow/tfjs) 3.21.0 | 採譜の推論 | Apache-2.0 |

## 内蔵クラシック曲の出典

Mutopia Projectの譜面を演奏データ（`songs.js`）に変換しました。各曲のデータは、元の譜面と同じライセンスです。

| 曲 | 譜面作成 | 出典 | ライセンス |
|---|---|---|---|
| サティ：ジムノペディ 第1番 | Evin Robertson | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/SatieE/gymnopedie_1) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| ショパン：ノクターン 第2番 Op.9-2 | Renato Biolcati Rinaldi | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/ChopinFF/O9/chopin_nocturne_op9_n2) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| ショパン：前奏曲「雨だれ」Op.28-15 | Magnus Lewis-Smith | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/ChopinFF/O28/Chop-28-15) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| ドビュッシー：月の光 | Keith OHara | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/DebussyC/L75/debussy_Ste_Bergamesq_Clair) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| シューマン：トロイメライ | Ying-Chun Liu | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/SchumannR/O15/SchumannOp15No07) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| パッヘルベル：カノン | Michael Fischer v. Mollard | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/PachelbelJ/Canon_per_3_Violini_e_Basso) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| バッハ：前奏曲 ハ長調 BWV 846 | Tobias Erbsland | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/BachJS/BWV846/wtk1-prelude1) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| ベートーヴェン：エリーゼのために | Stelios Samelis | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/BeethovenLv/WoO59/fur_Elise_WoO59) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| ベートーヴェン：月光ソナタ 第1楽章 | Stewart Holmes | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/BeethovenLv/O27/moonlight) | [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/) |
| ベートーヴェン：悲愴ソナタ 第2楽章 | Chris Sawer | [譜面](https://github.com/MutopiaProject/MutopiaProject/tree/master/ftp/BeethovenLv/O13/pathetique-2) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

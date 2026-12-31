# IsaacLab-Book ｜ 第2章の実験ノート

[![Colabで開く](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tyukei/IsaacLab-Book-Colab/blob/main/chapter-02/main.ipynb)　[GitHubで読む](chapter-02/main.ipynb)

[IsaacLab-Book 第2章「知っておくべき基礎知識」](https://github.com/jalex3421/IsaacLab-Book/blob/main/chapters/chapter-02.md) の実験を一つのノートブックにまとめました。

![図2-22　コップを載せた3台のロボット。Aは2 m、Bは1 m進み、Cは止まったままです。](chapter-02/images/cup.png)

一番遠くまで運んだAと、コップを傾けなかったC。どちらが高得点でしょうか？　2.5では傾きの減点を一つ変えて、3台の順位を比べます。

## 使い方

1. 上の「Open in Colab」を押します。GPUを使う場合は「ランタイム」→「ランタイムのタイプを変更」で利用可能なGPUを選びます。CPUでも進められます。
2. 最初は上から順に ▶ を押すか、「ランタイム」→「すべてのセルを実行」を選びます。2.6では2.2の関数と結果を使います。
3. 左の目次から気になる節へ戻り、数字を一つ変えて再実行します。自分の変更を残すには「ファイル」→「ドライブにコピーを保存」を選びます。

## 試せること

| 節 | 実験 |
| --- | --- |
| 2.1 | PyTorchで分類器を学習させ、同じ耳でも背景で判定が変わるか調べる |
| 2.2 | 二つの方策で体の傾きをグラフにし、転倒と時間切れを比べる |
| 2.3〜2.4 | 脚の角度と接地を読み、関節に送る目標角度を決める |
| 2.5 | コップの傾きの減点を変え、動かない案が勝つ条件を探す |
| 2.6 | 2.2のゲームでQ学習を試し、練習前後の行動を比べる |
| 2.7〜2.8 | 機体から見た速度を求め、40 msの間の指令と描画を数える |
| 2.9 | おすわりを例に、観測・行動・報酬・終了条件・成功の確かめ方を書く |

実験には架空の特徴データと簡単な傾きのゲームを使います。PPOは疑似コードで流れを紹介しています。Isaac Simや実機の準備は不要です。

図版は[本書第2章のオリジナル図版](https://github.com/jalex3421/IsaacLab-Book/tree/main/assets/chapter-02)から19点を掲載しています。図番号は紙面と共通です。

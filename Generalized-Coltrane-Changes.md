gcc.py generates the generalized Coltrane changes.

Read this for Japanese: [[一般化コルトレーンチェンジ]]
Now I am translating the above to English version.  

The original article is here (Japanese)：http://divrot.hatenablog.com/entry/2016/01/04/230510

Coltrane changes is the code progression that uses a sequential +5 increment of IIm-V7-I or V7-I .

For instance "Giant Steps" starts from the code progression such as

B D7 G Bb7 Eb ~

Extracting tonics from the above, we get

B G Eb

Then, Tonic moves to the tone with a +5 increment. Again, a +5 increment yields the starting point B as

B G Eb B

Three +5 increments returns to the original tone. Putting indices as

C=0, Db=1, D=2, Eb=3, E=4, F=5, Gb=6, G=7, Ab=8, A=9, Bb=10, B=11

makes things easy to consider. Ignoring octave (adopting mod 12 for indices), the +5 increment is just the transformation that adds 8 to the original index (and adopt mod12)

F8(i) = i + 8 (mod 12)

Let me explain in more detail. B corresponds to i=11, then 

F8(11) = 11 + 8 (mod 12) = 7 
i.e. G

F8(7) = 7 + 8 (mod 12) = 3 
i.e. Eb

F8(3) = 3 + 8 (mod 12) = 11 
i.e. we return to the starting point B.

We considered F8 (adding 8). In general, one can consider Fn (adding n),

Fn(i) = i + n (mod 12)

This transformation makes a circulation of tones. For instance, F5(i) is the Dominant motion (C-F-Bb-Eb-Ab….).

The original progression of Giant Steps

B D7 G Bb7 Eb ~

can be expressed by

F(i) = i + n_k (mod 12)

where はどのような変換で表記できるだろうか？これにはnを偶数回目と奇数回目の変換で異なる物をとればよい。kを変換の回数として

n_k = 5 (kが偶数) 、n_k = 3 (k が奇数)

さらにkが偶数のときはt_1=Major、奇数のときは t_2=7thをとるとする。

具体的に見てみよう。Bはi=11だからk=1回目の変換は

F(11) = 11 + 3 (mod 12) = 2 つまりD7になる。k=2回目の変換は F(2) = 2 + 5 (mod 12) = 7 つまりGになる。k=3回目の変換は F(7) = 7 + 3 (mod 12) = 10 つまりBb7になる。k=3回目の変換は F(10) = 10 + 5 (mod 12) = 3 つまりEbになり、Giant Stepsの最初の部分が再現される。ここで3+5=8となっていることが、先ほどの+5度の進行に対応している。

というわけで、このColtrane Changeの法則を一般化してみよう。いまn_kをM回で元に戻る数列{n_1, n_2, … , n_M}

n_k = n_(k mod M)

だとして、コードの部分をL回で元に戻るハーモニー部分{t_1, t_2,…,t_L}とする(ここにはMajorだとか7thだとかdiminishだとかがはいる)

t_k = t_(k mod L)

一般化コルトレーンチェンジ列はこれら{n_1, n_2, … , n_M}と{t_1, t_2,…,t_L}

を用い ルート音: F(i) = i + n_k (mod 12) とハーモニー t_kで構成される。

一番下に簡単なPythonコードを添付しておく。Giant stepsの場合はn_k={5,3}, t_k={Major, 7th}である。

gcc.pyを実行してみよう

`` ~/autobop/src> python gcc.py ``

`` GCC: for n_k= [5, 3] and t_k= ['', '7']
B D7 G Bb7 Eb Gb7 B D7 G Bb7 Eb Gb7 B D7 G Bb7 Eb Gb7 B D7 G Bb7 Eb Gb7 B ``

ちゃんと再現されてますね。

LはMと等しくなくても良い。一般化コルトレーンチェンジで様々なコード進行が作成できるので試されたし、

GCC: for n_k= [5, 3, 1] and t_k= ['mb5’, '7’, ’m’, '7’, ”] Bmb5 D7 Ebm Ab7 B Cmb5 F7 Abm A7 D Fmb5 Gb7 Bm D7 Eb Abmb5 B7 Cm F7 Ab Amb5 D7 Fm Gb7 B Dmb5 Eb7 Abm B7 C Fmb5 Ab7 Am D7 F Gbmb5 B7 Dm Eb7 Ab Bmb5 C7 Fm Ab7 A Dmb5 F7 Gbm B7 D Ebmb5 Ab7 Bm C7 F Abmb5 A7 Dm F7 Gb Bmb5

※ レヴィ・ストロース「親族の基本構造」内にあるアンドレ・ヴェイユの補遺を参考にしました。
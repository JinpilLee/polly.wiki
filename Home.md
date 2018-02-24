Welcome to the polly wiki!

ループ文の中の制限事項
- 演算しは+、-、*、/だけ。
- 配列参照の式はaffine式。ループ変数以外の変数を含まない。
- 配列の次元はすべて同じ、1/2次元の配列のみ利用可能
- 配列参照はREAD/WRITEのどちらかだけ。
- 配列のWRITEはすべて同じ場所を参照する式でないといけない。
- READ/WRITEする配列の数が同じでないといけない。
- DFGでフィードバックループが生成されるような式はかけない。

言語構文（案）
- #pragma spd offload
- #pragma spd loop vector_width(const-int) unroll(const-int) switch(boolean) connect(var-list)
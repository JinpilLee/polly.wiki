Welcome to the polly wiki!

ループ文の中の制限事項
- 演算しは+、-、*、/だけ。
- 配列参照の式はaffine式。ループ変数以外の変数を含まない。
- 配列参照はREAD/WRITEのどちらかだけ。
- 配列のWRITEはすべて同じ場所を参照する式でないといけない。
- READ/WRITEする配列の数が同じでないといけない。
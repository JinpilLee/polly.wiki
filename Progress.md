# 20180225
## input source (test.c)
- spd_loopにunrollする回数を指定できるように変更。
- 時間イテレーションループ文は手動でunroll（マクロ宣言によって一応自動化できている？）
- 時間イテレーションを直接unrollする文法を導入することも可能であるが、FPGAの部分以外（CPUで実行される部分）に影響がある。CPUバージョンとの整合性も含めて検討が必要なので今回は実装していない。
```
#define M 1024
#define N 512

#include "spd_pragma.h"
#define VL 5
#define UC 3

extern float src[M][N];
extern float dst[M][N];

extern void calc_on_fpga(void);
extern void calc_on_cpu(void);

void top_func(void) {
  __spd_begin(0);
  for (int t = 0; t < (300/UC); t++) {
#if 1
    calc_on_fpga();
#else
    calc_on_cpu();
#endif
  }
  __spd_end(0);
}

// void __spd_loop(REGION_NUMBER, VECTOR_LENGTH,
//                 UNROLL_COUNT, FEEDBACK_LOOP_ENABLE);
inline
void calc_on_fpga(void) {
  for (int i = 1; i < M-1; i++) {
    __spd_loop(0, VL, UC, true);
    for (int j = 1; j < N-1; j++) {
      dst[i][j]
          = (src[i  ][j]
          +  src[i-1][j] + src[i][j-1]
          +  src[i+1][j] + src[i][j+1]) / 5.0;
    }
  }
}
```
## output SPD (kernel0.spd)
- ループ文から生成された計算コア。
- attr[0]の値：(i == 0 || i == M-1 || j = 0 || j == N-1)の時には0, それ以外は1が入るようにCPUで配列を生成。
- attr[0]はループイテレーションの実行domainを表す。ループ文の中で現れるその他の条件文はattr[1], attr[2]...を使って実装する予定。
- muxの中でattr[0] & attr[1]のように論理式が使えると便利（今でも使える？）。
- mStreamBackward, mStreamFowardの使い方、delaycycleはこれで正しいか？
- muxとHDLモジュールのmMux_syncの違いは？このケースだとどちらを使うべきか。
```
Name     kernel0;
Main_In  {Mi::src0, src1, src2, src3, src4, attr, sop, eop};
Main_Out {Mo::dst0, dst1, dst2, dst3, dst4, attr, sop, eop};
HDL      hdl0, 514 xxxv00 = mStreamBackward(src0, 512);
HDL      hdl0, 514 xxxv01 = mStreamBackward(src1, 512);
HDL      hdl0, 514 xxxv02 = mStreamBackward(src2, 512);
HDL      hdl0, 514 xxxv03 = mStreamBackward(src3, 512);
HDL      hdl0, 514 xxxv04 = mStreamBackward(src4, 512);
EQU      equ0, add0 = src0 + xxxv00;
EQU      equ1, add1 = src1 + xxxv01;
EQU      equ2, add2 = src2 + xxxv02;
EQU      equ3, add3 = src3 + xxxv03;
EQU      equ4, add4 = src4 + xxxv04;
HDL      hdl5, 3 xxxv10 = mStreamBackward(src0, 1);
HDL      hdl5, 3 xxxv11 = mStreamBackward(src1, 1);
HDL      hdl5, 3 xxxv12 = mStreamBackward(src2, 1);
HDL      hdl5, 3 xxxv13 = mStreamBackward(src3, 1);
HDL      hdl5, 3 xxxv14 = mStreamBackward(src4, 1);
EQU      equ5, add150 = add0 + xxxv10;
EQU      equ6, add151 = add1 + xxxv11;
EQU      equ7, add152 = add2 + xxxv12;
EQU      equ8, add153 = add3 + xxxv13;
EQU      equ9, add154 = add4 + xxxv14;
HDL      hdl10, 514 xxxv20 = mStreamFoward(src0, 512);
HDL      hdl10, 514 xxxv21 = mStreamFoward(src1, 512);
HDL      hdl10, 514 xxxv22 = mStreamFoward(src2, 512);
HDL      hdl10, 514 xxxv23 = mStreamFoward(src3, 512);
HDL      hdl10, 514 xxxv24 = mStreamFoward(src4, 512);
EQU      equ10, add210 = add150 + xxxv20;
EQU      equ11, add211 = add151 + xxxv21;
EQU      equ12, add212 = add152 + xxxv22;
EQU      equ13, add213 = add153 + xxxv23;
EQU      equ14, add214 = add154 + xxxv24;
HDL      hdl15, 3 xxxv30 = mStreamFoward(src0, 1);
HDL      hdl15, 3 xxxv31 = mStreamFoward(src1, 1);
HDL      hdl15, 3 xxxv32 = mStreamFoward(src2, 1);
HDL      hdl15, 3 xxxv33 = mStreamFoward(src3, 1);
HDL      hdl15, 3 xxxv34 = mStreamFoward(src4, 1);
EQU      equ15, add270 = add210 + xxxv30;
EQU      equ16, add271 = add211 + xxxv31;
EQU      equ17, add272 = add212 + xxxv32;
EQU      equ18, add273 = add213 + xxxv33;
EQU      equ19, add274 = add214 + xxxv34;
EQU      equ20, conv280 = add270 / 5.000000;
EQU      equ21, conv281 = add271 / 5.000000;
EQU      equ22, conv282 = add272 / 5.000000;
EQU      equ23, conv283 = add273 / 5.000000;
EQU      equ24, conv284 = add274 / 5.000000;
EQU      equ25, dst0 = mux(src0, conv280, Mi::attr[0]);
EQU      equ26, dst1 = mux(src1, conv281, Mi::attr[0]);
EQU      equ27, dst2 = mux(src2, conv282, Mi::attr[0]);
EQU      equ28, dst3 = mux(src3, conv283, Mi::attr[0]);
EQU      equ29, dst4 = mux(src4, conv284, Mi::attr[0]);
DRCT     (Mo::attr, Mo::sop, Mo::eop) = (MI::attr, Mi::sop, Mi::eop);
```
## output SPD (UC3_kernel0.spd)
- 計算コアをunrollするトップモジュール。
- kernel0のdelaycycleはコンパイルしないとわからないので###にしている。手動で修正が必要。
```
Name     UC3_kernel0;
Main_In  {Mi::src0, src1, src2, src3, src4, attr, sop, eop};
Main_Out {Mo::dst0, dst1, dst2, dst3, dst4, attr, sop, eop};
HDL      core0, ###, (xxxt000, xxxt001, xxxt002, xxxt003, xxxt004, xxxt10, xxxt20, xxxt30) = kernel0(src0, src1, src2, src3, src4, Mi::attr, Mi::sop, Mi::eop);
HDL      core1, ###, (xxxt010, xxxt011, xxxt012, xxxt013, xxxt014, xxxt11, xxxt21, xxxt31) = kernel0(xxxt000, xxxt001, xxxt002, xxxt003, xxxt004, xxxt10, xxxt20, xxxt30);
HDL      core2, ###, (dst0, dst1, dst2, dst3, dst4, Mo::attr, Mo::sop, Mo::eop) = kernel0(xxxt010, xxxt011, xxxt012, xxxt013, xxxt014, xxxt11, xxxt21, xxxt31);
```
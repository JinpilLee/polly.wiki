- Input source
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
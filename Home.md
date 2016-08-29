* mingwをインストール
 * pthreadを追加 http://demura.net/misc/7168.html  
   libpthread-2.8.0-3-mingw32-dll-2.tar.lzma  
   pthreads-w32-2.8.0-3-mingw32-dev.tar.lzma  

* フォルダ構成は、libpng/zlib/psdparse すべて並列

* zlib-1.2.3を落としてきてexample_d がビルド通らないのでMakefile.gccから外してビルド  
> ./configure
> make -f win32\Makefile.gcc all  
http://d.hatena.ne.jp/eel3/20120615/1339768796

* libpng-1.2.32を落としてきて、
> ./configure
> make -f scripts/makefile.mingw ZLIBINC=../zlib-1.2.3_w32 ZLIBLIB=../zlib-1.2.3_w32  
> できた、*.a/*.dll を C:\MinGW\lib にコピペする。 
https://sourceforge.net/projects/libpng/files/libpng12/older-releases/1.2.32/

* make -f Makefile.unix で本体をビルド。コンパイル通らないところは適宜修正。  
> CC      = mingw32-gcc.exe   
> MINGW_CC      = mingw32-gcc.exe  
> MINGW_AR      = mingw32-gcc-ar.exe   
> MINGW_RANLIB  = mingw32-gcc-ranlib.exe   
> MINGW_WINDRES = windres.exe   
> CFLAGS   += -O2 -W -Wall -Wno-unused-parameter  -I$(LIBPNGW32) -I$(ZLIBW32)     
> ビルド通らないので #undef CAN_MMAP を main.c に追加
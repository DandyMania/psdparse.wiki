* mingwをインストール
 * pthreadを追加 http://demura.net/misc/7168.html  
   libpthread-2.8.0-3-mingw32-dll-2.tar.lzma  
   pthreads-w32-2.8.0-3-mingw32-dev.tar.lzma  

* zlib-1.2.3を落としてきてexample_d がビルド通らないのでMakefile.gccから外してビルド  
http://d.hatena.ne.jp/eel3/20120615/1339768796

* libpng-1.2.32を落としてきて、
> make -f scripts/makefile.mingw ZLIBINC=../zlib-1.2.3_w32 ZLIBLIB=../zlib-1.2.3_w32  
> できた、*.a/*.dll を C:\MinGW\lib にコピペする。 コンパイル通らないところは適宜修正。  
https://sourceforge.net/projects/libpng/files/libpng12/older-releases/1.2.32/

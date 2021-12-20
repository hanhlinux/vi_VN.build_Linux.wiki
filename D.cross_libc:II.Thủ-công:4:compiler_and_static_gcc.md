#### D.cross_libc/II.Thủ công
## 4.cross-gcc (compiler + static)
- Tên: gcc-11.2.0 (chỉ lấy các thư viện tĩnh kèm compiler của gcc)
- Thông tin: Trình biên dịch code C/C++ của GNU. 
- Depends: `mpfr`, `mpc`, `gmp`, `isl` (sẽ được cài đi kèm)
- Makedeps: không
- Source: 

https://ftpmirror.gnu.org/gcc/gcc-11.2.0/gcc-11.2.0.tar.xz

https://ftpmirror.gnu.org/gmp/gmp-6.2.1.tar.xz

https://libisl.sourceforge.io/isl-0.24.tar.xz

https://ftpmirror.gnu.org/mpc/mpc-1.2.1_ver.tar.gz

https://www.mpfr.org/mpfr-current/mpfr-4.1.0.tar.xz

https://raw.githubusercontent.com/firasuke/mussel/master/patches/gcc/glaucus/0001-pure64-for-x86-64.patch

### Quá trình
- Sử dụng bản vá lỗi cho gcc của Glaucus Linux
```
patch -Np0 -i <thư mục download>/0001-pure64-for-x86-64.patch
```
- Chuẩn bị biên dịch gcc kèm các depends bằng câu lệnh
```
mkdir $SYSROOT/usr/include

tar -xf <thư mục download>/gmp-6.2.1.tar.xz
tar -xf <thư mục download>/isl-0.2.4.tar.xz
tar -xf <thư mục download>/mpc-1.2.1_ver.tar.gz
tar -xf <thư mục download>/mpfr-4.1.0.tar.xz

mv -v gmp-*/ gmp/
mv -v isl-*/ isl/
mv -v mpc-*/ mpc/
mv -v mpfr-*/ mpfr/
```
- Tạo một thư mục build riêng
```
mkdir static-build
cd static-build/
```
- Chạy lệnh dưới để điều chỉnh build của gcc
```
../gcc/gcc-$ver/configure --prefix=/usr --target=$TARGET \
                          --with-sysroot=$SYSROOT --enable-languages=c,c++ \
                          --disable-multilib --disable-bootstrap \
                          --disable-libsanitizer --disable-werror --enable-initfini-array
```
- Biên dịch và cài đặt: 
```
make all-gcc
make install-gcc

CFLAGS="-g0 -O0" CXXFLAGS="-g0 -o0" make all-target-libgcc
make install-target-libgcc
```
### Giải thích 
- `--enable-languages=c,c++`: chọn các ngôn ngữ được hỗ trợ bởi gcc 
- `--disable-bootstrap`: không sử dụng template có sẵn
- `--disable-libsanitizer`, `--enable-initfini-array`: thêm bớt các tính năng
### Thành phần
Sẽ có ở phần D.cross_libc/II.Thủ công/6.share_and_distcc_gcc
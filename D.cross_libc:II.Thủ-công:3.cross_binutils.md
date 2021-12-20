#### > cross_libc/II.Thủ công
## 3.cross-binutils
- Tên: binutils-2.37 
- Thông tin: Các tools sử dụng cho việc phân tích, build binary của GNU 
- Depends: Không
- Makedeps: không
- Source: https://ftpmirror.gnu.org/binutils/binutils-2.37.tar.gz
### Quá trình
- Tạo một thư mục `build` và `cd` vào nó
- Chạy lệnh dưới: 
```
../configure --prefix=$TOOLCHAIN --target=$TARGET --with-sysroot=$SYSROOT --disable-multilib --disable-werror
```
- Với cross-binutils, chúng ta sẽ chỉ cài một số phần của nó: 
```
make all-binutils all-gas all-ld
```
- Cài đặt lên thư mục $TOOLCHAIN: 
```
make install-binutils install-gas install-ld
```
### Giải thích: 
- `--target=$TARGET`: Biên dịch code cho cấu trúc đã được chọn 
- `--with-sysroot=$SYSROOT`: Xác định thư mục root.
- `--disable-multilib`: Chỉ hỗ trợ các thư viện x86_64, không có thư viện x86. 
- `--disable-werror`: Các cảnh báo không được coi là lỗi.
### Thành phần
- Thư viện: `libdeps.so`
- Câu lệnh: `x86_64-linux-musl-addr2line`, `x86_64-linux-musl-ar`, `x86_64-linux-musl-as` `x86_64-linux-musl-c++filt`, `x86_64-linux-musl-elfedit`, `x86_64-linux-musl-ld`, `x86_64-linux-musl-ld.bfd`, `x86_64-linux-musl-lto-dump`, `x86_64-linux-musl-nm`, `x86_64-linux-musl-objcopy`, `x86_64-linux-musl-objdump`, `x86_64-linux-musl-ranlib`, `x86_64-linux-musl-readelf`, `x86_64-linux-musl-size`, `x86_64-linux-musl-strings`, `x86_64-linux-musl-strip`


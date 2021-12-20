#### > cross_libc/II.Thủ công
## 3.cross-binutils
- Tên: binutils-2.37 
- Thông tin: Các tools sử dụng cho việc phân tích, build binary của GNU 
- Depends: Không
- Makedeps: không
- Source: https://ftpmirror.gnu.org/binutils/binutils-2.37.tar.gz
## Quá trình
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
# Giải thích: 
- `--target=$TARGET`: Biên dịch code cho cấu trúc đã được chọn 
- `--with-sysroot=$SYSROOT`: Xác định thư mục root.
-`--disable-multilib`: Chỉ hỗ trợ các thư viện x86_64, không có thư viện x86. 
- `--disable-werror`: Các cảnh báo không được coi là lỗi. 



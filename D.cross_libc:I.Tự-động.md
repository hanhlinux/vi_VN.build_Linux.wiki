#### > D.cross_libc/
## 1. Tự động
Có 2 cách build: tự động và thủ công. Nếu dùng thủ công thì bỏ qua trang này và ngược lại.

Cách tự động sẽ sử dụng script từ [firasuke/mussel](https://github.com/firasuke/mussel)

### Quá trình
- Đầu tiên, clone về bằng việc sử dụng câu lệnh:
```
git clone https://github.com/firasuke/mussel
```
- Tiếp theo, `cd` vào directory đã được clone. 
- Sử dụng câu lệnh dưới để chạy: 
```
./mussel.sh x86_64
```
### Giải thích
`./mussel.sh`            : chạy script để bắt đầu quá trình build 

`x86_64`                 : cấu trúc CPU để build. `mussel` hỗ trợ các cấu trúc khác như ARM,... nhưng chúng ta sẽ chỉ dừng lại ở x86_64

`--parallel`             : sử dụng nhiều core

`--enable-pkg-config`,`--enable-linux-headers`, `--enable-openmp`: thêm các packages khác

`--disable-cxx`          : Tắt hỗ trợ C++ (không được dùng)        
### Các thành phần được cài đặt
Thư viện: `libdeps.so`

Câu lệnh: `x86_64-linux-musl-addr2line`, `x86_64-linux-musl-ar`, `x86_64-linux-musl-as`, `x86_64-linux-musl-c++`, `x86_64-linux-musl-c++filt`, `x86_64-linux-musl-cpp`, `x86_64-linux-musl-elfedit`, `x86_64-linux-musl-g++`, `x86_64-linux-musl-gcc`, `x86_64-linux-musl-gcc-11.2.0`, `x86_64-linux-musl-gcc-ar`, `x86_64-linux-musl-gcc-nm`, `x86_64-linux-musl-gcc-ranlib`, `x86_64-linux-musl-gcov`, `x86_64-linux-musl-gcov-dump`, `x86_64-linux-musl-gcov-tool`, `x86_64-linux-musl-ld`, `x86_64-linux-musl-ld.bfd`, `x86_64-linux-musl-lto-dump`, `x86_64-linux-musl-nm`, `x86_64-linux-musl-objcopy`, `x86_64-linux-musl-objdump`, `x86_64-linux-musl-ranlib`, `x86_64-linux-musl-readelf`, `x86_64-linux-musl-size`, `x86_64-linux-musl-strings`, `x86_64-linux-musl-strip`

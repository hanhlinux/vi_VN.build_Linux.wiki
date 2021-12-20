#### D.cross_libc/2.Thủ công
## II. musl-headers
- Tên: musl-1.2.2 (package này là package con của musl)
- Thông tin: Các biến cùng function cơ bản của musl libc. 
- Depends: không
- Makedeps: không
- Sources: https://musl.libc.org/releases/musl-1.2.2.tar.gz
## Quá trình
- Build và cài đặt bằng lệnh: 
```
make ARCH=$ARCH prefix=/usr DESTDIR=$SYSROOT install-headers
```
## Giải thích
- `ARCH=$ARCH` : build headers với cấu trúc tương thích với x86_64
- `prefix=/usr`: Hiểu là thư mục sẽ cài đặt toàn bộ các thư viện kèm các binary lên đó 
- `DESTDIR=$SYSROOT`: Thư mục root 
- `install-headers`: chỉ cài các headers
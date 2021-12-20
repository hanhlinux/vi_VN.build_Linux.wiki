#### D.cross_libc/2.Thủ công
## a.Giới hạn thư mục để build
- Tạo một thư mục `build` ở user home
> Lưu ý: Nếu thư mục này đã tồn tại, thì xóa nó và tạo lại hoặc tạo thư mục tên khác và phải thay đổi biến SYSROOT ở dưới. 
```
mkdir build
```
- Tạo 3 thư mục bên trong thư mục build: `toolchain`, `sysroot`, `sources`
```
mkdir build/{toolchain,sysroot,sources}
```
- Thêm các biến vào `~/.bashrc`: 
```
ARCH=x86_64
TARGET=$ARCH-linux-musl
BUILDDIR=<thư mục build>
SYSROOT=$BUILDDIR/sysroot
SRCDIR=$BUILDDIR/sources # tiện lợi hơn cho việc "cd" vào thư mục mã nguồn để build
TOOLCHAIN=$BUILDDIR/toolchain
```
- Cuối cùng, để các biến có hiệu lực, nhập lệnh: 
```
source ~/.bashrc
```

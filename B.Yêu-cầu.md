## B. Yêu cầu

Yêu cầu để xây dựng (lấy ý tưởng từ LFS)

Công cụ build cần thiết: 
- `bash` (`sh` dẫn đến `bash`) (chưa thử nghiệm với các shell khác như `zsh`,`dash`): shell chính dùng để thao tác và nhập lệnh
- `gawk` (`awk` dẫn đến `gawk`) (chưa thử nghiệm với `mawk`): Đại khái là công cụ của GNU để viết những chương trình gọn nhẹ.
- `m4`, `automake`, `autoconf`: các tools để tạo ra Unix Makefile (với một số packages không có sẵn)
- `make`/`gmake` (chưa thử nghiệm với `bmake`, `mk`, `ckati`,... hay các Unix Makefile-compatible build system tools khác): Đơn giản là công cụ thực hiện việc biên dịch từ danh sách file, cài đặt chúng.  
- `meson`: tương tự như `make`/`gmake`, nhưng dựa trên Python và dùng meson.build thay vì Makefile

Các công cụ quản lí dạng nén: 
- `bzip2`, `gzip`, `tar`, `xz`: Giải nén các tệp nén mã nguồn để build

Các packages chứa các câu lệnh cơ bản: `
- `coreutils`: Các câu lệnh cơ bản của Linux
- `diffutils`: Câu lệnh `diff`
- `findutils`: Câu lệnh `find` 
- Chưa thử nghiệm với `toybox`/`busybox`, `lobase`,...

Compiler: 
- `bison` (`yacc` dẫn đến `bison`) (chưa thử nghiệm với `byacc`): Yet Another C Compiler, đại khái là một compiler biên dịch C/C++ 
- `gcc`(`gcc` + `g++`), `binutils` (chưa thử nghiệm với Clang/LLVM): Công cụ biên dịch code C/C++ của GNU, có thể biên dịch một số các ngôn ngữ khác nếu có thêm vào.
- `perl`: Compiler của Perl.
- `python`: Compiler của Python 3.x 

Thư viện C: `glibc` (chưa thử nghiệm với `musl`): Thư viện cho các binary sử dụng các core function để hoạt động

Các công cụ khác: 
- `grep`: Công cụ để tìm các phần văn bản giống nhau (từ user hoặc từ 2 file)
- `patch`: Công cụ áp dụng các bản vá lỗi
- `sed`: Công cụ sửa văn bản nhanh gọn 
- `texinfo`: Đại loại là công cụ xử lí các trang hướng dẫn sử dụng được viết dưới dạng `.texi` 

`linux`: phiên bản mới hơn 3.2. Yêu cầu bởi `udev`.

Ngoài ra, sẽ cần thêm các dependencies khác trong khi cài.


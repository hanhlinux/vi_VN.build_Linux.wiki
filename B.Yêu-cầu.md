Yêu cầu để xây dựng (lấy từ LFS)
Công cụ build cần thiết: 
- `bash` (`sh` dẫn đến `bash`) (chưa thử nghiệm với các shell khác như `zsh`,`dash`): shell chính dùng để thao tác và nhập lệnh
- `gawk` (`awk` dẫn đến `gawk`)
- `m4`, `automake`, `autoconf`, `autoconf-archive`: các tools để tạo ra Unix Makefile
- `make`/`gmake` (chưa thử nghiệm với `bmake`, `mk`, `ckati`,... hay các Unix Makefile-compatible build system tools khác): Đơn giản là công cụ thực hiện việc biên dịch từ danh sách file, cài đặt chúng.  
Các công cụ quản lí dạng nén: 
- `bzip2`, `gzip`, `tar`, `xz`: Giải nén các tệp nén mã nguồn để build
Các packages chứa các câu lệnh cơ bản: `
- `coreutils`: `diffutils`, `findutils` (chưa thử nghiệm với `toybox`/`busybox`, lobase,...)
Compiler: `bison` (`yacc` dẫn đến `bison`), `gcc`(`gcc` + `g++`), `binutils` (chưa thử nghiệm với Clang/LLVM), `perl`, `python`, 
Thư viện C: `glibc` (chưa thử nghiệm với `musl`)
Các công cụ khác: `grep`, `patch`, `sed`, `texinfo`

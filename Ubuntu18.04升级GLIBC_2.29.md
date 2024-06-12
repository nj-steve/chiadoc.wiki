### chia version
[3813] Error loading Python lib '/chia_worker/chia-2.3.0/opt/chia/_internal/libpython3.10.so.1.0': dlopen: /lib/x86_64-linux-gnu/libm.so.6: version `GLIBC_2.29' not found (required by /chia_worker/chia-2.3.0/opt/chia/_internal/libpython3.10.so.1.0)

### 需要2.29版本的GLIBC

### 查看当前版本：
strings /lib/x86_64-linux-gnu/libm.so.6 | grep GLIBC_ <br>
GLIBC_2.2.5<br>
GLIBC_2.4<br>
GLIBC_2.15<br>
GLIBC_2.18<br>
GLIBC_2.23<br>
GLIBC_2.24<br>
GLIBC_2.25<br>
GLIBC_2.26<br>
GLIBC_2.27<br>
GLIBC_PRIVATE<br>

查看/lib/x86_64-linux-gnu/libm.so.6<br>
lrwxrwxrwx 1 root root 12 May  3  2022 /lib/x86_64-linux-gnu/libm.so.6 -> libm-2.27.so<br>

### 安装GLIBC_2.29
wget http://ftp.gnu.org/gnu/glibc/glibc-2.29.tar.gz  <br>


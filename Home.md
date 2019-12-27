### OCI Speedtest 
#### 该脚本是Python脚本，能在python2.4到3.7的环境下运行，要运行该脚本请先安装Python环境。
### 具体该脚本的使用：
- 解压附件得到 speedtest-cli Python脚本。
- 运行./speedtest-cli，该脚本会自动测试本地网络到OCI 11个不同region的网络速度，然后选择一个最快的Region进行下载速度测试和上传速度测试。
- 运行 ./speedtest-cli --list 会列出已经配置好OCI网络测试服务器的Region信息。
- 运行 ./speedtest-cli --server 9会单独测试OCI服务器ID编号为9的网络速度。 
- 如果Windows没有安装Python环境，请下载Python3.7 https://www.python.org/ftp/python/3.7.0/python-3.7.0-amd64.exe 然后再运行该脚本。
- 如果是Mac或Linux，请用 chmod +x speedtest-cli 命令，让该脚本变为可执行脚本。
- 通过 wget -O speedtest-cli https://raw.githubusercontent.com/felix0102/speedtest-cli/master/speedtest.py
可以得到该脚本的最新版本。
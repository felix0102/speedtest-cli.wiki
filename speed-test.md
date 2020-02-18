### OCI Speedtest 
#### 该脚本是Python脚本，能在python2.4到3.8的环境下运行，要运行该脚本请先安装Python环境。
- 我写了一个Python的脚本，用来测试本地到OCI不同数据中心的脚本。
- 我在我们的16个Region里面，都建了一个Speedtest Server用来测试本地到OCI不同数据中心的速度，包括ping速度，上传速度和下载速度。
### 具体该脚本的使用：
- 该脚本是Python脚本，能在python2.4到3.8的环境下运行，要运行该脚本请先安装Python环境。
### 是Mac或Linux环境
- 通过 wget -O speedtest-cli https://raw.githubusercontent.com/felix0102/speedtest-cli/master/speedtest.py
可以得到该脚本的最新版本。
- chmod +x speedtest-cli 命令，让该脚本变为可执行脚本。
- 运行 ./speedtest-cli，该脚本会自动测试本地网络到OCI 11个不同region的网络速度，然后选择一个最快的Region进行下载速度测试和上传速度测试。
- 运行 ./speedtest-cli --list 会列出已经配置好OCI网络测试服务器的Region信息。
- 运行 ./speedtest-cli --server 9会单独测试OCI服务器ID编号为9的网络速度。 
### Windows 环境
- 如果Windows没有安装Python环境，请下载[Python3.7](https://www.python.org/ftp/python/3.7.0/python-3.7.0-amd64.exe) 然后再运行该脚本。
- 通过该[链接](https://raw.githubusercontent.com/felix0102/speedtest-cli/master/speedtest.py)得到该脚本。
- 运行python speedtest.py 进行网速测试。


### Reference Link
- https://cloudharmony.com/speedtest-for-oracle
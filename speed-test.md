### OCI Speedtest 
#### 该脚本是Python脚本，能在python2.4到3.8的环境下运行，要运行该脚本请先安装Python环境。
- 我写了一个Python的脚本，用来测试本地到OCI不同数据中心的脚本。
- 我在我们的16个Region里面，都建了一个Speedtest Server用来测试本地到OCI不同数据中心的速度，包括ping速度，上传速度和下载速度。
### 具体该脚本的使用：
- 该脚本是Python脚本，能在python2.4到3.8的环境下运行，要运行该脚本请先安装Python环境。
### 是Mac或Linux环境
- 通过 wget -O speedtest-cli.py http://140.238.6.13/speedtest/speedtest-cli.py
可以得到该脚本的最新版本。
- chmod +x speedtest-cli.py 命令，让该脚本变为可执行脚本。
- 运行 ./speedtest-cli.py，该脚本会自动测试本地网络到OCI 12个不同region的网络速度，然后选择一个最快的Region进行下载速度测试和上传速度测试。
- 运行 ./speedtest-cli.py --list 会列出已经配置好OCI网络测试服务器的Region信息。
- 运行 ./speedtest-cli.py --server 9会单独测试OCI服务器ID编号为9的网络速度。 
### Windows 环境
- 如果Windows没有安装Python环境，请下载[Python3.7](https://www.python.org/ftp/python/3.7.0/python-3.7.0-amd64.exe) 然后安装Python3.7。
```
安装python
安装过程中需注意：
1.勾上Add Python 3.7 to PATH
2.安装完整版
安装成功后，打开命令提示符窗口，敲入python后，会出现：
python
Python 3.7.0 (v3.8.1:1b293b6006, Dec 18 2019, 14:08:53)
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

- 通过该[链接](http://140.238.6.13/speedtest/speedtest-cli.py)得到该脚本。
- 将speedtest-cli.py文件保存到你的电脑的里面。
- 在cmd命令行里面，运行python speedtest-cli.py 进行网速测试。
- 在cmd命令行里面，运行python speedtest-cli.py --list 会列出已经配置好OCI网络测试服务器的Region信息。
- 在cmd命令行里面，运行python speedtest-cli.py --server 9会单独测试OCI服务器ID编号为9的网络速度
- 设置windows10下双击执行python文件: 选择一个.Py文件，右键打开方式=》选择其他应用=》找到python目录下的python.exe确定即可


### Reference Link
- https://cloudharmony.com/speedtest-for-oracle
- https://tools.ipip.net/ping.php
- https://www.feitsui.com/zh-hans/cloud/azure
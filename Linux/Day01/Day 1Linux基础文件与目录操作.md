Day 1：Linux 基础文件与目录操作
一、学习目标
通过本次学习，掌握 Linux 最基础的文件和目录操作，能够使用终端完成目录切换、文件创建、复制、移动、查看、搜索及文件类型识别。
学习环境：
操作系统：Kali Linux 2026.3
虚拟机：VMware Workstation
用户：kali
Shell：Zsh

二、认识 Linux 终端
Linux 终端是用户与操作系统交互的工具。
通过输入命令，可以完成文件管理、系统配置、网络管理和安全分析等操作。
终端提示符示例：
(kali㉿kali)-[~]
$
各部分含义：
内容	含义
kali	当前用户名
kali	当前主机名
~	当前用户的家目录
$	普通用户提示符
#	通常表示 root 用户提示符
注意：~ 是当前用户家目录的快捷表示。
例如，普通用户 kali 的家目录通常是 /home/kali。

三、基础目录操作
1. pwd：查看当前所在目录
命令：pwd
作用：
显示当前终端所在的工作目录。
示例：
/home/kali/CyberSecurity/Linux
解读：
表示当前位于 /home/kali/CyberSecurity/Linux 目录。
使用场景：
1.确认当前所在位置。
2.避免在错误目录执行文件操作。
3.配合其他命令确定文件路径。
2. ls：查看目录内容
命令：ls
作用：
显示当前目录中的文件和子目录。
常用参数：
命令	作用
ls	显示文件和目录名称
ls -l	显示详细信息
ls -a	显示隐藏文件
ls -h	以易读格式显示文件大小
ls -lah	组合使用，显示详细信息、隐藏文件及易读大小
示例：
ls -lah
输出示例：
drwxr-xr-x 2 kali kali 4.0K .
-rw-r--r-- 1 kali kali    0 Day01.md
-rw-r--r-- 1 kali kali   28 test.txt
解读：
d：表示目录。
-：表示普通文件。
r：读取权限。
w：写入权限。
x：执行权限。
kali：文件所有者。
第二个 kali：所属用户组。
4.0K：文件大小。
Day01.md：文件名称。
安全应用：
查看服务器文件时，可以通过 ls -l 检查文件权限和所有者，发现可能存在的权限配置问题。
3. cd：切换目录
命令：cd 目录路径
常见用法：
cd /
进入根目录。
cd ~
返回当前用户家目录。
cd ..
返回上一级目录。
cd ~/CyberSecurity/Linux
进入自己的 Linux 学习目录。
注意：
. 表示当前目录。
.. 表示上一级目录。
~ 表示当前用户家目录。
/ 表示根目录。

四、创建文件和目录
4. mkdir：创建目录
命令：mkdir 目录名称
作用：
创建一个新的目录。
示例：
mkdir CyberSecurity
创建名为 CyberSecurity 的目录。
创建多级目录：
mkdir -p ~/CyberSecurity/Linux
参数解释：
-p：父目录不存在时自动创建。
~/CyberSecurity/Linux：指定创建路径。
5. touch：创建文件
命令：touch 文件名称
作用：
创建一个空文件。
示例：
touch Day01.md
创建 Day01.md 文件。
注意：
如果文件已经存在，touch 通常不会清空文件内容，而是更新文件时间戳。

五、文件内容操作
6. cat：查看文件内容
命令：cat 文件名称
作用：
读取并显示文件内容。
示例：
cat test.txt
如果文件为空，则不会显示内容。
写入文件：
cat > Day01.md << 'EOF'
# Linux Day 1
学习 Linux 基础文件操作。
EOF
参数解释：
cat：读取或输出文本。
>：将输出写入文件，并覆盖原有内容。
<< 'EOF'：使用 Here Document，将后续多行文本传递给命令。
EOF：结束标记，必须单独占一行。
注意：
> 会覆盖原文件内容，使用时需要谨慎。
如果想在文件末尾追加内容，可以使用：
cat >> Day01.md << 'EOF'
补充学习内容。
EOF
>> 表示追加，不会清除原有内容。

六、复制和移动文件
7. cp：复制文件
命令：cp 原文件 目标文件
作用：
复制文件，保留原文件。
实际操作：
cp test.txt test-copy.txt
解释：
将 test.txt 复制一份，命名为 test-copy.txt。
复制后的两个文件相互独立，修改其中一个通常不会影响另一个。
8. mv：移动或重命名文件
命令：mv 原文件 新文件
作用：
移动文件。
重命名文件。
重命名示例：
mv test-copy.txt test-renamed.txt
将 test-copy.txt 改名为 test-renamed.txt。
移动示例：
mv test.txt ~/CyberSecurity/
将 test.txt 移动到 CyberSecurity 目录。
两者区别：
命令	主要作用
cp	复制文件，保留原文件
mv	移动文件或重命名
安全注意：
使用 mv 时要注意目标路径，避免意外覆盖已有文件。

七、文件类型识别
9. file：识别文件类型
命令：file 文件名称
作用：
识别文件实际类型，而不是单纯根据扩展名判断。
实际操作：
file test.txt
可能得到：
test.txt: ASCII text
执行：
file Day01.md
实际结果：
Day01.md: Unicode text, UTF-8 text
解读：
说明 Day01.md 是使用 UTF-8 编码的文本文件。
原理：
file 主要依据文件内容中的特征信息、魔数（Magic Number）以及文本编码等特征判断文件类型。
安全应用：
在安全分析中，文件扩展名可能被人为修改。
例如，一个实际为可执行文件的文件，可能被改名为 .txt。
使用 file 可以辅助判断文件真实类型，但不能单独作为文件安全性的证明。

八、文件搜索
10. find：查找文件和目录
基本命令：find 搜索路径 搜索条件
实际操作：
find test.tst
在当前目录及其子目录中查找名为 test.tst 的文件。
查找当前目录下所有普通文件：
find . -type f
参数解释：
参数	含义
find	查找命令
.	从当前目录开始
-type	指定查找对象类型
f	普通文件
d	目录
只查找目录：
find . -type d
按名称查找：
find . -name "*.txt"
查找当前目录及子目录中所有以 .txt 结尾的文件。
安全应用：
在服务器安全检查中，可以利用 find 查找：
特定配置文件。
可疑文件。
特定权限的文件。
指定目录下的文件。

九、Day 1 命令速查表
命令	作用	示例
pwd	查看当前目录	pwd
ls	查看目录内容	ls -lah
cd	切换目录	cd /home/kali
mkdir	创建目录	mkdir test
touch	创建文件	touch test.txt
cat	查看文件内容	cat test.txt
cp	复制文件	cp a.txt b.txt
mv	移动或重命名	mv a.txt b.txt
file	识别文件类型	file test.txt
find	搜索文件和目录	find . -type f

十、Day 1 实际操作记录
本次学习中完成了以下操作：
1.创建 CyberSecurity 学习目录。
2.创建 Linux 子目录。
3.创建 Day01.md 学习记录文件。
4.创建 test.tst 和 test.txt 测试文件。
5.使用 cp 复制文件。
6.使用 cat 查看文件内容。
7.使用 file 识别文件类型。
8.使用 find 搜索指定文件。
9.使用 mv 重命名文件。
学习环境已经能够正常运行 Kali Linux，基础文件操作命令均已完成实践。

十一、学习总结
今天主要学习了 Linux 文件系统的基础操作。
掌握了如何通过终端管理文件和目录，理解了文件复制、移动、重命名、搜索及文件类型识别的基本原理。
其中，ls -l 可以帮助检查文件权限和所有者，find 可以帮助定位文件，file 可以辅助识别文件真实类型。
这些命令不仅是 Linux 日常操作的基础，也是后续学习 Linux 系统管理、网络安全分析和安全工具使用的重要基础。
# my-security-journey
我的网络安全学习记录
2026年12月12日，在OverThe:Bandit，用SSH连上bandit.labs.overthewire.org
端口为2220，用户名：bandit0，密码与用户名一致
第一关：使用cat查看文件获得密码
第二关：用"cat ./-"表示相对路径，shell就知道它是文件,或者cat /home/bandit1/-。
       文件名以 “- ”开头，部分命令会把它识别成参数，这个写法里 ./ 规避了该问题
cd~:回到家目录
cd/：回到根目录
第三关：首先得在家目录inhere文件夹中找出隐藏文件用“ls -a"，-a是all，把“.”开头的隐藏文件显示出来。
       其次文件夹里有空格，shell会按空格拆成几个独立的参数，就会识别文件失败，正确的应是使用相对路径+"\";
       如：cat ./--spaces\ in\ this\ filename--
第四关：技巧与第三关一致
第五关：此关的inhere文件夹中有多个-file文件，当中只有一个是可阅读文本包含着密码，其他当中都是二进制乱码。我们可以用cat ./逐个打开查看，但是效率太低了。那么我们就可以用到“for f in ./-file*; do echo "$f"; file "$f"; done”
这条是 bash 循环，逐条拆解：
bash
for f in ./-file*; do echo "$f"; file "$f"; done
整体逻辑
遍历当前目录里名字以  -file  开头的文件，每个文件先打印文件名，再用  file  命令判断文件类型，避开二进制乱码文件
分段拆解
1.  for f in ./-file* 
-  f ：循环变量，每次保存一个匹配到的文件名
-  ./ ：当前目录
-  -file* ：通配，匹配以  -file  开头的任意名称（注意文件名开头是横杠）
2.  ; do ：分隔语句，开始循环体
3.  echo "$f" ：输出当前文件名，加引号防止文件名含空格出错
4.  file "$f" ： file  工具读取文件，输出它的类型（文本/ELF/图片等）
5.  ; done ：循环结束标记

1. 统计文件个数
find . -name "*.java" |wc -l
2. 统计文件行数
find . -name "*.java" |xargs cat|wc -l
3. 统计文件行数并过滤空行
find . -name "*.java" |xargs cat|grep -v ^$|wc -l
4. 统计文件个数并计算每个文件的行数
find ./ -iname "*.java"|xargs wc -l


https://download.oracle.com/otn/java/jdk/8u221-b11/230deb18db3e4014bb8e3e8324f81b43/jdk-8u221-windows-x64.exe?AuthParam=1565927081_22b5f42fb653c2bb08736a15327743f5
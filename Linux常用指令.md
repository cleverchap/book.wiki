1. 统计文件个数
find . -name "*.java" |wc -l
2. 统计文件行数
find . -name "*.java" |xargs cat|wc -l
3. 统计文件行数并过滤空行
find . -name "*.java" |xargs cat|grep -v ^$|wc -l
4. 统计文件个数并计算每个文件的行数
find ./ -iname "*.java"|xargs wc -l

1. …or create a new repository on the command line
```
echo "# book" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/cleverchap/book.git
git push -u origin master
```
2. …or push an existing repository from the command line
```
git remote add origin https://github.com/cleverchap/book.git
git push -u origin master
…or import code from another repository
You can initialize this repository with code from a Subversion, Mercurial, or TFS project.
```
3. git配置代理
```
git config --global http.proxy http://用户名:密码@proxyhk.huawei.com:8080
```
4. 出现HTTP request failed
```
loning into 'floatbuttonmemo'…
error: server certificate verification failed. CAfile: /etc/ssl/certs/ca-certificates.crt CRLfile: none while accessing https://github.com/cleverchap/floatbuttonmemo.git/info/refs
fatal: HTTP request failed
```
> 解决办法：
```
git config --global http.sslVerify false
http://blog.csdn.net/gdfsbingfeng/article/details/49947001
```
5. @符号怎么办
> @用%40代替就行
6. 使用git log查看一段代码的修改记录
```
git log -L100,130:src/com/example.java
```

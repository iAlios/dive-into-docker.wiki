从最新 1.7.0-dev 代码，阅读最新代码，方便我们掌握最新的 docker 是怎么运行的

	# 统计测试以外的golang 代码行数和单词数
	find . -name "*.go" -exec wc {} \; |grep -v "_test" |sort -u |awk -F" " '{a+=$1;b+=$2}END{print a, b}'

通过上面命令来获取到仓储中所有 go 代码的行数和单词数：

	$ find . -name "*.go" -exec wc {} \; |grep -v "_test" |sort -u |awk -F" " '{a+=$1;b+=$2}END{print a, b}'
	103122 353743

主要的目录如下：

######[1. docker 目录结构](./docker-%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
######[2. docker 指令执行](./docker-%E6%8C%87%E4%BB%A4%E6%89%A7%E8%A1%8C)
######[3. command 解析分析](./command-%E8%A7%A3%E6%9E%90%E5%88%86%E6%9E%90)

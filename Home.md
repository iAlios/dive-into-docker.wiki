从最新 1.7.0-dev 代码，阅读最新代码，方便我们掌握最新的 docker 是怎么运行的

	# 统计测试以外的golang 代码行数和单词数
	find . -name "*.go" -exec wc {} \; |grep -v "_test" |sort -u |awk -F" " '{a+=$1;b+=$2}END{print a, b}'

通过上面命令来获取到仓储中所有 go 代码的行数和单词数：

	$ find . -name "*.go" -exec wc {} \; |grep -v "_test" |sort -u |awk -F" " '{a+=$1;b+=$2}END{print a, b}'
	103122 353743

主要的目录如下：

1. [docker 目录结构](https://github.com/iAlios/dive-into-docker/wiki/Docker-%E6%8C%87%E4%BB%A4%E5%88%86%E6%9E%90)
2. docker.go
3. command.go

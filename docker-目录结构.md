这里使用的是 docker v1.7.0-dev 版本的代码来分析，其主要的目录结构如下：

    $ ls -l
    total 4
    d---rwx---+ 1 temp None 0 Jun 12 19:19 bin
    d---rwx---+ 1 temp None 0 Jun 12 19:19 pkg
    d---rwx---+ 1 temp None 0 Jun 12 19:22 src     *** 代码存放的目录 ***

上述是代码结构，主要是 src 目录下的内容

    $ ls -l
    total 278
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 api               *** 主要是 client, server 执行指令集合 ***
    ----rwx---+ 1 liufei None 38427 Jun 12 19:22 AUTHORS
    d---rwx---+ 1 liufei None     0 Jun 12 19:20 builder           *** Dockerfile Build内容 ***
    ----rwx---+ 1 liufei None 63218 Jun 12 19:22 CHANGELOG.md
    d---rwx---+ 1 liufei None     0 Jun 12 19:20 cliconfig         *** cli 配置相关 ***
    d---rwx---+ 1 liufei None     0 Jun 12 19:20 contrib
    ----rwx---+ 1 liufei None 15031 Jun 12 19:22 CONTRIBUTING.md
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 daemon            *** daemon 执行过程 ***
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 docker            *** docker 引导器，主要执行启动过程 ***
    ----rwx---+ 1 liufei None  7298 Jun 12 19:22 Dockerfile
    ----rwx---+ 1 liufei None   960 Jun 12 19:22 Dockerfile.simple
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 dockerinit        *** cli 配置相关 ***
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 docs              *** docker 官方文档 ***
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 experimental
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 graph
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 hack
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 image
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 integration-cli
    ----rwx---+ 1 liufei None 10765 Jun 12 19:22 LICENSE
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 links
    ----rwx---+ 1 liufei None 21445 Jun 12 19:22 MAINTAINERS
    ----rwx---+ 1 liufei None  3368 Jun 12 19:22 Makefile
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 man
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 nat
    ----rwx---+ 1 liufei None   638 Jun 12 19:22 NOTICE
    d---rwx---+ 1 liufei None     0 Jun 12 19:21 opts
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 pkg
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 project
    ----rwx---+ 1 liufei None 12509 Jun 12 19:22 README.md
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 registry
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 runconfig
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 trust
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 utils
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 vendor
    ----rwx---+ 1 liufei None    10 Jun 12 19:22 VERSION
    d---rwx---+ 1 liufei None     0 Jun 12 19:22 volume

从结构来看，主要是通过 docker/ 目录中的内容来完成控制台上的指令执行，并处理相应的指令，初步了解 docker 使用 reflect 来反射所有在 api 中注册的所有以 "Cmd" 开头的指令，得到对应的函数之后，传递相应的参数来指令的执行。
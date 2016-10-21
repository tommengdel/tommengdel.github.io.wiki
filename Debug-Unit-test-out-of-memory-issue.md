背景： 最近Work在一个项目上，使用mvn install 和mvn cobertura:cobertura-integration-test run unit test的时候，遇到了Out of memory issue - 显示是PermGen Space Out of memory
工具： Visual VM, Maven, Eclipse, Eclipse Memory Analyser插件

步骤如下：
1. 打开Visual VM，启动mvn install命令

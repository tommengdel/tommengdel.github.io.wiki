背景： 最近Work在一个项目上，项目使用Maven Surefire插件运行unit test, 使用mvn install 和mvn cobertura:cobertura-integration-test run unit test的时候，遇到了Out of memory issue - 显示是PermGen Space Out of memory. 
工具： Visual VM, Maven, Eclipse, Eclipse Memory Analyser插件  

步骤如下：  
1. 打开Visual VM，启动mvn install命令, 总共可以看到两个Thread
 ![](https://github.com/tommengdel/tommengdel.github.io/blob/master/images/1/mvn%20thread.png)  
由图中可以看到，首先启动的是Launcher进程，但是具体执行Unit Test的，是surefire.booter.ForkedBooter.   
2. 出现错误：PermGen space Out of memory (在surefire中) ,其最大Perm Gen space为85, 983, 232 Kb  
![](https://github.com/tommengdel/tommengdel.github.io/blob/master/images/1/surefire%20permgen.png)  
3.我使用Maven OPTS试图配置Max Perm Size大小为512M，结果只修改了lanucher进程的Max Perm Size， surefire进程的Max Perm Size仍维持旧值。   
`export MAVEN_OPTS="-Xmx2048m -XX:MaxPermSize=512m"`
从下图可以看到lanucher进程的PermGen Space改掉了
![](https://github.com/tommengdel/tommengdel.github.io/blob/master/images/1/launcher%20permgen.png)
然而Surefire进程还是报错

从此处可以得出结论 Maven_opts并不能正确配置Surefire plugin插件的PermGen space大小。
最后找到了解决方案， 在POM文件中，对应Surefire plugin处，配置其perm gen size大小。  
```
<plugin>    
  <groupId>org.apache.maven.plugins</groupId>  
  <artifactId>maven-surefire-plugin</artifactId>  
  <version>2.18.1</version>  
  <configuration>  
    <argLine>-Xmx512m -XX:MaxPermSize=512m -XX:PermSize=216m</argLine>  
  </configuration>  
</plugin>
```
  
重新run过之后，问题解决。
后续：我下载了Eclipse的Memory Analyser插件，这个可以用于分析Dump文件。 但是后来确实是内存配置不足，也就不需要分析Dump了。 

感想:这个问题看起来似乎很难处理，但是抽丝剥茧之后也很快解决了。

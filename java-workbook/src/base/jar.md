# 什么是jar?
是java的包的归档包，基于zip后缀为jar的文件

# 普通jar
类库，给别的项目引用 里面是class,META-inf元信息

# 可执行jar
打包好可以运行的，`META-INF/MANIFEST.MF` 里指定 `Main-Class`（入口 main 方法）。一般所有依赖都打进一个包。比如spring boot项目

### 1.0 beego 环境准备
`mi@mi-OptiPlex-7060:/work/space/go$ $GOPATH`
bash: /work/space/go: 是一个目录

`mkdir /work/space/go/src`

### 2.0 bee new

new 命令是新建一个 Web 项目，我们在命令行下执行 bee new <项目名> 就可以创建一个新的项目。但是注意该命令必须在 $GOPATH/src 下执行。最后会在 $GOPATH/src 相应目录下生成如下目录结构的项目：

`mi@mi-OptiPlex-7060:/work/space/go/src$ bee new workorder`

<pre>
2019/04/17 21:47:47 INFO     ▶ 0001 Creating application...
	create	 /work/space/go/src/workorder/
	create	 /work/space/go/src/workorder/conf/
	create	 /work/space/go/src/workorder/controllers/
	create	 /work/space/go/src/workorder/models/
	create	 /work/space/go/src/workorder/routers/
	create	 /work/space/go/src/workorder/tests/
	create	 /work/space/go/src/workorder/static/
	create	 /work/space/go/src/workorder/static/js/
	create	 /work/space/go/src/workorder/static/css/
	create	 /work/space/go/src/workorder/static/img/
	create	 /work/space/go/src/workorder/views/
	create	 /work/space/go/src/workorder/conf/app.conf
	create	 /work/space/go/src/workorder/controllers/default.go
	create	 /work/space/go/src/workorder/views/index.tpl
	create	 /work/space/go/src/workorder/routers/router.go
	create	 /work/space/go/src/workorder/tests/default_test.go
	create	 /work/space/go/src/workorder/main.go
2019/04/17 21:47:47 SUCCESS  ▶ 0002 New application successfully created!

</pre>


`mi@mi-OptiPlex-7060:/work/space/go/src$ sudo apt  install tree`

`mi@mi-OptiPlex-7060:/work/space/go/src$ tree -L 10`

<pre>
mi@mi-OptiPlex-7060:/work/space/go/src$ tree -L 10
.
└── workorder
    ├── conf
    │   └── app.conf
    ├── controllers
    │   └── default.go
    ├── main.go
    ├── models
    ├── routers
    │   └── router.go
    ├── static
    │   ├── css
    │   ├── img
    │   └── js
    │       └── reload.min.js
    ├── tests
    │   └── default_test.go
    └── views
        └── index.tpl

11 directories, 7 files

</pre>

### 3.0 bee run

我们在开发 Go 项目的时候最大的问题是经常需要自己手动去编译再运行，bee run 命令是监控 beego 的项目，通过 fsnotify监控文件系统。但是注意该命令必须在 $GOPATH/src/appname 下执行。

<pre>
mi@mi-OptiPlex-7060:/work/space/go/src/workorder$ bee run
______
| ___ \
| |_/ /  ___   ___
| ___ \ / _ \ / _ \
| |_/ /|  __/|  __/
\____/  \___| \___| v1.10.0
2019/04/17 21:59:45 INFO     ▶ 0001 Using 'workorder' as 'appname'
2019/04/17 21:59:45 INFO     ▶ 0002 Initializing watcher...
main.go:5:2: cannot find package "github.com/astaxie/beego" in any of:
	/usr/local/go/src/github.com/astaxie/beego (from $GOROOT)
	/work/space/go/src/github.com/astaxie/beego (from $GOPATH)
2019/04/17 21:59:45 ERROR    ▶ 0003 Failed to build the application: main.go:5:2: cannot find package "github.com/astaxie/beego" in any of:
	/usr/local/go/src/github.com/astaxie/beego (from $GOROOT)
	/work/space/go/src/github.com/astaxie/beego (from $GOPATH)

</pre>

解决方法

mi@mi-OptiPlex-7060:/work/space/go/src 下边分别执行

`go get github.com/astaxie/beego`

`go get github.com/beego/bee`


<pre>
mi@mi-OptiPlex-7060:/work/space/go/src/workorder$ bee run
______
| ___ \
| |_/ /  ___   ___
| ___ \ / _ \ / _ \
| |_/ /|  __/|  __/
\____/  \___| \___| v1.10.0
2019/04/17 22:20:48 INFO     ▶ 0001 Using 'workorder' as 'appname'
2019/04/17 22:20:48 INFO     ▶ 0002 Initializing watcher...
workorder/controllers
workorder/routers
workorder
2019/04/17 22:20:49 SUCCESS  ▶ 0003 Built Successfully!
2019/04/17 22:20:49 INFO     ▶ 0004 Restarting 'workorder'...
2019/04/17 22:20:49 SUCCESS  ▶ 0005 './workorder' is running...
2019/04/17 22:20:49.312 [I] [asm_amd64.s:1333]  http server Running on http://:8080
2019/04/17 22:22:58.249 [D] [server.go:2741]  |            ::1| 200 |     1.2871ms|   match| GET      /     r:/
2019/04/17 22:22:58.260 [D] [server.go:2741]  |            ::1| 200 |    110.618µs|   match| GET      /static/js/reload.min.js


</pre>


`我们打开浏览器就可以看到效果 http://localhost:8080/:`


### 4.0 pack version
pack 目录用来发布应用的时候打包，会把项目打包成 zip 包，这样我们部署的时候直接把打包之后的项目上传，解压就可以部署了：
version 命令 这个命令是动态获取 bee、beego 和 Go 的版本，这样一旦用户出现错误，可以通过该命令来查看当前的版本


## 5.0 generate 命令 && dockerize 命令

generate这个命令是用来自动化的生成代码的，包含了从数据库一键生成 model，还包含了 scaffold 的，通过这个命令，让大家开发代码不再慢

dockerize这个命令可以通过生成Dockerfile文件来实现docker化你的应用。




### 1.0 beego 环境准备
`mi@mi-OptiPlex-7060:/work/space/go$ $GOPATH`
bash: /work/space/go: 是一个目录

`mkdir /work/space/go/src`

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
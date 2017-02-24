国内无法访问到golang.org/x/tools/go/vcs这个地址

解决方法：使用https://github.com/golang/tools这个地址，下载tools包，然后将其move到GOPATH\golang.org\x目录下

$ go get https://github.com/golang/tools
$ mkdir -p /usr/share/gocode/src/golang.org/x/
$ mv /usr/share/gocode/src/github.com/golang/tools /usr/share/gocode/src/golang.org/x/
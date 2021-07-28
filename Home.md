## 1. 下载项目https://github.com/HyattJobs/proxy-debug.git
## 2. 运行项目
## 3. 访问 http://localhost:9980/proxy
## 4. 没地方放图片...填点界面的html
传输端口：远程待调试的调试端口（项目一的调试端口）
* 本地端口：给一个本地没有冲突的端口
* 远程地址：远程主机的地址（主机A地址）
* 远程端口：远程主机的端口（主机A端口）
* 远程用户：远程主机的用户（主机A用户）
* 远程密码：远程主机的密码（主机A密码）
* 代理地址：代理机地址（SOCKS5代理地址）
* 代理端口：代理机端口（SOCKS5代理端口）
* 代理用户：代理机用户
* 代理密码：代理机密码
```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <script type="text/javascript" src="https://cdn.bootcss.com/jquery/3.2.1/jquery.min.js"></script>
    <link href="https://cdn.bootcss.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet"/>
    <link href="/css/default.css" rel="stylesheet"/>
    <link rel="icon" href="/images/favicon.ico" type="image/x-icon"/>
    <meta charset="UTF-8"/>
    <title>Proxy管理</title>
</head>

<body>
<div class="contentDiv">

    <h5>《Proxy》Demo </h5>

    <legend>
        <strong>Proxy管理</strong>
    </legend>

    <form action="/proxy/create" method="post" class="form-horizontal">

        <input type="hidden" name="id" value=""/>

        <div class="form-group">
            <label for="book_name" class="col-sm-2 control-label">传输端口:</label>
            <div class="col-xs-4">
                <input type="text" class="form-control" id="transPort" name="transPort" value="5005"/>
            </div>
        </div>

        <div class="form-group">
            <label for="book_writer" class="col-sm-2 control-label">本地端口:</label>
            <div class="col-xs-4">
                <input type="text" class="form-control" id="localPort" name="localPort" value="5005"/>
            </div>
        </div>

        <div class="form-group">
            <label for="book_name" class="col-sm-2 control-label">远程地址:</label>
            <div class="col-xs-4">
                <input type="text" class="form-control" id="remoteHost" name="remoteHost" value="192.168.3.100"/>
            </div>
        </div>

        <div class="form-group">
            <label for="book_writer" class="col-sm-2 control-label">远程端口:</label>
            <div class="col-xs-4">
                <input type="text" class="form-control" id="remotePort" name="remotePort" value="22"/>
            </div>
        </div>

        <div class="form-group">
            <label for="book_name" class="col-sm-2 control-label">远程用户:</label>
            <div class="col-xs-4">
                <input type="text" class="form-control" id="remoteUser" name="remoteUser" value="rfro"/>
            </div>
        </div>

        <div class="form-group">
            <label for="book_writer" class="col-sm-2 control-label">远程密码:</label>
            <div class="col-xs-4">
                <input type="text" class="form-control" id="remotePasswd" name="remotePasswd" value="rfro!Q2w"/>
            </div>
        </div>

        <div class="form-group">
            <label for="book_introduction" class="col-sm-2 control-label">代理地址:</label>
            <div class="col-xs-4">
                <input class="form-control" id="proxyHost" name="proxyHost"
                          value="192.168.10.202"></input>
            </div>
        </div>

        <div class="form-group">
            <label for="book_introduction" class="col-sm-2 control-label">代理端口:</label>
            <div class="col-xs-4">
                <input class="form-control" id="proxyPort" name="proxyPort"
                          value="1080"></input>
            </div>
        </div>

        <div class="form-group">
            <label for="book_introduction" class="col-sm-2 control-label">代理用户:</label>
            <div class="col-xs-4">
                <input class="form-control" id="proxyUser" name="proxyUser"
                          value=""></input>
            </div>
        </div>

        <div class="form-group">
            <label for="book_introduction" class="col-sm-2 control-label">代理密码:</label>
            <div class="col-xs-4">
                <input class="form-control" id="proxyPasswd" name="proxyPasswd"
                          value=""></input>
            </div>
        </div>

        <div class="form-group">
            <div class="col-sm-offset-2 col-sm-10">
                <input class="btn btn-primary" type="submit" value="提交"/>&nbsp;&nbsp;
                <input class="btn" type="button" value="返回" onclick="history.back()"/>
            </div>
        </div>
    </form>
</div>
</body>
</html>
```

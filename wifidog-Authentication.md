WIFIDOG认证流程

**editor by cooboyno111**


**一. 用户上线**

1.用户访问网络，通过iptables将未认证的用户dnat到wifidog进程，wifidog通过307报文将用户重定向到认证服务器

2.用户打开认证服务器登录页面，输入用户名密码，发送认证请求

3.认证成功的话服务器会发送302报文，携带token信息重定向到wifidog页面。认证失败的话会返回失败页面

4.用户携带token信息向wifidog发起认证请求，wifidog再向认证服务器发起请求，认证成功后授权，并将用户重定向到成功页面

![IMG\_256](https://github.com/cooboyno111/kcptunbin/blob/master/3.png)

**二. 保活和下线**

1.wifidog会定时向认证服务器发送保活消息

2.当用户主动请求下线后，wifidog此时并没有下线

3.当wifidog再次发起保活请求时，认证服务器会告诉它用户已下线，此时wifidog会将用户下线

![IMG\_257](https://github.com/cooboyno111/kcptunbin/blob/master/4.png)

**三 基本协议**

1客户端首次连接到wifi后，浏览器请求将会被重定向到：

login/?gw\_address=%s&gw\_port=%d&gw\_id=%s&url=%s

2验证通过后，客户端被重定向到网关，url格式如下：

http://网关地址:网关端口/wifidog/auth?token=

wifidong会启动一个线程周期性地报告每一个用户的状态信息，并通过如下地址发送给认证

服务器：

auth\_server:/auth/?stage=

ip=

mac=

token=

incoming=

outgoing=

3认证服务器根据该状态信息决定是否允许该用户继续连接，并回复网关，回复格式为：Auth:状态码，

如:Auth:1

常用状态码：

0：AUTH\_DENIED，表示拒绝

1：AUTH\_ALLOWED，验证通过

4验证通过后，将重定向到如下地址：

portal/?gw\_id=%s

wifidog的ping协议

wifidog通过ping协议将当前状态信息发送给认证服务器，发送地址为：

http://auth\_sever/ping/?

gw\_id=%s

sys\_uptime=%lu

sys\_memfree=%u

sys\_load=%.2f

wifidog\_uptime=%lu

5认证服务器须返回一个“Pong”作为回应。

**四 扩展协议**

**五 DEMO服务器项目推荐**

https://github.com/KerwinKoo/go-wifidog-authserver

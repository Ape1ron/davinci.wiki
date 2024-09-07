# SSH



## 功能总览



- 交互式命令行
- 非交互式命令
- 自动化信息收集
- SCP 文件上传
- SCP 文件下载





## 交互式命令行



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci ssh shell -H 192.168.83.129 -P 22 -u root -p 123456
2024/09/07 12:13:58 [info] start ssh shell
Welcome to Ubuntu 18.04.6 LTS (GNU/Linux 5.4.0-150-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

75 updates can be applied immediately.
To see these additional updates run: apt list --upgradable

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Your Hardware Enablement Stack (HWE) is supported until April 2023.
Last login: Sat Sep  7 18:45:46 2024 from 192.168.83.1
root@ubuntu:~# pwd
/root
root@ubuntu:~# exit
logout
```



除了密码，也支持私钥认证：

```bash
./davinci ssh shell -H 192.168.83.129 -P 22 -u root -f id_rsa
```





## 非交互式命令



```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci ssh exec -H 192.168.83.129 -P 22 -u root -p 123456 -c "pwd"
2024/09/07 12:17:43 [info] execute: pwd
/root
```





## 自动化信息收集

收集逻辑就是执行下列命令

```
cmds := []string{
    "ls -al /",
    "ps -ef",
    "netstat -atlnp",
    "cat /etc/passwd",
    ”uname -a“,
    "env",
}
```



利用方式：

```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci ssh auto_gather -H 192.168.83.129 -P 22 -u root -p 123456
...
```





## SCP 文件上传



将本地的1.php上传到目标主机192.168.83.129的/tmp/1.php

```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci ssh upload -H 192.168.83.129 -P 22 -u root -p 123456 -s 1.php -t /tmp/1.php
2024/09/07 12:28:30 [info] source file(local) :  1.php
2024/09/07 12:28:30 [info] target file(remote):  /tmp/1.php
2024/09/07 12:28:31 [info] upload file success
```





## SCP 文件下载



将目标主机的/tmp/1.php下载至本地的1.php

```bash
┌──(root㉿kali)-[~/tools]
└─# ./davinci ssh download -H 192.168.83.129 -P 22 -u root -p 123456 -s /tmp/1.php -t ./1.php
2024/09/07 12:30:26 [info] source file(remote):  /tmp/1.php
2024/09/07 12:30:26 [info] target file(local) :  ./1.php
2024/09/07 12:30:27 [info] download file success
```




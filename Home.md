Welcome to the os-system-vmware wiki!

标题
VMware 11安装Mac OS X 10.10

准备工作
一、下载以上文件1. vm百度软件下载即可，版本都能满足需要，随意好了2. unlocker 206       链接：http://pan.baidu.com/s/1bnWTgIz 密码：5zgm3. Mac OS X 10.10镜像     链接：http://pan.baidu.com/s/1sj4ri5R 密码：y86w

二、基本步骤1. 虚拟机的安装下载Vmare Workstation，以管理员身份运行，安装，一直下一步即可。VM安装好后，注册码激活。
2. 插件安装
步骤一完成后，打开任务管理器，找到服务项，选择按名称排序，将框中四项全部停止运行。
然后打开下载的插件，解压unlocker206.zip文件，找到 unlocker206\win-install.cmd，右键以管理员身份运行，等待运行完即可。（完成这一步vmware才能识别OS X，路径不要有中文！！）。
3. Mac OS X 10.10的载入
相信你以上步骤已做好了，开启下面旅程吧。基本都是图片，所以很容易，just follow。
4. 开启安装
我遇到了如下问题，百度后知道 出现这种情况，只要找到并打开安装目录下的 XXXX.vmx 文件，使用记事本打开后，在 smc.present = "TRUE" 后添加“smc.version = 0”(建议您复制，不包括引号)后保存，问题即可解决。
重新启动
参考地址
http://jingyan.baidu.com/album/ff411625b9011212e48237b4.html。

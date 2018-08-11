# 创建共享文件夹
（参考《智能路由器开发指南》张永智，李章明著 2.1.1安装步骤，记录一个坑）
## 原本步骤
1. 安装增强功能
2. 设置共享文件夹及共享剪切板
3. 在 /etc/fstab 文件中添加一行
`share /mnt vboxsf rw 0 0`
其中share为主机共享给ubuntu的文件夹共享名
## 遭遇问题
重启后始终无法成功挂载share到/mnt下
## 查找原因
1. 是否在设置共享文件夹时未勾选`自动挂载`选项
尝试后，重启仍然挂载失败，进系统使用`mount`命令查看，发现share已经挂载成功，不过是挂载在`/media/sf_share`目录下
2. [网站](https://blog.csdn.net/gao1440156051/article/details/51590026)上查到一种说法：使用`/etc/fstab`下添加命令的方式挂载不正确，理由是系统启动调用`/etc/fstab`的顺序早于挂载`vboxsf`，因此无法执行成功，并且提供了一种方法，即将挂载命令`mount -t vboxsf sharing /mnt/share`添加到`/etc/rc.local`文件中；依葫芦画瓢，由于我的文件夹共享名为`share`，因此就用`share`替代`sharing`进行尝试，重启，发现还是挂载失败，查找系统日志，发现如下一行日志：
`kernel: [   13.385194] 00:00:00.039820 automount vbsvcAutoMountWorker: Shared folder 'share' was mounted to '/media/sf_share'`；采用`mount`命令查看，发现并没有`share`挂载的记录
3. **推测**：`share`这个名字被系统的某个进程预定了
3. 验证**推测**
* 将主机共享文件夹的共享名改为`share123`，路径还是`D:/share`
* 注释掉`/etc/rc.local'中添加的挂载命令，
* 在 /etc/fstab 文件中添加：
`share123 /mnt vboxsf rw 0 0`
* 重启，验证成功！

## 总结
- 书中那个步骤没什么问题，包括[网站](https://blog.csdn.net/gao1440156051/article/details/51590026)上找到的解决方案应该也问题不大（但是对方提的启动顺序的问题保留意见，我不知道是否因为版本变化了导致双方的结果不一致），但是文件夹共享名字有问题，不应该直接用`share`，不过暂时没去找这个名字被谁预定了
- 设置完`/etc/fstab`后，如果不想重启，可以考虑用命令进行挂载
`mount -t vboxsf <your shared folder name, but not named 'share', like 'share123'> <whick folder you want mount, like '/mnt'>`
或者挂载`/etc/fstab`中的所有项
`mount -a`
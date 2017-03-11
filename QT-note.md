# Welcome to the hello-world wiki for QT5.6.0!
# 修改字体、大小、颜色
## QLabel   
    QLabel *lab = new QLabel(tr("hello world"));    
    /* 设置字体：宋体，大小：18号，粗细：常规 */     
    lab->setFont(QFont("宋体"， 18， QFont::Normal));   
    /* 设置字颜色：红色 */  
    QPalette palette;  
    palette->setColor(QPalette::WindowText, Qt::red);
# 修改的应用ICON
可参考QT助手的“Setting the Application Icon”章节
## 基于window系统
### 无.rc文件时
1. 将图片转成.ico格式，如myapp.ico，并存在代码文件夹
2. 在工程的.pro文件中添加一行`RC_ICONS = mfd_app.ico`
3. 执行qmake重新生成Makefile和.exe可执行文件即可   

### 已存在.rc文件时， 如myapp.rc
1. 将图片转成.ico格式，如myapp.ico，并存在代码文件夹
2. 在myapp.rc中添加一行`IDI_ICON1               ICON    DISCARDABLE     "myappico.ico"`
3. 在.pro文件中添加一行'RC_FILE = myapp.rc'
4. 执行qmake重新生成Makefile和.exe可执行文件即可
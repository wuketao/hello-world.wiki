# Welcome to the hello-world wiki for QT5.6.0!
# 修改字体、大小、颜色
## QLabel   
    QLabel *lab = new QLabel(tr("hello world"));    
    /* 设置字体：宋体，大小：18号，粗细：常规 */     
    lab->setFont(QFont("宋体"， 18， QFont::Normal));   
    /* 设置字颜色：红色 */  
    QPalette palette;  
    palette->setColor(QPalette::WindowText, Qt::red);
## 利用setStyleSheet进行设置
   label->setStyleSheet(tr("color: red; background-color: rgb(0, 255, 255)"));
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

# 窗口布局-qdesigner
## 让部件跟随窗口变化而变化
### 设置顶级布局管理器
    顶级布局管理器的对象可以是QWidget，设置 Lay Out Vertically 即可
## 在某个控件如QWidget内进行布局
### Lay Out In a Grid
    1、先把部件大概摆放好
    2、tool->Form Editor->Lay out In a &Grid 或者快捷键 Ctrl + G
### Lay Out Vertically / Lay Out Horizontal 与 Lay Out In a Grid类似
## QScrollArea
### 去边框
    1、属性frameShape -> NoFrame
    2、若希望从代码修改：setFrameShape(QFrame::NoFrame);
### 设置颜色
    styleSheet->background-color:white; // 设置成白色

# sqlite
## 加密：可用sqlcipher

# Qt之模式、非模式、半模式对话框
## 模式对话-阻止访问应用程序其他窗口
    1、对话框采用 exec() 来显示
    2、setWindowModality(Qt::ApplicationModal)
       setModal(true);
       show(); (or exec();)
## 非模式-在访问子窗口时，仍可以访问父窗口
## 半模式-在访问子窗口时，父窗口会随子窗口的进度变化，但仍无法访问父窗口？（这里不太确定，待定！）

# qt 打包发布
## qt自带拷贝动态库工具-windeployqt
    1、生成release版本的app.exe并将之复制到某个空文件夹
    2、执行：C:\Qt\Qt5.8.0\5.8\mingw53_32\bin\windeployqt app.exe
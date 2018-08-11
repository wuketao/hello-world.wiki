# 字符串颜色、光标位置及字符删除
[参考地址](https://www.student.cs.uwaterloo.ca/~cs452/terminal.html)
## 终端打印显示中，基于光标的字符串快速删除码，可配合类似`printf()`这样的函数进行格式化输出显示
Code|Effect
-|:-
"\033[2J"|Clear the screen.
"\033[H"|Move the cursor to the upper-left corner of the screen.
"\033[**r**;**c**H"|Move the cursor to row **r**, column **c**. Note that both the rows and columns are indexed starting at 1.
"\033[?25l"|Hide the cursor.
"\033[K"|Delete everything from the cursor to the end of the line.
## 可通过添加功能码改变终端字符颜色，根据调试经验来看，一般颜色功能码只影响其后的`%s`的颜色，一直持续到其他颜色功能码出现
Code|Effect
-|:-
"\033[0m"|Reset special formatting (such as colour).
"\033[30m"|Black text.
"\033[31m"|Red text.
"\033[32m"|Green text.
"\033[33m"|Yellow text.
"\033[34m"|Blue text.
"\033[35m"|Magenta text.
"\033[36m"|Cyan text.
"\033[37m"|White text.

## example
```
        int i;
        char *buf[5] = {"Hello world",
                        "I want to see good thing",
                        "This is new day",
                        "Is luck job",
                        "Smile, health, long"};
        for (i = 0; i < 1000; i++)
        {
                printf("\r\033[K\033[31m%s\033[36m%s", buf[i % 5], buf[(i + 1) % 5]);
                fflush(stdout);
                usleep(200000);
                printf("\r\033[K\033[32m%s", buf[++i % 5]);
                fflush(stdout);
                usleep(200000);
                printf("\r\033[K\033[33m%s", buf[++i % 5]);
                fflush(stdout);
                usleep(200000);
        }
```
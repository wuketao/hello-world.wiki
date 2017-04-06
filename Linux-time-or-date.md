# 系统时间设置
    date -s datestring
若是不以加号作为开头，则表示要设定时间，而时间格式datestring： MMDDhhmm[[CC]YY][.ss]，其中 MM 为月份，DD 为日，hh 为小时，mm 为分钟，CC 为年份前两位数字，YY 为年份后两位数字，ss 为秒数
# RTC时钟，硬件时钟
## 系统时间与硬件时钟同步
     /× 将系统时间同步为硬件时间 ×/
    hwclock -w
     /× 将硬件时间同步为系统时间 ×/
    hwclock -s 
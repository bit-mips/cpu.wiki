# hilo

## 寄存器

hi 32位

lo 32位

## 接口

|信号|方向|位数|说明|
|:-:|:-:|:-:|:-:|
|`clock`|in|1|时钟输入|
|`reset`|in|1|复位信号|
|`raddr`|in|2|读取hilo的值, hi地址2'b01, lo地址2'b10|
|`r_data`|out|32|读出的数据|
|`w_hi`|in|1|是否要写入hi|
|`hi_data`|in|32|写入hi的数据|
|`w_lo`|in|1|是否要写入lo|
|`lo_data`|in|32|写入lo的数据|
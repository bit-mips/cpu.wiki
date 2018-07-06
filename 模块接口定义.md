# `IF`

## 时钟复位信号

`clock`(cpu核心时钟)

`reset`(高电平有效、同步复位)

## 指令存储接口

### 指令cache接口

`[31:0] ibus_address`

`ibus_read`

`[31:0] ibus_data`

`ibus_stall`

`ibus_error` (取值出现问题,则产生异常)

`ibus_burst`

### 指令cache接口时序

第一个时钟上升沿`ibus_read`置高电平、同时给出`ibus_address`


第三个时钟上升沿读取`ibus_data`，若预期读失败后给出`ibus_stall`。

## FIFO接口

`[31:0] output_inst_address`

`[31:0] ouput_instruction`

`output_full` (fifo的反馈信号,作为IF的输入)

`output_valid` (IF的输出)

### FIFO接口时序

在时钟上升沿，给出`output_valid`的信号，若为高电平，且`output_full`为低电平，则同时给出`output_address`和`output_instruction`的值

## 转移接口

`[31:0] branch_address`

`[31:0] branch_inst_addr`

`branch_valid`

### 转移接口时序

在时钟上升沿读取`branch_valid`的信号，若为高电平，则同时读取`branch_inst_address`信号

# ID

## 时钟复位信号

`clock`(cpu核心时钟)

`reset`(高电平有效、同步复位)

## Regfile访问接口

`[4:0] reg_s`

`[4:0] reg_t`

`[31:0] reg_s_data`

`[31:0] regt_t_data`

`[4:0] reg_id_d` (解决先写后读问题,给出需要上锁的寄存器,若不需要锁,则为0寄存器)

`reg_stall`

### Regfile访问接口时序

时钟上升沿读取`rs`,`rt`的值, 同时判断`[31:0] lock`的相应位是否为0，若为0，则读出相应的寄存器的值

锁寄存器阶段,在时钟上升沿读取`lock_d`的值,同时将相应的`rd`加锁

## 前一级FIFO接口

`[31:0] input_inst_address`

`[31:0] input_instruction`

`input_empty`

`input_enable` (告知前一级FIFO,ID准备好接收信号)

### 前一级FIFO接口时序

在时钟上升沿，读取`output_empty`的信号，若为低电平，则在下一时钟上升沿读取`output_address`和`output_instruction`的值

## 后一级FIFO接口

`[4:0] output_write_reg` (若不需写入寄存器，则赋为零号寄存器)

`[31:0] output_operand1`

`[31:0] output_operand2`

`[31:0] output_inst_address`

`[31:0] output_instruction`

`output_valid`

`output_full`

### 后一级FIFO接口FIFO时序

在时钟上升沿，给出`output_valid`的信号，若为高电平，且`output_full`为低电平，则同时给出`output_address`、`output_instruction`、`output_operator`、`output_operator_type`、`output_write_reg`、`output_operand1`、`output_operand2`的值

# EX

## 时钟复位信号

`clock`(cpu核心时钟)

`reset`(高电平有效、同步复位)

## 前一级FIFO接口

`[7:0] input_operator`

`[1:0] input_operator_type`

`[4:0] input_write_reg` (若不需写入寄存器，则赋为零号寄存器)

`[15:0] input_operand1`

`[15:0] input_operand2`

`[31:0] input_inst_address`

`[31:0] input_instruction`

`input_empty`

`input_enable` (告知前一级FIFO,EX准备好接收信号)

## 后一级FIFO接口

`[31:0] output_result`

`[4:0] reg_d`

`output_full`

`output_valid`

## Cache访问接口

`output_read`

`output_write`

`output_address`

`output_byteenable`

`[31:0] output_data`

`output_cache_stall`

## 转移接口

`[31:0] branch_address`

`[31:0] brach_inst_address`

`brach_valid`

# MEM

## 时钟复位信号

`clock`(cpu核心时钟)

`reset`(高电平有效、同步复位)

## 前一级FIFO接口

`[31:0] input_result`

`[4:0] reg_d`

`input_empty`

`input_enable`

## 后一级FIFO接口

`[31:0] output_result`

`[4:0] reg_d`

`output_full`

`output_valid`

## Cache 访问接口

`[31:0] input_data`

`input_valid` (Cache准备好数据)

`input_enable` (Mem准备好接收,高电平有效,Men单独写一个模块判断当前处理能力,并及时将该信号置低)

# WB

## 时钟复位信号

`clock`(cpu核心时钟)

`reset`(高电平有效、同步复位)

## 前一级FIFO

`[31:0] input_result`

`[4:0] reg_d`

`input_empty`

`input_enable`

## Regfile访问接口

`[4:0] reg_wb_d`

`[31:0] output_data`

# Regfile

## 时钟复位信号

`clock`(cpu核心时钟)

`reset`(高电平有效、同步复位)

## 存取访问信号

`[4:0] reg_s`

`[4:0] reg_t`

`[31:0] reg_s_data`

`[31:0] regt_t_data`

`[4:0] reg_if_d` (解决先写后读问题,给出需要上锁的寄存器,若不需要锁,则为0寄存器)

`[4:0] reg_wb_d` (写回地址,并解锁寄存器,若不写回则置为0)

`reg_stall` (该阶段要读取的寄存器的值被锁，需要`id`阶段暂停)

# 数据Cache

## 时钟复位信号

`clock`(AXI时钟)

`areset`(低电平有效、异步复位)

## 存取访问接口

`[31:0] input_address`

`[31:0] input_data`

`[3:0] input_byteenable`

`input_read`

`input_write`

`output_cache_stall`

`[31:0] output_read_data`

`output_write_response`

## AXI接口

### Global Signals

`aclk`

`areset`

### write address channel signals

`[31:0] awaddr`

`[7:0] awlen` (作为burst一次性传输数据的大小, length = awlen[7:0] + 1)

`[2:0] awsize` (作为burst数据的宽度,32位时指定为 0b101)

`awburst`  

`[2:0] awprot` ([0]指定特权级, [1]指定访问保护, [2]指定数据访问还是指令访问)

`awvalid` (表明写地址已经准备好)

`awready` (表明准备好接收地址)

### write data channel signals

`[31:0] wdata`

`wstrb` (实现byteenable的功能)

`wlast` (指明burst的最后一次传输)

`wvalid` (表明写数据准备好)

`wready` (表明slave准备好接收)

### write response channel signals

`bresp` (表明写入的状态, 可选)

`bvalid` (表明回应信号有效)

`bready` (表明回应信号准备好)

### read address channel signals

`araddr`

`arlen` (burst传输数据的大小)

`arsize` (burst传输数据的宽度)

`arprot` (指明保护模式,特权级,数据还是指令访问)

`arvalid` (读地址有效)

`arready` (准备好读地址)

### read data channel signals

`rdata`

`rresp` (表明读数据的状态,可选)

`rlast` (burst传输的最后一个信号,可选)

`rvalid` (读数据有效)

`rready` (准备好读数据)


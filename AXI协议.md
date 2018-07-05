# AXI接口

## Global Signals

`aclk`

`areset`

## write address channel signals

`awid` (作为此次发送请求的标号,完成后随信号返回)

`[31:0] awaddr`

`[7:0] awlen` (作为burst一次性传输数据的大小, length = awlen[7:0] + 1)

`[2:0] awsize` (作为burst数据的宽度,32位时指定为 0b101)

`awburst` 

`[3:0] awcache` (指定内存编码方式) 

`[2:0] awprot` ([0]指定特权级, [1]指定访问保护, [2]指定数据访问还是指令访问)

`awqos` (指定服务质量,值越大,越好，可以当作一种优先级, AXI connector不支持)

`awregion` (通过一个接口控制多个接口 AXI connecto不支持)

`awuser` (指定通道的使用者编号)

`awvalid` (表明写地址已经准备好)

## write data channel signals

`wid`

`[31:0] wdata`

`wstrb` (实现byteenable的功能)

`wlast` (指明burst的最后一次传输)

`wuser`

`wvalid` (表明写数据准备好)

`wready` (表明slave准备好接收)

## write response channel signals

`bid`

`bresp` (表明写入的状态)

`buser`

`bvalid` (表明回应信号有效)

`bready` (表明回应信号准备好)

## read address channel signals

`arid`

`araddr`

`arlen` (burst传输数据的大小)

`arsize` (burst传输数据的宽度)

`arlock` (在AXI3里面有,AXI4取消)

`arcache` 

`arprot` (指明保护模式,特权级,数据还是指令访问)

`arqos`

`arregion`

`aruser`

`arvalid` (读地址有效)

`arready` (准备好读地址)
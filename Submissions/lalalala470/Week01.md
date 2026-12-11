第一题：
模拟执行发生的交易value不变value=0 实际发生交易value数值变化value=7 
原因：模拟交易可以运行代码但是不会持久改变链上状态 实际交易成功后会改变状态并保存
第二题：
from: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
to: 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0
last caller:0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0
为什么？：caller直接调用statebox lastcaller记录直接调用者地址 to指from直接作用的对象
第三题：
合约状态变了吗？：没变
交易成功了吗？：没成功
实际支付了多少？：gas费 14142051025323Wei
为什么交易失败了还要支付？：因为执行了交易的过程 已经消耗了计算资源

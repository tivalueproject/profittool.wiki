# Supernode Profit Tool User Guide - 超级节点收益工具用户指南
This tool is used for TiValue spos supernode to count minting profits in period, calculate the amount needed to paid to each user, and pay profit to users.  
该工具用于辅助TiValue spos超级节点统计周期内的铸币收益，计算每个用户发放的收益数量，并发给用户。

The supernode administrator needs to define a cycle for profits(e.g. every working day, 15:00), and whenever use this tool at that time, the total minting tv in the period and the amount to pay for each user could be calculated and exported into excel.  
超级节点管理者需要确定一个收益统计周期（比如每个工作日15：00统计和发放），然后每次在此时刻使用此工具，可计算出指定超级节点地址的周期内产出和每个用户的应发收益，统计完成之后会生成excel表。

Once amount to pay in excel is correct after check, the profit for each can be sent. The private key is needed when sending profits. For the purpose of security, it is suggested that the private key is stored in the USB flash disk, isolating from the network, and input it only when paying the profits.  
对excel进行核对确认无误后，可以一键发放收益。发放收益时需要输入出账地址的私钥。安全起见，建议将挖矿收益发放地址设置为冷钱包地址，并将其私钥保存在U盘或其它安全的地方与网络隔离，仅在每次发放收益时输入私钥。

The formula for the profits is as below:  
**The leasing reward to user A = (The balance leasing to the supernode from user A and lasting the full period /The balance leasing to the supernode from all users and lasting the full period + the balance for the supernode itself) * all minting tv coins in the period * (1 - feerate for the supernode)**  
收益计算公式如下：  
**给用户A的租赁奖励 = (用户A抵押给该超级节点并经过完整周期的余额/所有用户抵押给该超级节点并经过完整周期的余额+超级节点自身的余额) * 周期内所有铸币产出 * (1 - 超级节点费率)**

The profits payment transactions will attach such format attachment(encoded with base58):
````
PROFITS://<lease ID>|<period start height>|<period end height>
````
给用户发收益的交易会带有如下格式的备注(以base58编码)：
````
PROFITS://<租约ID>|<周期起始高度>|<周期结束高度>
````
e.g.  
例如：  
````
PROFITS://7D2QpHiLpi6tq4hEVYFfztMsAKyoPLGqB2WASjToi2QZ|1207541|1250607
````

# Install(for Linux) - 安装(在linux系统下)

## Install Python - 安装python
Install Python and PIP in your machine. Both Python 2.7 and 3 are supported. In this instruction, we just use Python 3.6 as example.  
在您的主机上安装Python和PIP，本项目支持在Python 2.7和3上运行。本文档以Python 3.6为例。
````
$ sudo apt-get install python3.6 python3-dev
$ curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
$ python3 get-pip.py
````

## Install git - 安装git
````
$ sudo apt-get install git
````

## Pull codes - 拉取代码
````
$ git clone https://github.com/tivalueproject/profittool.git
$ cd profittool
$ git submodule init
$ git submodule update
````

## Install pytvspos - 安装pytvspos
This tool depends on [pytvspos](https://github.com/tivalueproject/pytvspos), so the dependancies of pytvspos needs to be installed first.  
该工具依赖于项目[pytvspos](https://github.com/tivalueproject/pytvspos)。因此需要先安装pytvspos的依赖。

### install the required library - 安装项目所需的依赖库
````
$ pip3 install -r ./pytvspos/requirements.txt
````

## Install xlwt and xlrd - 安装 xlwt 和 xlrd
````
$ pip3 install xlwt
$ pip3 install xlrd
````

# Install(for Windows) - 安装(在windows系统下)

## Install Python - 安装python
Install Python and PIP in your machine. Both Python 2.7 and 3 are supported. In this instruction, we just use Python 3.6 as example.  
在您的主机上安装Python和PIP，本项目支持在Python 2.7和3上运行。本文档以Python 3.6为例。  

For windows user, you can download the lastest version of python and install it from its official website.  
windows用户可以从python官网下载最新版本的python直接安装：  
https://www.python.org/  

Make sure the **pip**(default is checked) in the Optional Features and the **Add Python to environment variables**(default is unchecked) in the Advanced Options are both checked, otherwise the pip3 command is not able to use, making the required libraries not able to install.   
安装时请注意在Optional Features中把**pip**勾选上（默认为勾选），并在Advanced Options中把**Add Python to environment variables**勾选上（默认没有勾选），否则pip3命令不能使用，无法安装项目依赖。

## Install git - 安装git
For windows user, you can download the lastest version of git and install it from its official website.  
windows用户可以从python官网下载最新版本的git直接安装：  
https://git-scm.com/downloads

## Install visual C++ 2015 build tool(windows only) - 安装visual C++ 2015 build tool(仅windows下需要)
Under windows, The visual C++ 2015 build tool is required for curve25519 lib for python3. If you have visual C++ 2015 full installed, you can skip this step, otherwise you need to download and install visual C++ 2015 build tool from microsoft website.  
在windows系统下,pytvspos的python3依赖库中的curve25519库需要用到visual C++ 2015 build tool.如果你的系统已经完整安装了visual C++ 2015，可以跳过此步，否则需要从微软官网下载和安装visual C++ 2015 build tool。  
http://download.microsoft.com/download/5/F/7/5F7ACAEB-8363-451F-9425-68A90F98B238/visualcppbuildtools_full.exe

## Pull codes - 拉取代码
Push \<WINDOWS ICON\>+R, then input cmd in the popup box and push Enter, the cmd window will be shown. Then swith into the diretory you want to install this tool in, e.g., input the following commands to switch into D:\tv:  
输入<windows徽标>+R, 在弹出的输入框输入cmd，然后回车。会出现cmd窗口。然后进入你想安装的盘符和目录，比如想安装在D:\tv目录下，则输入以下命令进入该目录：  
````
C:\Users\admin> d:
D:> mkdir \tv
D:> cd \tv
D:\tv>
````
Next, input the following commands to pull codes:  
然后在当前目录下输入以下命令拉取代码：  
````
D:\tv> git clone https://github.com/tivalueproject/profittool.git
D:\tv> cd profittool
D:\tv\profittool> git submodule init
D:\tv\profittool> git submodule update
````
## Install pytvspos - 安装pytvspos
This tool depends on [pytvspos](https://github.com/tivalueproject/pytvspos), so the dependancies of pytvspos needs to be installed first.  
该工具依赖于项目[pytvspos](https://github.com/tivalueproject/pytvspos)。因此需要先安装pytvspos的依赖。

### install the required library - 安装项目所需的依赖库
````
D:\tv\profittool> pip3 install -r ./pytvspos/requirements.txt
````

## Install xlwt and xlrd - 安装 xlwt 和 xlrd
````
D:\tv\profittool> pip3 install xlwt
D:\tv\profittool> pip3 install xlrd
````

# User guide - 使用说明
Run this command to start  
运行该命令启动  
liunx
````
$ python3 main.py
````
windows
````
D:\tv\profittool> py main.py
````

Then this Operation Menu appears. You can input 1,2,3,4 to Execute an operation, or 0 to quit.  
然后会出现这个操作菜单。输入1,2,3,4执行相应的操作，或者0退出。
````
Operation Menu:
1. Count profits from chain
2. Load profits data from excel
3. Pay profits
4. Print profits
0. Quit

Enter an option: 
````
## 1. Count profits from chain - 从链上统计收益
Inputing 1 can count the supernode profits since the given block number, and list all leases across the full period, calculate the amount to pay for each period, and export to excel automatically.(Need to select mainnet or testnet, and input supernode address, fee rate, last profits payment end height successively)  
输入1，可以统计从指定高度开始之后到当前确认区块的超级节点收益，并列出完整周期内该节点的所有租约，计算每个租约的应发收益，然后自动导出到excel。
（需要选择主网或测试网、并依次输入超级节点地址、超级节点费率、上次发送收益的区块高度）统计收益需要一定的时间，其过程中会显示当前统计进度。

````
Enter an option: 1
Choose mainnet(1) or testnet(2): 1
Chain_name:  mainnet
Enter address for supernode: tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q
Address:  tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q
Enter fee_rate for supernode: 0.2
Fee_rate:  0.2
Enter last profits payment end height: 777000
Last Height:  777000
Chain Height: 792314
Now Block:792314 Time: 2019-07-12 01:43:44
Last Block:777000 Time: 2019-07-11 02:29:08
calculating 777001 ==> 792283
777001 ==> 792283 minting_total: 277400000000
====================================
chain_name:		mainnet
address:		tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q
start_height:		777001
end_height:		792283
minting_total:		277400000000
fee_rate:		0.2
minting_average_balance:		1106348006563128
available_balance:		0
leases_total:		1500567580000000
====================================
address					lease_height	amount	amount_to_pay
tvQFC5obUm9ChjDFLKTKqBa7Si8NUXKPivR	758916	566580000000	83791916
tvBLKjXW8MrASXyCdYXaBozdTLDc27Bqdkt	660598	1000000000000000	147890706795
tv2ipwDoy3tBK5JfQ5U9u2y1cjDU2YAEmT8	765369	1000000000	147890
tvBLKjXW8MrASXyCdYXaBozdTLDc27Bqdkt	748543	500000000000000	73945353397
------------------------------------
total						1500567580000000	221919999998
Profits data saved into [tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q_792283.xls].
````
## 2. Load profits data from excel - 从excel加载数据

Inputing 2 can load profits data from excel, which is exported from option 1, then print it into screen.  
输入2，可以从选项1导出的excel加载收益数据，然后打印到屏幕。
````
Enter an option: 2
Enter excel filename: tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q_792283.xls
Profits data loaded from [tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q_792283.xls] successfully.
====================================
chain_name:		mainnet
address:		tvK9LthxPHcwMxxacyCH3u6sm3jpvRJFa4q
start_height:		777001
end_height:		792283
minting_total:		277400000000
fee_rate:		0.2
minting_average_balance:		1106348006563128
available_balance:		0
leases_total:		1500567580000000
====================================
address					lease_height	amount	amount_to_pay
tvQFC5obUm9ChjDFLKTKqBa7Si8NUXKPivR	758916	566580000000	83791916
tvBLKjXW8MrASXyCdYXaBozdTLDc27Bqdkt	660598	1000000000000000	147890706795
tv2ipwDoy3tBK5JfQ5U9u2y1cjDU2YAEmT8	765369	1000000000	147890
tvBLKjXW8MrASXyCdYXaBozdTLDc27Bqdkt	748543	500000000000000	73945353397
------------------------------------
total						1500567580000000	221919999998
````
## 3. Pay profits - 发放收益
Inputing 3 can pay profits to all leases' user from the profits data which is either counted from option 1 or loaded from option 2. You need to input an private key of an affordable address for all profits needed to pay.  
输入3，可以给所有租约用户发放收益，发放的收益数据来源可以是选项1刚计算得出的，也可以是选项2加载的。需要输入一个能负担得起所有应发收益的地址的私钥。
````
Enter an option: 3
Enter private key for sender: 

````
After inputing a valid private key, the paymanet transaction for all profits will be sent automatically. Then all successfuly sent trasactions will be exported into a excel postfixed with **_sent**. After a while, you can verify whether the sent transactions are successfully confirmed.  
输入合法的私钥后，发放所有收益的交易会自动发送。并且所有发送成功的交易会导出到一个后缀为 **_sent** 的excel文件。稍后可以通过交易id在区块浏览器上查询是否发送收益已成功到账。  

If any transactions sent failed, an excel postfixed with **_payfailed** is generated, whose format is the some with the excel exported from option 1, and can be loaded by option 2 then resend all failed transactions by option 3.  
如果有交易发送失败，则会生成一个后缀为 **_payfailed**的excel文件，该文件格式与选项1导出的文件完全一样，稍后可以直接通过选项2加载该文件然后通过选项3重新发送交易。

## 4. Print profits - 打印收益
Print the profits data on the screen.  
将收益数据打印到屏幕。

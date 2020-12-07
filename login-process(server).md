# 登录流程梳理  
登录流程包含几个步骤，按步骤顺序分别是：域名解析、登录验证和账号创建， 登录RoleServer。

## 域名解析：
客户端先进行域名解析，就近获得离自己最近的AS的Nginx服务器IP地址访问Nginx服务器后获得一个LoginServer节点的IP。
### 流程图:
![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/dns.jpg)

## 登录验证和账号创建：
### 登录验证
* 客户端进行登录时需要上传数据：
    - 平台类型：根据平台类型对玩家账号和密码验证。
    - 平台账号、密码：玩家登录的账号和密码；游客创建时不用提供。
    - 登录设备信息、IP：登录成功后用于记录本次登录的设备信息。
    - 渠道、渠道签名、设备类型：用于验证渠道合法。
    - 客户端包体id：验证客户端包体合法。
* 客户端的登录方式：
    - 游客登录：
        - 游客登录时，玩家客户端不上传平台账号和密码时，LoginServer会创建游客账号和密码并在登录验证成功后返回给客户端，此时创建的平台账号是不和任何sdk绑定的游客账号。
    - 平台账号登录：
        - 账号登录时，玩家客户端上传平台账号和密码，LoginServer会根据平台类型进行玩家的账号和密码验证。
* 客户端登录验证步骤：
    1. 客户端包体验证
    2. 登录渠道验证
    3. 白名单验证
    4. 账号密码验证

### 账号创建
* 账号数据：
    - 玩家id: id组成规则： 40bit（玩家索引）｜ 8bit（as区域id）｜ 16bit（数据库索引）
    - 玩家名字：字符串的玩家id
    - 平台账号
    - 平台类型
    - 密码
    - 账号创建时间
    - 账号是否激活
    - 设备号
* 账号创建步骤：
    1. 玩家id创建 ：首先通过gs区域的logiccenter节点获取accountdb数据库account_sequence表的玩家索引；然后根据玩家索引对该as区域的roledb数据库数量进行取模获得对应的roledb数据库索引；最后玩家id的组成为40bit（玩家索引）｜ 8bit（as区域id）｜ 16bit（roledb_id），这样组成的作用：
		- LoginServer在处理已经创建的账号登陆时，根据玩家id位移得到玩家所属as区域id，从而操作该as区域的redis玩家缓存和选择RoleServer。
		- as区域在操作玩家存取数据时，根据玩家id位移得到roledb_id, 从而操作对应的roledb数据库。
   2. 账号数据创建 ：通过gs区域的logiccenter节点存储新建的账号数据到accountdb数据库的account。

### 流程图
![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/login-1.jpg)

## 登录RoleServer
服务器完成了上述的账号登录和账号创建后，LoginServer会进行选择合适的RoleServer作为玩家的代理节点，任何as区域的LoginServer都能对所有的玩家（玩家id包含对应的as区域）进行账号登录以及选择RoleServer，过程中所操作的roledb和redis是在玩家所属的as区域。

### 选择RoleServer
* 涉及的redis
	1. as区域节点相关cache
		- 记录该as区域上全部有效RoleServer节点的节点名和IP
	2. as区域玩家相关cache
		- 玩家登录锁cache
		- 玩家相关cache可用标志
		- 玩家cache
			- 玩家分配到的RoleServer节点名
			- 玩家状态：
				- LoginServer登录完成
				- RoleServer登录完成
				- 玩家退出
		- RoleServer节点已完成登陆的玩家cache's key列表
		- 玩家授权码：crypt（玩家id+时间戳+登陆的roleserver节点名）
		- RoleServer节点所有玩家cache's key列表
* 涉及的db：
	1. roledb ： 每个as区域有多个roledb，用于存取玩家业务数据，根据RoleServer在存取玩家数据时，会根据玩家id进行索引。
* 步骤
    1. 为该账号添加登录锁：通过尝试设置玩家登录锁cache，若失败，则表示为登录频繁，该账号已经处于登录流程。
   2. 判断redis可否用。
    3. 判断玩家是否顶号：通过获取玩家cache查看玩家的状态，若玩家状态处于RoleServer登录完成时需要进行顶号处理。
		- 顶号处理：从上述的玩家cache中获取到对应的RoleServer节点名，向该节点的gatewey服务发出踢出玩家通知；重新设置玩家cache的玩家状态为LoginServer登录完成。
	4. 当获取不到该玩家的玩家cache，则进行选择合适的RoleServer操作；首先通过as区域节点相关cache获取可用的所有RoleServer节点，然后在通过RoleServer节点已完成登陆的玩家cache's key列表统计数量，最后两者为参数得出人数最少的RoleServer作为本次玩家的代理节点。
	5. 选择出合适的RoleServer后添加玩家cache并且玩家状态设置为LoginServer登录完成，添加玩家cache's key到RoleServer节点所有玩家的玩家cache's key列表。
	6. 生成登录授权码：使用crypt生成授权码后设置到玩家授权码。
	7. 为该账号解开登录锁。
	8. LoginServer登录成功，返回选中的RoleServer节点ip和授权码给客户端。

### 客户端登录RoleServer
* 步骤
    1. 获取到了合适的RoleServer的IP和授权码后，客户端对RoleServer发起登录请求，请求数据包含:
		- 玩家id
   		- 是否重连
   		- 授权码
	2.  授权码验证：RoleServer使用客户端上传的授权码与缓存玩家授权码对比。
	3. 判断是否重连：
		- 重连：关闭客户端旧的fd连接
	4. 登录成功，更新玩家cache的玩家状态为RoleServer登录完成；增加玩家cache's key到RoleServer节点已完成登陆的玩家cache's key列表。

### 流程图
 ![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/login-2.jpg)

# 登录容灾梳理
登录容灾分为LoginServer容灾、RoleServer容灾、Redis容灾；分别梳理上述节点宕机、重启在不同玩家状态的情况。处理容灾中心在as区域ascenter的asrecovery服务。
## LoginServer容灾：
* Login Server 处理的玩家状态为无状态、Login Server登录完成、Role Server登录完成、玩家退出。

### 宕机情况：
* 无状态：
	- 因为Login Server开始处理登录逻辑时可能设置了登录锁，处于该状态的玩家会需要等待锁解开时间后才能进行选择其他LoginServer进行登录。
* Login Server登录完成：
	- Login Server已经处理完该状态下玩家的登录并选择了适合的RoleServer更新到玩家cache和生成授权码到玩家相关缓存里。此时宕机并不会对该玩家本次登录流程造成影响。
* Role Server登录完成：
	- 处于该状态的玩家在Login Server进行的是顶号流程；在玩家对应的RoleServer可能会执行退出操作，然后因为可能设置了登录锁，需要等待等待锁解开时间后才能进行选择其他LoginServer进行登录。
* 玩家退出：
	- 情况同上述的无状态。

### 重启情况：
Login Server的状态不涉及到玩家登录过程的任何缓存，所以重启后，不需要容灾恢复。

## RoleServer容灾：
* Login Server 处理的玩家状态为Login Server登录完成、Role Server登录完成、玩家退出。
* asrecovery检查到RoleServer宕机后会清除其全部玩家的相关缓存，并且从可用RoleServer节点列表缓存中清除该节点。

### 宕机情况：
* Login Server登录完成：
	- 玩家登录失败；玩家需要重新登录login server。
* Role Server登录完成：
	- 玩家断线；玩家需要重新登录login server。
* 玩家退出：
	- 情况同上述的无状态。
* 流程图：

	 ![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/login-role-crash-1.jpg)

### 重启情况：
* asrecovery检查到RoleServer重启后从可用RoleServer节点列表缓存中增加该节点。

## Redis容灾
* asrecovery会定时检查redis的玩家相关cache可用标志。当不可用时代表redis宕机重启了，asrecovery会向as区域全部的role server 发送把全部玩家信息同步到redis的通知；最后在接受到全部role server上报完成的通知后后设置redis可用。

### 流程图:
 ![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/login-redis-crash.jpg)







 

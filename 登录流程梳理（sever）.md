# 登录流程梳理  
登录流程包含几个步骤，按步骤顺序分别是：域名解析、登录验证和账号创建， 登录RoleServer。

## 域名解析：
客户端先进行域名解析，就近获得离自己最近的AS的Nginx服务器IP地址，在访问Nginx服务器后获得一个LoginServer进程的IP。

## 登录验证和账号创建：
### 登录验证
* 客户端进行登录时需要上传数据：
    - platform_type（平台类型）：根据平台类型对玩家账号和密码验证。
    - platform_uid（平台账号）、visitor_pwd(密码)：玩家登录的账号和密码；游客创建时不用提供。
    - device_info（登录设备信息）、IP：登录成功后用于记录本次登录的设备信息。
    - channel（渠道）、sign_md5（渠道签名）、device_type（设备类型）：用于验证渠道合法。
    - package_id（客户端包体id）：验证客户端包体合法。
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
    - role_id（玩家id）: id组成规则： 40bit（玩家索引）｜ 8bit（as区域id）｜ 16bit（数据库索引）
    - name（玩家名字）：初始化为字符串的玩家id
    - platform_uid(平台账号）
    - platform_type（平台类型）
    - visitor_pwd（密码）
    - create_time（账号创建时间）
    - is_activate (账号是否激活)
    - device_id （设备号）
* 账号创建步骤：
    1. 玩家id创建 ：首先通过gs区域的logiccenter节点获取accountdb数据库account_sequence表的玩家索引；然后根据玩家索引对该as区域的roledb数据库数量进行取模获得对应的roledb数据库索引；最后玩家id的组成为40bit（玩家索引）｜ 8bit（as区域id）｜ 16bit（数据库索引）。
   2. 账号数据创建 ：通过gs区域的logiccenter节点存储新建的账号数据到accountdb数据库的account。

### 流程图
![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/login-1.jpg)

## 登录RoleServer
服务器完成了上述的账号登录和账号创建后，LoginServer会进行选择合适的RoleServer作为玩家的代理节点，任何as区域的LoginServer都能对所有的玩家（玩家id包含对应的as区域）进行账号登录以及选择RoleServer，过程中所操作的roledb和redis是在玩家所属的as区域。

### 选择RoleServer
* 涉及的redis
	1. serverinfo ：as区域节点相关缓存
		- serverinfo ：记录该as区域上全部有效RoleServer节点的节点名和IP
	2. roleinfo :  as区域玩家相关缓存
		- pll_roleid ：玩家登录锁
		- is_available ：roleinfo缓存是否能用标志
		- p2r_roleid ：记录玩家所在RoleServer节点和玩家状态
			- 玩家状态：
				- LoginServer登录完成
				- RoleServer登录完成
				- 玩家退出
		- rprsRoleServerNodeName : 记录某个RoleServer节点所有已经完成登录玩家的p2r_roleid
		- p2s_roleid ：记录玩家某次登录的授权码
		- r2p_RoleServerNodeName：记录某个RoleServer节点所有玩家的p2r_roleid
* 涉及的db：
	1. roledb ： 每个as区域有多个roledb，用于存取玩家业务数据，根据RoleServer在存取玩家数据时，会根据role_id进行索引
* 步骤
    1. 为该账号添加登录锁：通过尝试设置pll_roleid为1，若失败，则表示为登录频繁，该账号已经处于登录流程。
   2. 判断redis可否用。
    3. 判断玩家是否顶号：通过获取p2r_roleid查看玩家的状态，若玩家状态处于RoleServer登录完成时需要进行顶号处理。
		- 顶号处理：从上述的p2r_roleid中获取到对应的RoleServer节点名，向该节点的gatewey服务发出踢出玩家通知；重新设置p2r_roleid的玩家状态为LoginServer登录完成。
	4. 当获取不到该玩家的p2r_roleid，则进行选择合适的RoleServer操作；首先通过serverinfo获取可用的所有RoleServer节点，然后在通过rprsRoleServerNodeName获取全部RoleServer的玩家状态为RoleServer登录完成的数量，最后两者为参数得出人数最少的RoleServer作为本次玩家的代理节点。
	5. 选择出合适的RoleServer后更新p2r_roleid并且玩家状态设置为LoginServer登录完成，添加玩家p2r_roleid到r2p_RoleServerNodeName
	6. 生成登录授权码：使用crypt生成授权吗后设置到p2s_roleid。
	7. 为该账号解开登录锁。
	8. LoginSever登录成功，返回选中的RoleServer节点ip和授权码给客户端。

### 客户端登录RoleServer
* 步骤
    1. 获取到了合适的RoleSever的IP和授权码后，客户端对RoleSever发起登录请求，请求数据包含:
		- role_id（玩家id）
   		- is_reconnect（是否重连）
   		- secret（授权码）
	2.  授权码验证：RoleSever使用客户端上传的授权码与p2s_roleid对比。
	3. 判断是否重连：
		- 重连：关闭客户端旧的fd连接
	4. 登录成功，更新p2r_roleid的玩家状态为RoleServer登录完成；增加玩家p2r_roleid到rprsRoleServerNodeName。

### 流程图
 ![avatar](https://raw.githubusercontent.com/big-melon/res-pic/master/server/pic/login-2.jpg)

# 登录容灾梳理
登录容灾分为LoginServer容灾、RoleSever容灾、Redis容灾、RoleDB容灾；分别梳理上述节点宕机、重启在不同玩家状态的情况。处理容灾中心在as区域ascenter的asrecovery服务。
## LoginServer容灾：
* Login Server 处理的玩家状态为无状态、Login Server登录完成、Role Server登录完成、玩家退出。
### 宕机情况：
* 无状态：
	- 因为Login Server开始处理登录逻辑时可能设置了登录锁，处于该状态的玩家会需要最大等待300秒后才能进行选择其他LoginServer进行登录。
* Login Server登录完成：
	- Login Server已经处理完该状态下玩家的登录并选择了适合的RoleServer更新到玩家的p2r_roleid和生成授权码到玩家相关缓存里。此时宕机并不会对该玩家本次登录流程造成影响。
*Role Server登录完成：
	- 处于该状态的玩家在Login Server进行的是顶号流程；在玩家对应的RoleServer可能会执行退出操作，然后因为可能设置了登录锁，需要等待最大等待300秒后才能进行选择其他LoginServer进行登录。
* 玩家退出：
	- 情况同上述的无状态。

### 重启情况：
Login Server的状态不涉及到玩家登录过程的任何缓存，所以重启后，不需要容灾恢复。

## RoleSever容灾：
* Login Server 处理的玩家状态为Login Server登录完成、Role Server登录完成、玩家退出。
* asrecovery检查到RoleServer宕机后会清除其全部玩家的相关缓存，并且从可用RoleSever节点列表缓存中清除该节点。

### 宕机情况：
* Login Server登录完成：
	- 玩家登录失败；玩家需要重新登录login server。
*Role Server登录完成：
	- 玩家断线；玩家需要重新登录login server。
* 玩家退出：
	- 情况同上述的无状态。

### 重启情况：
* asrecovery检查到RoleServer重启后从可用RoleSever节点列表缓存中增加该节点。

## Redis容灾
* asrecovery会定时检查redis是否可用（is_available），当is_available == 0时代表redis宕机重启了，asrecovery会向as区域全部的role server 发送把全部玩家信息同步到redis的通知并在接受到全部通知返回后设置redis可用（is_available == 1）。






 

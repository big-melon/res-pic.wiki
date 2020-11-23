# 登录流程梳理  
登录流程包含几个步骤，按步骤顺序分别是：域名解析、登录验证、登录RoleServer、顶号、重连。
* 域名解析：
客户端先进行域名解析，就近获得离自己最近的AS的Nginx服务器IP地址，在访问Nginx服务器后获得一个LoginServer进程的IP。
* 登录验证：
客户端进行登录时需要上传：
    - platform_type（平台类型）：根据平台类型对玩家账号和密码验证。
    - platform_uid（平台uid）、visitor_pwd(密码)：玩家登录的账号和密码，游客登录时不用提供。
    - device_info（登录设备信息）、IP：登录成功后用于记录本次登录的设备信息。
    - channel（渠道）、sign_md5（渠道签名）、device_type（设备类型）：用于验证渠道合法
    - package_id（客户端包体id）：验证客户端包体合法
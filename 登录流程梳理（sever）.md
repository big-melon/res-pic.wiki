# 登录流程梳理  
登录流程包含几个步骤，按步骤顺序分别是：域名解析、登录验证、登录RoleServer、顶号、重连。
* 域名解析：
客户端先进行域名解析，就近获得离自己最近的AS的Nginx服务器IP地址，在访问Nginx服务器后获得一个LoginServer进程的IP。
* 登录验证：
客户端进行登录时需要上传：
    - platform_type：
    - device_info
    - channel
    - sign_md5
    - device_type
    - package_id
    - IP
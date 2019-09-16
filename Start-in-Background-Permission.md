## 关于start in background 权限问题

### 关于小米手机后台弹activity

    在小米手机的应用权限管理中有一个“后台弹出界面权限”，该项权限会限制当APP处在后台时弹出Activity的动作，该权限在某些机型上是默认关闭的， 如果不给权限的情况下在后台启动activity，会无反应，且在日志中会有 ExtraActivityManagerService: MIUILOG- Permission Denied Activity提示

### 小米机型解决方案
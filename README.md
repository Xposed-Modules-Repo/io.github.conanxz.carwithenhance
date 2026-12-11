# CarWithEnhance

小米 CarWith（`com.miui.carlink`）的 LSPosed 增强模块。

**天气自动跟随功能需要给 CarWith（车机互联）授权 root，见下文说明。**

## 功能

### 上车续播修正

冷启动时 QQ 音乐媒体会话尚未恢复，CarWith 会误判"没有可续播内容"并改播热门歌单。模块会：

- 拦截 CarWith 补发的热门歌单播放命令
- 等待 QQ 音乐会话恢复（上限 8 秒，实测约 5～7 秒）
- 通过标准 `MediaController` 继续上次播放
- 播放成功后短时守护，避免补发命令把歌顶掉
- 等待超时则放行原始命令，最差情况保持原行为

已在 QQ 音乐 21.0.5.8 → 21.0.6.8 升级后验证通过。

### 天气自动跟随（跨城自动更新，需 root）

**问题**：CarWith 的天气卡片只读取小米天气的 `ContentProvider`（刷新间隔退化后长达 1 小时），从不要求小米天气重新定位；而小米天气在后台有约 30 分钟的定位缓存闸门（日志特征 `location_code_004: Cache valid`），闸门内拒绝重新定位。结果：跨城行驶后车机天气长期停留在出发城市，只有手动打开手机天气 App 才会更新。

**修复**：小米天气暴露了一个定位结果 Provider `content://weather.location/`（signature 级权限保护），对它发起一次查询，天气进程就会执行一次真实重新定位并更新缓存。模块把天气刷新间隔缩短为 3 分钟，并在每个刷新窗口内以 root 查询该 Provider 触发重新定位（无界面、无感），再强制联网刷新并让 CarWith 立即重读。实测位置变化后，车机天气在一个 3 分钟窗口内（约 1 分钟）自动跟随，全程无需操作手机。

**为什么需要 root**：模块代码注入在 CarWith（车机互联，`com.miui.carlink`）进程内运行，root 查询也以 CarWith 的身份发起。因此需要在 SukiSU / Magisk 中给**"车机互联（CarWith）"**授予 root（给本模块包名授权无效）。模块自身不申请任何 root 权限入口，root 调用仅为一次只读的 `content query`：不写系统目录、不改其他应用数据、不弹界面、不影响 CarWith 连接。不授权 root 时，3 分钟天气刷新仍可用，只是跨城后不会自动重新定位。

## 使用

1. 安装 APK
2. 在 LSPosed 管理器中启用本模块，作用域勾选 CarWith（车机互联）
3. 在 SukiSU / Magisk 中给"车机互联（CarWith）"授予 root（天气自动跟随依赖这一步）
4. 强制停止 CarWith（或重启手机）让模块注入
5. 连接车机使用；跨区域行驶后观察车机天气是否在几分钟内自动更新

## 日志

```text
/sdcard/Android/data/com.miui.carlink/files/carwith_enhance.log
```

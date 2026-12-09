# CarWithEnhance

小米 CarWith（`com.miui.carlink`）的 LSPosed 增强模块。

## 功能

### 上车续播修正

冷启动时 QQ 音乐媒体会话尚未恢复，CarWith 会误判“没有可续播内容”并改播热门歌单。模块会：

- 拦截 CarWith 补发的热门歌单播放命令
- 等待 QQ 音乐会话恢复（上限 8 秒，实测约 5～7 秒）
- 通过标准 `MediaController` 继续上次播放
- 播放成功后短时守护，避免补发命令把歌顶掉
- 等待超时则放行原始命令，最差情况保持原行为

已在 QQ 音乐 21.0.5.8 → 21.0.6.8 升级后验证通过。

### 天气定时刷新

将 CarWith 成功获取天气后的刷新间隔从 **1 小时**缩短为 **10 分钟**，不改首刷和重试节奏。

数据源仍为小米天气的 `ContentProvider`。实际城市是否更新取决于小米天气是否及时刷新定位；跨区域行驶后可查看日志观察 `city_name` / `city_id` 是否变化。

## 使用

1. 安装 APK
2. 在 LSPosed 管理器中启用本模块，作用域勾选 CarWith
3. 强制停止 CarWith（或重启手机）让模块注入
4. 连接车机使用

## 日志

```text
/sdcard/Android/data/com.miui.carlink/files/carwith_enhance.log
```

## 说明

- 需要 root + LSPosed（Xposed API 82+）
- minSdk 28 / targetSdk 35
- 个人项目，与小米、CarWith、QQ 音乐官方无关

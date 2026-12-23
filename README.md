# 公考Anki (Gongkao-Anki)

支持原题实拍/截图上传、核心破题思路与分步解题步骤记录、FSRS 四档间隔记忆，以及 Mac / iPad / iPhone 跨设备连图云同步（Secret GitHub Gist）的个人错题闪卡工具。

- 在线访问（iPad / iPhone Safari 打开后点“分享 -> 添加到主屏幕”）：https://hey-sayiwanna.github.io/Gongkao-Anki/

## 更新日志

### 2026-12-23

- **v16**：修复 Gist 云同步在读取失败、索引或截图分片缺失、JSON 解析异常时的覆盖风险（校验通过前零写入并提示重试），并将离线缓存清理限定为本应用前缀以避免与同域名应用互删缓存。

# 拾语

拾语将电脑微信中可读取的聊天和媒体保存到自己的局域网 NAS，并提供 Windows 一体化管理器。项目闭源，公开仓库提供部署说明、客户端和签名组件。

## 安装

服务端支持 Linux amd64；Windows 管理器支持 Windows 10/11 x64，需要系统 WebView2。

1. 下载 [compose.yaml](https://github.com/dinaaihzx123/shiyu-components/releases/download/v0.4.8/compose.yaml)。
2. 将 `SHIYU_LISTEN` 中的示例 IP 改为 NAS 的局域网 IP；`./data` 是当前 Compose 目录下的持久化目录。
3. 运行 `docker compose up -d`，用浏览器打开 `http://NAS局域网IP:18930`，创建首个管理员。
4. 下载 [Windows 管理器](https://github.com/dinaaihzx123/shiyu-components/releases/download/v0.4.8/Shiyu-0.4.8-Windows-x64.zip)，完整解压后运行 `Shiyu.exe`，按首次引导配对。

镜像：`xuelingyun/shiyu:0.4.8`；`latest` 与 `dev` 在本次发行时指向同一版本。固定部署可将 Compose 中的 `latest` 改为 `0.4.8`。

## 数据与升级

只需一个 `/data` 持久化挂载，配置、内部数据库、媒体、账号组件和应用备份均保存在其中。无需另外映射 `/config` 或 `/backup`。请保留整个目录，尤其是其中的内部凭据与主密钥；应用备份与数据目录位于同一设备，异地留存由部署者自行安排。

现有实例升级时沿用原来的数据挂载路径，保留 Compose 的其他本地设置，再拉取镜像并重建服务。不要把旧数据改指向空目录。Windows 客户端退出后再替换程序，默认沿用 `%LOCALAPPDATA%/ShiyuPC` 的配对、断点和登录状态。

## 同步范围

聊天和媒体按客户端所选聊天范围及服务端保存规则同步。未下载、未缓存、已删除或已过期的媒体不能通过重新同步找回。只有预览时保留预览，原件可读取后再补传。单项媒体读取或转换失败会保留重试，并继续处理其他任务。

聊天中心处于开发中并停用；当前由电脑微信采集，不提供 NAS 微信实时聊天。客户端设置管理本机连接和采集；服务端设置管理归档、存储、组件、用户与模型。

## 可选组件

在服务端的可选组件页面安装和启用所需功能。AI 总结报告、向量检索与媒体处理分别安装；模型和索引设置只在对应组件启用后显示。离线安装可使用本次发行中的 `.sycomp` 文件。

组件目录位于 `component-releases` 分支的 `catalog-v1.json`。安装时核验 Ed25519 签名及文件 SHA256；下载组件不会自动调用外部 AI 模型。AI 总结报告组件为 0.3.2，向量检索和媒体处理组件为 0.3.3；基础服务内核兼容版本为 0.3.0。

## 发行与许可

本次版本为 0.4.8。文件完整性见发行页的 `SHA256SUMS`。Windows 程序未配置发行者代码签名。

Copyright (c) 2026 dinaaihzx123. All rights reserved. 项目源码不在本仓库公开；第三方依赖遵循发行物内所附许可证。

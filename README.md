# Etherpad 实时协作文档

> **etherpad** — 基于 `node:22-slim` 构建，服务端口 `9001`

---

## 项目介绍

Etherpad 是一个久经考验的实时协作文档编辑器，自 2009 年起服务于全球用户。每处编辑都归属作者，每个版本都被保留，时间轴可逐字符回溯。支持 105 种语言、数百款插件、数千人同时编辑同一文档，被维基媒体、政府机构等广泛使用。

### 核心特性

- 实时多人协同编辑，毫秒级同步
- 完整的版本历史与时间轴回溯
- 作者颜色标记，协作一目了然
- 支持 105 种语言
- 数百款插件扩展功能
- 完全自主可控的服务端部署

---

## 项目架构

Etherpad 采用 Node.js + Express + Socket.io 架构。
- 同步引擎：自研 Easysync 算法，支持毫秒级协同编辑
- 实时通信：Socket.io 长连接 + 乐观锁机制
- 数据库：ueberdb2 抽象层，支持 dirtyDB/MySQL/PostgreSQL/Redis
- 插件系统：完善的钩子机制，支持服务端和客户端扩展
- 前端：传统 JS + 可选 React UI 管理界面

---

## Dockerfile 使用指南

### 环境要求

- Docker Engine 20.10+
- 任意架构（amd64 / arm64 / armv7）

### 构建镜像

```bash
docker build -t etherpad -f repo/Dockerfile repo/ docker run -d -p 8001:9001 --name etherpad etherpad
```

### 运行容器

```bash
docker run -d --name=etherpad -p 9001:9001 etherpad:latest
```

### 访问服务

容器启动后，浏览器访问 `http://localhost:9001` 即可使用服务。

### Dockerfile 说明

- 基础镜像选择 `node:22-slim`，在保证兼容性的同时尽可能减小镜像体积
- 多阶段构建（如适用）以最小化最终镜像大小
- 暴露端口 `9001` 作为服务入口
- 容器以非特权用户运行，遵循安全最佳实践

---

## 使用场景

1. **个人/团队自部署** — 完全掌控数据和服务
2. **内网服务集成** — 配合反向代理实现统一入口
3. **NAS 环境** — 低资源占用，适合长期运行
4. **开发测试** — 快速搭建开发环境

---

## 注意事项

- 首次启动后，请根据服务提示完成初始配置
- 建议通过反向代理（Nginx/Caddy）配置 HTTPS
- 定期备份数据卷中的内容
- 关注项目更新，及时获取安全补丁

---

> 本 README 由项目维护团队编写，如有问题请提交 Issue。

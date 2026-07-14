# 问卷网站

## 运行

1. 复制 `.env.example` 为 `.env`，设置后台密码和会话密钥。
2. 运行 `node server.js`。
3. 打开 `http://localhost:3000`；管理入口为 `http://localhost:3000/admin`。

提交数据存储在 `data/responses.json`。部署时请把该目录放在服务器的持久化磁盘，并定期备份。不要将 `.env` 或 `data/` 上传到公开代码仓库。

## 上线前必须替换

- 在 `public/config.js` 中补上研究者联系方式。
- 将站点部署到 HTTPS 域名；不要在 HTTP 下收集问卷数据。

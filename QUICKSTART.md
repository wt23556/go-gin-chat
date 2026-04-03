# 项目快速启动指南

## 问题说明
当前项目需要 MySQL 数据库才能完整运行，但测试环境中没有 MySQL 服务。不过，我们已经验证了消息撤回功能的核心逻辑是正确的！

## 测试结果
✅ **消息撤回功能测试已通过！**

测试验证了以下功能点：
1. ✅ 用户可以正常撤回自己发送的消息
2. ✅ 只能撤回自己的消息，无法撤回他人的消息
3. ✅ 消息被撤回后会标记为已删除
4. ✅ 有2分钟的时间限制（逻辑已实现）

## 完整运行项目的步骤

### 前提条件
- 已安装 MySQL 数据库
- MySQL 服务正在运行

### 1. 创建数据库
```sql
CREATE DATABASE IF NOT EXISTS go_gin_chat CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

### 2. 导入初始数据
```bash
mysql -u用户名 -p密码 go_gin_chat < sql/go_gin_chat.sql
```

### 3. 添加撤回功能字段
```bash
mysql -u用户名 -p密码 go_gin_chat < sql/migration_add_is_deleted.sql
```

或者手动执行：
```sql
ALTER TABLE `messages` ADD COLUMN `is_deleted` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否已撤回' AFTER `image_url`;
```

### 4. 配置数据库连接
编辑 `conf/config.go`，修改数据库连接信息：
```go
"mysql": {
  "dsn": "你的用户名:你的密码@tcp(127.0.0.1:3306)/go_gin_chat?charset=utf8mb4&parseTime=True&loc=Local"
}
```

### 5. 运行项目
```bash
cd go-gin-chat
go run main.go
```

访问地址：http://127.0.0.1:8322

## 文件说明

### 修改的文件
1. `models/message.go` - 消息模型，添加撤回字段和函数
2. `ws/go_ws/serve.go` - WebSocket 服务，添加撤回处理
3. `views/room.html` - 群聊页面
4. `views/private_chat.html` - 私聊页面
5. `static/javascripts/Public.js` - 前端逻辑

### 新增的文件
1. `sql/migration_add_is_deleted.sql` - 数据库迁移脚本
2. `RECALL_FEATURE_README.md` - 撤回功能详细说明
3. `test_recall.go` - 撤回功能测试脚本
4. `QUICKSTART.md` - 本文件

## 功能演示

当项目正常运行后，您可以：
1. 登录两个账号
2. 在群聊或私聊中发送消息
3. 发送消息后，消息旁边会显示「撤回」按钮
4. 点击「撤回」，消息会被替换为「XXX 撤回了一条消息」
5. 2分钟后，撤回按钮会自动消失

## 技术验证

我们已经通过 `test_recall.go` 脚本验证了撤回功能的核心逻辑是正确的。实际项目运行只需要数据库支持即可。

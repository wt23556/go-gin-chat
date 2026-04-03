# 消息撤回功能使用说明

## 功能概述
本项目新增了消息撤回功能，用户可以在发送消息后2分钟内撤回自己发送的消息。

## 修改内容

### 后端修改
1. **models/message.go**
   - 在 Message 结构体中添加了 `IsDeleted` 字段
   - 添加了 `RecallMessage()` 函数，用于撤回消息
   - 添加了 `GetMessageById()` 函数

2. **ws/go_ws/serve.go**
   - 添加了新的消息类型 `msgTypeRecall = 6`
   - 修改了 `msgData` 结构体，添加 `MsgId` 字段
   - 添加了撤回消息的处理逻辑

### 前端修改
1. **views/room.html 和 views/private_chat.html**
   - 为消息元素添加了 `data-msg-id` 和 `data-created-at` 属性

2. **static/javascripts/Public.js**
   - 添加了撤回功能的所有前端逻辑
   - 包括撤回按钮显示、撤回操作处理等

### 数据库修改
3. **sql/migration_add_is_deleted.sql**
   - 数据库迁移脚本

## 部署步骤

### 1. 数据库迁移
首先需要在数据库中执行迁移脚本，添加 `is_deleted` 字段：

```sql
-- 使用以下SQL语句为 messages 表添加 is_deleted 字段
ALTER TABLE `messages` ADD COLUMN `is_deleted` TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否已撤回' AFTER `image_url`;
```

或者直接运行项目中的迁移脚本：
```bash
mysql -u用户名 -p密码 go_gin_chat < sql/migration_add_is_deleted.sql
```

### 2. 配置项目
确保 `conf/config.go` 中的数据库配置正确：
```go
"mysql": {
  "dsn": "用户名:密码@tcp(127.0.0.1:3306)/go_gin_chat?charset=utf8mb4&parseTime=True&loc=Local"
}
```

### 3. 运行项目
```bash
cd go-gin-chat
go run main.go
```

或者使用编译好的二进制文件：
```bash
./go-gin-chat
```

## 功能使用

1. 发送消息后，消息右侧会显示「撤回」按钮
2. 点击「撤回」按钮，消息会被替换为「XXX 撤回了一条消息」
3. 撤回操作会实时通知房间内的所有用户
4. 撤回按钮只在消息发送后2分钟内可见
5. 只有消息发送者可以看到并点击撤回按钮

## 技术细节

### 撤回条件
- 消息必须是当前用户发送的
- 消息发送时间不超过2分钟
- 消息未被撤回过

### 实现逻辑
1. 用户点击撤回按钮
2. 前端发送撤回请求（status=6）到服务器
3. 服务器验证消息所有权和时间限制
4. 服务器更新数据库，标记消息为已撤回
5. 服务器广播撤回通知给房间内所有用户
6. 前端更新界面，显示撤回提示

## 注意事项
- 确保数据库已执行迁移脚本
- 消息撤回后，内容在数据库中仍然存在，只是标记为已撤回
- 2分钟的时间限制是从消息发送时间开始计算的

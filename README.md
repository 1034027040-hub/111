# 仪器管理系统

## 项目介绍

本项目是一个基于Firebase实时数据库的仪器管理系统，支持仪器信息的管理、查询、有效期跟踪和使用记录管理等功能。系统采用单文件HTML结构，集成了CSS样式和JavaScript功能，无需额外服务器即可运行。

## 功能特性

- 🔍 **仪器查询**：支持管理编号查询、模糊查询和组合条件查询
- 📊 **数据可视化**：直观展示仪器状态（有效、即将到期、已过期）
- 📝 **使用记录管理**：记录特定仪器的使用情况
- 🔄 **Firebase实时数据共享**：多用户同时操作时数据自动同步
- 💾 **本地存储备份**：自动将数据备份到本地存储，确保数据安全
- 🔒 **管理员功能**：支持仪器信息的编辑、批量操作和数据导入导出
- 📅 **有效期管理**：自动计算并提醒仪器有效期
- 📱 **响应式设计**：适配不同屏幕尺寸

## 技术实现

- **前端技术**：HTML5 + CSS3 + JavaScript (ES6+)
- **数据存储**：Firebase Realtime Database + Local Storage
- **UI框架**：原生CSS，无第三方依赖
- **数据同步**：Firebase实时监听功能

## 部署到GitHub

### 步骤1：创建GitHub仓库

1. 登录GitHub，点击右上角的 "+" 按钮，选择 "New repository"
2. 输入仓库名称（如 "instrument-management-system"）
3. 选择 "Public" 或 "Private" 仓库类型
4. 点击 "Create repository"

### 步骤2：上传文件

将以下文件上传到GitHub仓库：

1. `仪器查询系统V2025.12.9.html` - 主程序文件
2. `styles.css` - 样式文件
3. `README.md` - 使用说明和配置指南

### 步骤3：启用GitHub Pages

1. 进入仓库设置，点击 "Pages" 选项
2. 在 "Source" 部分选择 "main" 分支
3. 选择根目录（"/ (root)"）
4. 点击 "Save"
5. 等待几分钟，GitHub会生成访问URL（如 `https://yourusername.github.io/instrument-management-system/`）

## Firebase配置步骤

要使用本系统的多用户数据共享功能，您需要按照以下步骤配置Firebase：

### 1. 创建Firebase项目

1. 访问 [Firebase控制台](https://console.firebase.google.com/)
2. 点击 "添加项目"，输入项目名称（如 "Instrument-Management-System"）
3. 点击 "继续"，禁用Google Analytics（可选）
4. 点击 "创建项目"

### 2. 配置Firebase数据库

1. 在项目概览页面，点击 "构建" > "Realtime Database"
2. 点击 "创建数据库"
3. 选择数据库位置（建议选择亚洲地区，如 "asia-southeast1"）
4. 选择 "测试模式" 并点击 "启用"
5. 在 "数据" 标签页中，点击 "+" 按钮创建以下节点：
   - `instruments`：存储仪器信息
   - `usage-records`：存储使用记录
   - `inventory`：存储出入库信息

### 3. 获取Firebase配置信息

1. 点击 "项目设置"（齿轮图标）
2. 向下滚动到 "您的应用" 部分
3. 点击 "添加应用" > "Web"
4. 输入应用名称（如 "Instrument-Web-App"）
5. 勾选 "也设置Firebase Hosting"（可选）
6. 点击 "注册应用"
7. 复制生成的配置代码（包含 apiKey、authDomain、databaseURL 等）

### 4. 配置系统使用Firebase

1. 编辑 `仪器查询系统V2025.12.9.html` 文件
2. 找到 `firebaseConfig` 对象（大约在第3940行附近）
3. 将您从Firebase获取的配置信息粘贴到对应的字段中

```javascript
// Firebase 配置 - 用户需要替换为自己的实际配置
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 5. 配置Firebase安全规则

1. 回到Firebase控制台，进入 "Realtime Database" > "规则"
2. 将规则修改为以下内容（允许所有用户读写数据）：

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

> **注意**：以上规则允许任何已认证用户读写数据。在生产环境中，您应该配置更严格的安全规则。

## 使用说明

### 基本操作

1. **启动系统**：访问GitHub Pages生成的URL或直接在浏览器中打开 `仪器查询系统V2025.12.9.html` 文件
2. **查询仪器**：在查询框中输入管理编号、仪器名称或规格进行查询
3. **查看仪器详情**：点击查询结果中的仪器行查看详细信息
4. **记录使用情况**：特定仪器（如TE02-055、TE02-033、TE02-053）选中后会自动弹出使用记录对话框

### 管理员操作

1. **进入管理员模式**：点击页面右上角的 "管理员" 按钮，输入密码（默认：admin123）
2. **编辑仪器信息**：在管理员模式下，点击仪器列表中的编辑图标修改仪器信息
3. **添加新仪器**：点击 "添加仪器" 按钮，填写仪器信息并保存
4. **批量操作**：选择多个仪器后，点击 "批量删除" 或 "批量导出" 按钮
5. **数据导入/导出**：使用 "导入数据" 和 "导出数据" 功能进行数据迁移

### 多用户数据共享

1. 确保所有用户都使用相同的Firebase配置（已在HTML文件中设置）
2. 当一个用户修改仪器信息时，其他用户的页面会自动同步更新
3. 系统会在数据变化时显示 "数据已同步更新" 的提示
4. 所有用户的操作都会实时保存到Firebase数据库中

## 数据结构

### 仪器信息 (instruments)

```json
{
  "id": "TE02-001",
  "name": "电子天平",
  "spec": "FA2004",
  "factoryNo": "202301001",
  "lastCalibration": "2023-01-15",
  "expiry": "2024-01-14",
  "status": "valid",
  "notes": "实验室使用",
  "storageStatus": "在库"
}
```

### 使用记录 (usage-records)

```json
{
  "id": "TE02-055",
  "records": [
    {
      "id": "record-1",
      "user": "张三",
      "department": "生产部",
      "usageTime": "2024-01-15T10:30:00",
      "notes": "用于产品质量检测"
    }
  ]
}
```

### 出入库记录 (inventory)

```json
{
  "id": "TE02-001",
  "records": [
    {
      "id": "inventory-1",
      "type": "in",
      "quantity": 1,
      "date": "2023-01-01",
      "operator": "李四",
      "notes": "新购仪器入库"
    }
  ]
}
```

## 安全建议

1. **修改默认密码**：进入系统后请立即修改管理员密码
2. **配置Firebase安全规则**：根据实际需求配置更严格的数据库访问规则
3. **定期备份数据**：使用系统的导出功能定期备份重要数据
4. **保护配置信息**：不要将Firebase配置信息泄露给未授权人员

## 故障排除

### 数据无法同步

1. 检查Firebase配置是否正确
2. 确保网络连接正常
3. 检查Firebase控制台中的数据库规则是否允许读写
4. 查看浏览器控制台是否有错误信息

### 页面无法正常显示

1. 确保使用现代浏览器（Chrome、Firefox、Edge等）
2. 清除浏览器缓存后重新加载页面
3. 检查浏览器控制台是否有JavaScript错误

### 数据丢失

1. 使用系统的 "导入数据" 功能从本地存储恢复数据
2. 如果本地存储也没有数据，可以从Firebase控制台手动恢复数据

## 更新日志

### V2025.12.9 (2024-01-20)

- ✨ 新增Firebase实时数据共享功能
- 🔄 重构数据存储逻辑，支持多用户数据同步
- 💾 优化本地存储备份机制
- 🐛 修复了部分已知问题

### V1.0.0 (2023-12-01)

- 🎉 初始版本发布
- 实现仪器查询、管理和使用记录功能
- 支持本地数据存储和导入导出

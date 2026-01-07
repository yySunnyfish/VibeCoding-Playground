# 产品研发协作平台 - 部署指南

## 📦 部署方式

本平台提供多种部署方式，选择最适合您的方案：

---

## 方式 1：直接打开 HTML 文件（最简单）

### 步骤：
1. 下载 `index.html` 文件
2. 双击打开文件
3. 即可在浏览器中使用

**优点**：
- ✅ 无需任何配置
- ✅ 无需服务器
- ✅ 立即可用

**适用场景**：本地快速测试、个人使用

---

## 方式 2：使用本地Web服务器

### 使用 Python 服务器：

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

然后访问：http://localhost:8000

### 使用 Node.js 服务器：

```bash
# 安装 http-server
npm install -g http-server

# 启动服务器
http-server -p 8000
```

然后访问：http://localhost:8000

**适用场景**：团队内网测试

---

## 方式 3：部署到云平台（推荐生产环境）

### 3.1 Netlify（免费且简单）

1. 访问 https://www.netlify.com
2. 注册/登录账号
3. 拖拽 `index.html` 文件到 Netlify
4. 获得一个公开的 URL（例如：https://your-app.netlify.app）

**特点**：
- ✅ 免费
- ✅ 自动 HTTPS
- ✅ 全球 CDN
- ✅ 支持自定义域名

### 3.2 Vercel（免费且快速）

1. 访问 https://vercel.com
2. 注册/登录账号
3. 创建新项目
4. 上传 `index.html` 文件
5. 部署完成

**特点**：
- ✅ 免费
- ✅ 自动 HTTPS
- ✅ 优秀的性能
- ✅ Git 集成

### 3.3 GitHub Pages（免费）

1. 创建 GitHub 仓库
2. 将 `index.html` 上传到仓库
3. 在仓库设置中启用 GitHub Pages
4. 选择分支和目录
5. 获得 URL：https://username.github.io/repo-name

**特点**：
- ✅ 完全免费
- ✅ 与代码版本控制集成
- ✅ 适合开源项目

---

## 方式 4：部署到自己的服务器

### 使用 Nginx：

1. 将 `index.html` 上传到服务器
2. 配置 Nginx：

```nginx
server {
    listen 80;
    server_name your-domain.com;
    
    root /var/www/collaboration-platform;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

3. 重启 Nginx：
```bash
sudo systemctl restart nginx
```

### 使用 Apache：

1. 将 `index.html` 上传到 `/var/www/html/`
2. 访问 http://your-domain.com/index.html

---

## 🔧 配置选项

### 修改初始数据

在 `index.html` 中找到 `initialData` 对象（约第31行），可以修改：

```javascript
const initialData = {
    modules: [
        { id: 'P1', name: 'P1', color: '#FF6B6B', description: '模块一' },
        // 添加更多模块...
    ],
    p2Data: {
        // 修改 P2 数据...
    },
    // ...
};
```

### 自定义样式

在 `<style>` 标签中修改颜色、字体等样式。

---

## 📱 浏览器兼容性

支持所有现代浏览器：
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

---

## 🚀 快速部署推荐

### 方案 A：团队内部使用
**推荐**：本地服务器或内网服务器
- 快速启动
- 数据私密
- 易于控制

### 方案 B：远程协作使用
**推荐**：Netlify 或 Vercel
- 免费
- 快速
- 可靠
- 支持 HTTPS

### 方案 C：企业生产环境
**推荐**：自有服务器 + Nginx
- 完全控制
- 可集成企业系统
- 可配置安全策略

---

## 🔐 安全建议

1. **HTTPS**：生产环境务必使用 HTTPS
2. **访问控制**：如需限制访问，在服务器层配置身份验证
3. **数据备份**：如使用浏览器本地存储，提醒用户定期备份

---

## 💡 使用提示

1. **配置模式**：点击右上角"配置模式"按钮进入编辑状态
2. **编辑内容**：在配置模式下点击各个卡片的编辑按钮
3. **保存更改**：所有更改实时保存在浏览器中
4. **分享链接**：部署后分享 URL 给团队成员即可协作

---

## 📞 技术支持

如有问题，请检查：
1. 浏览器控制台是否有错误
2. 是否使用了支持的浏览器版本
3. 网络连接是否正常（加载 React 等依赖）

---

## 🎯 下一步

1. 选择合适的部署方式
2. 部署平台
3. 邀请团队成员访问
4. 开始协作！

祝您使用愉快！🎉

# md2pdf

一个轻量级的 Markdown 转 PDF 工具，专为无 GUI 的 Linux 服务器环境设计。支持 GitHub 风格的表格渲染和中文排版。

## 功能特性

- 🚀 **无 GUI 环境支持**：专为 Linux 服务器设计，无需图形界面
- 📊 **GitHub 风格表格**：完美渲染 Markdown 表格，支持复杂表格结构
- 🇨🇳 **中文排版优化**：使用中文字体，优化中文显示效果
- 🎨 **美观样式**：内置 GitHub 风格的 CSS 样式
- 🔒 **安全渲染**：使用 sanitize-html 防止 XSS 攻击
- 📱 **响应式设计**：适配不同页面尺寸

## 环境要求

- Node.js 16+ 
- Linux 系统（推荐 Ubuntu/Debian）
- 至少 512MB 可用内存

## 安装步骤

### 1. 克隆项目

```bash
git clone <your-repo-url>
cd md2pdf
```

### 2. 安装依赖

```bash
npm install
```

### 3. 安装 Chromium（可选）

如果系统没有安装 Chromium，可以手动安装：

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install chromium-browser

# CentOS/RHEL
sudo yum install chromium
```

## 使用方法

### 基本用法

```bash
# 转换单个文件
node md2pdf.mjs input.md

# 指定输出文件名
node md2pdf.mjs input.md output.pdf
```

### 使用示例

```bash
# 转换 README.md 为 README.pdf
node md2pdf.mjs README.md

# 转换文档并指定输出文件名
node md2pdf.mjs docs/api.md api_documentation.pdf
```

### 批量转换

```bash
# 使用 bash 脚本批量转换
for file in *.md; do
    node md2pdf.mjs "$file"
done
```

## 支持的 Markdown 语法

- ✅ 标题（H1-H6）
- ✅ 段落和换行
- ✅ 粗体和斜体
- ✅ 代码块和行内代码
- ✅ 链接和图片
- ✅ 列表（有序和无序）
- ✅ 引用块
- ✅ 表格（GitHub 风格）
- ✅ 水平分割线
- ✅ HTML 标签（安全过滤）

## 输出格式

- **页面尺寸**：A4
- **边距**：上/下 20mm，左/右 15mm
- **字体**：Noto Sans CJK SC（中文优化）
- **背景**：白色
- **编码**：UTF-8

## 故障排除

### 常见问题

1. **Chromium 路径问题**
   ```bash
   # 如果遇到 Chromium 路径错误，编辑 md2pdf.mjs 文件
   # 取消注释并设置正确的 Chromium 路径：
   # executablePath: '/usr/bin/chromium-browser',
   ```

2. **内存不足**
   ```bash
   # 增加 Node.js 内存限制
   node --max-old-space-size=2048 md2pdf.mjs input.md
   ```

3. **权限问题**
   ```bash
   # 确保有写入权限
   chmod +x md2pdf.mjs
   ```

### 调试模式

```bash
# 启用详细日志
DEBUG=puppeteer:* node md2pdf.mjs input.md
```

## 项目结构

```
md2pdf/
├── md2pdf.mjs          # 主程序文件
├── package.json        # 项目依赖
├── package-lock.json   # 依赖锁定文件
└── README.md          # 说明文档
```

## 技术栈

- **Markdown 解析**：markdown-it
- **HTML 清理**：sanitize-html
- **PDF 生成**：Puppeteer
- **运行时**：Node.js

## 许可证

ISC License

## 贡献

欢迎提交 Issue 和 Pull Request！

## 更新日志

### v1.0.0
- 初始版本发布
- 支持基本的 Markdown 转 PDF 功能
- 添加 GitHub 风格表格支持
- 优化中文排版

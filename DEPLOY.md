# 让其他人通过链接打开关卡编辑器

`http://127.0.0.1:8765` 或 `http://localhost:8765` **只能在你自己的电脑上打开**，发给别人会打不开。

需要把 `level-editor` 文件夹里的文件（`index.html`、`matter.min.js`）部署到 **公网 HTTPS 地址**，再把该地址发给他人。

---

## 方式一：GitHub Pages（推荐，免费）

### 1. 创建 GitHub 仓库

1. 登录 [GitHub](https://github.com)
2. 新建仓库，例如名叫 `level-editor`（Public）
3. 把本机 `level-editor` 文件夹里的全部文件上传到仓库根目录（至少包含 `index.html`、`matter.min.js`）

若整个工作区在 `cursor` 目录下，也可以只把 `level-editor` 子目录作为仓库根目录上传。

### 2. 开启 GitHub Pages

1. 仓库 → **Settings** → **Pages**
2. **Source** 选 **GitHub Actions**
3. 若仓库根目录就是编辑器文件，使用工作流 `.github/workflows/deploy-level-editor.yml`（已放在上级 `cursor` 目录，推送后自动部署）

推送代码到 `main` 分支后，等 Actions 跑完（约 1～2 分钟）。

### 3. 获得公网地址

Pages 地址一般为：

```text
https://你的GitHub用户名.github.io/仓库名/
```

例如：`https://zhangsan.github.io/level-editor/`

在浏览器打开，能正常看到编辑器即成功。

### 4. 在本机编辑器里填写公网地址

1. 用本机方式打开编辑器（本地 `python -m http.server` 亦可）
2. 左侧 **公网分享** → 填入上面的 `https://...` 地址 → **保存公网地址**
3. 之后 **复制编辑器链接** / **复制分享链接** 都会指向公网，他人可打开

---

## 方式二：Netlify 拖拽部署（不用 Git）

1. 打开 [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. 把 `level-editor` 文件夹拖进去
3. 得到类似 `https://随机名.netlify.app` 的地址
4. 填入编辑器左侧 **公网分享** 并保存

---

## 分享关卡给他人

| 方式 | 操作 |
|------|------|
| 只分享编辑器 | 部署后点 **复制编辑器链接** |
| 分享某一关（小关） | 部署并保存公网地址后，点 **复制分享链接** |
| 大关卡 | **下载 JSON 文件**，对方用 **导入 JSON** |

**注意：** 分享链接里带 `?share=...` 参数；对方打开的必须是 **你的公网地址**，不能是 `127.0.0.1`。

---

## 本机开发（仅自己用）

在 `level-editor` 目录执行：

```bash
python -m http.server 8765
```

浏览器访问：`http://127.0.0.1:8765/`

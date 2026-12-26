# 现代控制理论 · 课程网站（GitHub Pages 版）

中北大学《现代控制理论》（Y2315000205，2 学分 / 32 学时 / 16 次课）单页课程网站。
纯静态、单文件 `index.html`，不需要构建工具、不需要服务器。

## 一、直接发布（3 步）

1. 在 GitHub 新建一个仓库，例如 `modern-control-theory`（Public）。
2. 把本目录**全部内容**（含 `.nojekyll`）上传到仓库根目录。
   - 网页方式：仓库页 → Add file → Upload files → 拖入 `index.html`、`README.md`、`.nojekyll` 和整个 `assets/` 文件夹 → Commit。
   - 命令行方式（在解压后的本目录里执行）：

     ```bash
     git init
     git add .
     git commit -m "课程网站首版"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/modern-control-theory.git
     git push -u origin main
     ```

3. 仓库页 → Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)` → Save。
   约 1 分钟后地址生效：`https://<你的用户名>.github.io/modern-control-theory/`

> `.nojekyll` 是空文件，作用是告诉 GitHub Pages 不要用 Jekyll 处理目录，否则 `assets/` 等以下划线/特殊规则命名的路径可能被忽略。**不要删。**

## 二、目录结构

```
.
├── index.html              # 整个网站（CSS / JS 全部内联）
├── .nojekyll               # 必须保留
├── README.md
└── assets/
    └── pdf/
        ├── C01.pdf … C06.pdf     # 课件，按章一份
        ├── N01.pdf … N06.pdf     # 讲义，按章一份
        ├── LAB01.pdf … LAB04.pdf # 实验指导书，按实验一份
        └── README.txt            # 命名约定备忘
```

当前已放入 `C02–C06.pdf`（第 2—6 章课件）。
`C01`（绪论）、`N01–N06`（讲义）、`LAB01–LAB04`（实验指导书）尚未放入，
网页上对应按钮会提示"位置已预留"，把文件按上述文件名放进来即可自动生效，无需改代码。

## 三、日常怎么改

| 想改什么 | 改哪里 |
| --- | --- |
| 课程公告（页顶金色小条） | `index.html` 搜 `class="notice-in"`，改其中的文字 |
| 课程基本信息、教学目标 | 搜 `id="about"`、`id="objectives"` 对应的 section |
| 16 次课的标题 / 提纲 | 搜 `const LECTURES`，每条含 `title`、`tags`、`outline` |
| 六章分组与学时 | 搜 `const MODULES` |
| 考核比例 | 搜 `id="assessment"` |
| 换教师照片 | 替换 `assets/img/wenjie.png`，或改 `index.html` 里该 `<img src>` |
| 加一份新 PDF | 放进 `assets/pdf/`，文件名按上表规则 |

改完直接 commit，GitHub Pages 会自动重新发布（约 1 分钟）。

## 四、注意事项

- **仓库公开 = 课件公开**。课程资料若要限制访问，GitHub 免费版不支持私有仓库开 Pages，可改用学校课程平台或对象存储。
- GitHub 限制单个文件 100 MB。单份课件超过时用 Git LFS，或压缩 PDF。
- 站点首次加载会从 `miaoda.feishu.cn` 取字体，内网环境可能降级为系统字体，不影响使用。
- 课堂演示部分为 Canvas 绘制，投屏时建议用 Chrome / Edge，并确认浏览器未禁用 JavaScript。

## 五、内容依据

- 《现代控制理论》教学大纲（课程代码 Y2315000205）
- 《现代控制理论》教学日历（8 周 × 16 次课）
- 《现代控制理论实验》教学大纲（Z2315010513，0.5 学分 / 16 学时）
- 第 2—6 章授课课件（章节提纲、术语与例题已按课件内容校对）

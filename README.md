# 我们的小星球 💞

一个手机优先的恋爱纪念小站，纯静态单页（`index.html` 内联全部 CSS/JS，无框架、无构建、无后端），可以直接部署在 GitHub Pages。

- 在线地址：https://yangasjnfga.github.io/
- 手机打开后，浏览器菜单里选「添加到主屏幕」，就能像 App 一样全屏打开。

## 包含的模块

| 页面 | 内容 |
| --- | --- |
| 首页 | 在一起天数、周年倒计时、今日一句、戳爱心撒花、快捷入口、八音盒（浏览器合成的小星星） |
| 故事 | 时间轴、拍立得照片墙（点开可看大图、左右滑动）、未来清单（勾选进度本地保存） |
| 游戏 | 翻牌记忆（记录最佳成绩）、你有多了解我（10 题问答）、接住爱心（30 秒 Canvas 小游戏）、扭蛋机（情话/约会/吃什么） |
| 小屋 | 四位数字密码锁、情书、刮刮乐、朋友圈海报生成（可长按保存） |

照片和进度都存在浏览器本地（localStorage），不需要服务器；换手机或清缓存后勾选进度会重置。

## 怎么改成你们自己的内容

打开 `index.html`，找到 `<script>` 开头的 **「配置区」**（`const CONFIG = {...}`），只改这一块就行：

- `me` / `you`：双方称呼（页面顶栏、海报里的署名）
- `startDate`：在一起的日期，格式 `YYYY-MM-DD`，天数、倒计时、海报都会自动算
- `secretCode`：秘密小屋的四位密码（默认 `0429`）
- `timeline`：时间轴节点，`date` 日期、`title` 标题、`desc` 文案、`scene` 占位插画（`ill1`~`ill6`）
- `photos`：照片墙，`caption` 配文；默认是内置的 6 张 SVG 插画
- `quotes`：首页「今日一句」的句子池
- `quiz`：问答题目。`q` 题目、`options` 四个选项、`a` 正确答案下标（从 0 开始）、`tip` 解析
- `gacha`：扭蛋池，`type` 用「情话 / 约会 / 吃什么」三种之一
- `letter`：小屋里的情书正文 `lines` 和落款 `sign`
- `future`：未来清单条目
- `scratchText`：刮刮乐底下藏的那句话
- `posterQuotes`：朋友圈海报的句子池

## 怎么换成真实照片

1. 把照片放进 `assets/` 文件夹（建议压到 800px 宽左右，jpg/webp）。
2. 在 `CONFIG.timeline` 或 `CONFIG.photos` 对应项里加一个 `src` 字段，例如：

```js
{ date: '2023.04.29', title: '在一起', desc: '……', scene: 'ill1', src: 'assets/p0.jpg' }
```

有 `src` 时页面会优先用真实照片，`scene` 只作为兜底。

## 怎么更新部署

改完文件后在 GitHub 仓库 `yangasjnfga/yangasjnfga.github.io` 里直接上传覆盖 `index.html`（或用 git push 到 `main` 分支），等一两分钟 Pages 自动重新发布即可。

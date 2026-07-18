# 约会邀请页

一个纯静态的四步约会邀约网页，对方打开链接后选择时间和想吃的东西，你微信实时收到通知。

## 页面流程

```
第1页：邀约 → 第2页：选时间 → 第3页：选吃的 → 第4页：邀请卡
```

1. **邀约** — 标题+文案+"好呀"按钮 + "还是算啦"（鼠标碰到会逃跑，3次后飞出消失）
2. **什么时候有空** — 两个输入框：选一天 + 几点见
3. **想吃什么** — 8种食物网格卡片，点选一个
4. **邀请卡** — 仪式感结果页，显示日期/时间/食物/地点，适合截图

## 文件结构

```
date-invite/
  index.html    # 唯一文件，所有页面和逻辑都在里面
```

## 配置

编辑 `index.html` 顶部的配置变量：

```js
var DEMO_MODE = false;                          // 上线时设为 false
var SCKEY = "SCTxxxxxxxxxxxxxxxxxxxxxxxxxxxx";  // Server酱 SendKey
var INVITE_TEXT = "一起去看电影";                // 自定义邀请文案
```

## 获取 Server酱 SendKey

1. 打开 https://sct.ftqq.com
2. 微信扫码登录
3. 复制 SendKey 填入上面的 `SCKEY`

## 自定义内容

### 修改邀请文案
找到 `<div class="title">` 和 `<div class="message">` 改文字。

### 修改食物选项
找到 `<div class="food-grid">`，按格式增删：
```html
<div class="food-card" onclick="pickFood('火锅')">
  <span class="food-emoji">&#127754;</span>火锅
</div>
```

### 修改邀请卡签名
找到 `<div class="invite-sign">—— 你的专属邀约</div>`。

## 部署

### Gitee Pages（国内推荐）
1. 上传 `index.html` 到 Gitee 仓库
2. 服务 → Gitee Pages → 启动
3. 地址：`https://用户名.gitee.io/仓库名/`
4. 每次更新后需手动点"更新"

### Vercel（海外速度好）
1. 打开 https://vercel.com
2. 拖拽整个 `date-invite` 文件夹进去
3. 自动部署，拿到 `xxx.vercel.app` 链接

### GitHub Pages
1. 推送到 GitHub 仓库
2. Settings → Pages → 选分支 → Save
3. 地址：`https://用户名.github.io/仓库名/`

## 技术栈

- 纯 HTML + CSS + JS，无依赖
- 页面切换：CSS transition + opacity/translateX
- 通知：Server酱 HTTP API
- 逃跑按钮：position:relative + left/top 真实位移（适配手机触摸）

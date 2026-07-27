# 王伟成个人主页

这是一个可直接打开的静态个人网页，包含：

- 个人介绍 Hero 区
- 关于我
- 技能展示
- 精选项目
- 成长路径
- 联系方式
- 响应式移动端导航
- 滚动显现动画

## 如何预览

方式一：直接双击打开：

```bash
open index.html
```

方式二：启动一个本地静态服务：

```bash
python3 -m http.server 8080
```

然后访问：

```text
http://localhost:8080
```

## 如何修改成你的真实信息

主要修改 `index.html`：

- 把邮箱 `your-email@example.com` 换成你的真实邮箱
- 把 GitHub 链接换成你的主页
- 替换项目名称、项目描述和经历内容
- 如果想换头像，可以把 `.avatar` 文本替换成图片结构

视觉样式在 `styles.css` 中，交互逻辑在 `script.js` 中。

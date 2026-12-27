![After School Arcana 封面](https://cdn.jsdelivr.net/gh/lil-spidey/After-School-Arcana@138485ad97c3b2ee42e8a86a777b2182aea28f1e/cover.jpg)

# After School Arcana · 放学后的阿尔卡那

**把日常，存成一段剧情。**

把一张生活照转成《女神异闻录 3 Reload》风格的静态游戏画面。保留照片里的穿搭、动作和同伴，再由你决定这一天停在哪个时刻，谁先开口。

**v1.4.0 RC2** · Apple 芯片 Mac · 简体中文 · 非官方个人项目

## 五个瞬间

### 006　沙发三人组

[![三个人靠在沙发上，一人托腮，一人嘟嘴，一人举起衣袖](https://cdn.jsdelivr.net/gh/lil-spidey/After-School-Arcana@138485ad97c3b2ee42e8a86a777b2182aea28f1e/previews/006.jpg)](006.png)

[查看高清原图 · 006](006.png)

三个人挤在一起，手臂交叠，表情各不相同。这里保留完整的游戏场景，关掉界面，让动作讲故事。

### 003　餐厅午后

[![窗边的女生与午后旁白](https://cdn.jsdelivr.net/gh/lil-spidey/After-School-Arcana@138485ad97c3b2ee42e8a86a777b2182aea28f1e/previews/003.jpg)](003.png)

[查看高清原图 · 003](003.png)

> 和她一起度过了愉快的午后……

照片里没有人说话的时候，一句旁白就够了。

### 029　汉堡自拍

[![俯拍举起汉堡的女生，左下为对话立绘](https://cdn.jsdelivr.net/gh/lil-spidey/After-School-Arcana@138485ad97c3b2ee42e8a86a777b2182aea28f1e/previews/029.jpg)](029.png)

[查看高清原图 · 029](029.png)

> ……等我咽下去再拍嘛。

俯拍镜头保留了举起汉堡的动作。左下角单独绘制的半身像，让人看清她说话时的表情。

### 023　生日愿望

[![两位女生的生日对话和三个回答选项](https://cdn.jsdelivr.net/gh/lil-spidey/After-School-Arcana@138485ad97c3b2ee42e8a86a777b2182aea28f1e/previews/023.jpg)](023.png)

[查看高清原图 · 023](023.png)

蜡烛还没吹灭，先想想你会怎么回答。画面里的三个选项可以自定义，选中状态会随成图一起保存。

### 033　一起包饺子

[![厨房里三人一起包饺子，前景是捧饺子的女生与穿围裙的男生](https://cdn.jsdelivr.net/gh/lil-spidey/After-School-Arcana@138485ad97c3b2ee42e8a86a777b2182aea28f1e/previews/033.jpg)](033.png)

[查看高清原图 · 033](033.png)

> 看，我包的第一个饺子像不像月亮？

三个人都在场，只有两个人出现在对话框两侧。你可以指定谁说话，也可以让同伴留在背景里。

## 试试你的照片

上传一张照片，选择一种模式。带界面时，先确认日期、时段和文案。星期与月相根据日期和本地时刻计算，默认使用北京时间。

| 模式 | 可以这样说 |
| --- | --- |
| 日常探索 | 使用 `$p3r-photo` 转绘这张合照，保留每个人的动作，不加界面。 |
| 旁白 | 使用 `$p3r-photo` 做成今天放学后的场景，帮我写一句旁白。 |
| 剧情对话 | 使用 `$p3r-photo` 保留三个人，让左边女生和中间男生对话。今天夜晚，给我三个回答。 |

## 安装与运行

**RC2 Lite 精简版**不含游戏截图裁片、内置人物样片及截图字形，使用系统字体。可自行提供参考图。示例图来自开发版，效果和字形可能不同。

本候选版适用于 **Apple 芯片 Mac**。请准备原生 arm64 Node.js、Python 3.9+、系统中文字体和支持参考图编辑的图像生成工具。开发环境为 Node.js 24 和 Python 3.14。安装包内含画布依赖，图像模型由宿主提供。

1. [下载 RC2 Lite 安装包](p3r-photo-v1.4.0-rc.2-lite-macos-arm64.zip?raw=true)（SHA-256 为 `f52a2bcaccecf73f97536727e979f012b2a468a32057b9037fa5db756181d325`）。请直接解压上述安装包。
2. 解压后，将含有 `SKILL.md` 的整个 `p3r-photo` 文件夹放到 `~/.agents/skills/`。升级前将旧文件夹移出技能目录并备份。最终路径应为 `~/.agents/skills/p3r-photo/SKILL.md`。
3. 在终端运行以下命令，检查架构、绘图库和日历功能。

```sh
cd ~/.agents/skills/p3r-photo
node -p 'process.arch'
node -e "require('@napi-rs/canvas').createCanvas(1,1)"
python3 scripts/calendar_ui.py 2026-12-23 傍晚
```

第一条 Node 命令应输出 `arm64`，第二条应无报错，日历应显示星期三。若显示 `x64`，请切换到原生 arm64 Node.js。

4. 重新打开宿主会话，附上照片，输入「使用 $p3r-photo 做日常探索，不加界面」。如需卸载，将该目录移出技能目录即可。

输出为静态 PNG。以上样片来自不同开发阶段，保留了各自的界面版本。

[查看五组作品海报](poster.jpg)

本项目与 ATLUS、SEGA 无官方关联。作品与相关标识归各自权利人所有。转载或公开使用前请确认素材与肖像授权。

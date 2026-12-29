[![组胚修炼场 · 组织学与胚胎学 · 章节练习与错题复盘](showcase/cover.jpg)](https://delermanboy.github.io/histology-quiz/)

# 组胚修炼场

把 628 道组织学与胚胎学练习按章节排开，方便逐章练习和考前复盘。

**[↗ 在线体验](https://delermanboy.github.io/histology-quiz/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 从一张切片开始

看完一章，先用章节题检查自己能否辨认结构，再用乱序题检验能否区分相近概念。遇到容易混淆的题目，可以收藏起来集中复习。

[查看题库文件](questions.json)

## 界面预览

| 章节选择 | 练习进度 |
| :---: | :---: |
| [![章节选择](showcase/detail.jpg)](showcase/detail.jpg) | [![练习进度](showcase/home.jpg)](showcase/home.jpg) |

<sub>封面为主题插画，仅作视觉展示。上方两图为项目界面截图。</sub>

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。

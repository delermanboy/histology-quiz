[![组胚修炼场 · 组织学与胚胎学 · 章节练习与错题复盘](showcase/cover.svg)](https://delermanboy.github.io/histology-quiz/)

# 组胚修炼场

把 628 道组织学与胚胎学练习按章节排开，方便逐章练习和考前复盘。

**[↗ 在线体验](https://delermanboy.github.io/histology-quiz/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 从这里开始

从「门派修炼」选上皮组织或结缔组织。第一轮结束后，到「破绽复盘」重做错题。想打乱章节顺序时，选「乱序修炼」。

## 界面预览

| 章节选择 | 练习进度 |
| :---: | :---: |
| [![章节选择](showcase/detail.jpg)](showcase/detail.jpg) | [![练习进度](showcase/home.jpg)](showcase/home.jpg) |

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。

> 最好的语法是什么样?本来就是它应该有的样子,可以做到望文生义,即使第一次看到其语法,就能大概知道它要做什么,markdown语法一定程度上做到了这一点,下面通过语法和实际效果的展示简要介绍一下 Markdown 的语法,留待翻译查看备用.

# 标签

```
# 一级标签
## 二级标签
### 三级标签
#### 四级标签
##### 五级标签
###### 六级标签
```

# 一级标签
## 二级标签
### 三级标签
#### 四级标签
##### 五级标签
###### 六级标签

---

# 强调

```
*这里的文字是斜体*
_这里的文字是斜体_

**这里的文字会加粗**
__这里的文字会加粗__

*你 **可以** 组合使用*
```

*这里的文字是斜体*
_这里的文字是斜体_

**这里的文字会加粗**
__这里的文字会加粗__

---

# 列表

## 无序列表

```
* Item 1
* Item 2
  * Item 2a
  * Item 2b
```

* Item 1
* Item 2
  * Item 2a
  * Item 2b

## 有序列表

```
1. Item 1
2. Item 2
3. Item 3
   * Item 3a
   * Item 3b
```

1. Item 1
2. Item 2
3. Item 3
   * Item 3a
   * Item 3b

---

# 链接

```
[Github](https://github.com)
```

[Github](https://github.com)

---

# 图片
只要记住链接语法,图片语法就是前面多个`!`

```
![Avatar](https://github.com/ibrother.png)
```

![Avatar](https://github.com/HackTec.png)

---

# 引用

```
> 这里是对他人言论或作品内容的引用,如有侵权,来打我呀.
```

> 这里是对他人言论或作品内容的引用,如有侵权,来打我呀.

---

# 代码块

<pre>
```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```
</pre>

```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```

---

# 行内代码
> 有些的时候需要在一句话内使用代码,比如一个简短的命令,这个时候建议使用行内代码.

```
比如你错误的运行了 `sudo rm -rf / --preserve-root`
```

比如你错误的运行了 `sudo rm -rf / --preserve-root`

---

# 删除线

```
有种的~~不要删帖~~
```

有种的~~不要删帖~~

---

# 分割线

```
下面是一条华丽的分割线
---
```

下面是一条华丽的分割线
---

# GFM
下面是Github定制的语法

## Username @mentions
直接@github用户名,github会自动转换链接, wiki里面并未生效,应该在项目和issue等地方使用

```
@Voidly @kingname
```

@Voidly @kingname
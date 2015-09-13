#协作流程

##流程之前必看


> * **如果是章节概要翻译，以章节一为例：请命名为`Chapter1.md`。**
> * 请每次在翻译前进行[同步](#同步)




* 将<https://github.com/HackTec/Effective-Python>fork到自己账号下。
* 添加upstream为主仓库：`git remote add upstream git@github.com:HackTec/Effective-Python.git`
* `cd en`
* 找到自己负责的部分所在章节（如Chapter1）`cd Chapter1`，然后选择自己喜欢的编辑器`vim、emacs、sublime、mou等等`，若无负责章节的目录，自行创建。
* 在章节中创建`md`文件，如`Item1.md`，然后将英文的内容复制粘贴进去。若有代码，将代码块用`md`格式展现。
* 完成后修改`SUMMARY.md`文件，在里面找到自己刚刚新建的部分，将那部分进行修改，如:`Item 1: Know Which Version of Python You’re Using `,将其改为:`[Item 1: Know Which Version of Python You’re Using ](Chapter1/Item1.md)`，PS：也就是说是`Item1`的相对路径。
* 完成后提交`git add en/Chapter1/Item1.md en/SUMMARY.md `。
* `git commit -m 'Item1'`
* `git push origin master`
* 然后给HackTeck提交pr。提交pr见[提交pr](#提交pr)。
* 英文的提交后进入中文目录（`cd zh`）中进行翻译。具体流程同英文流程。







##提交pr

* 先进入自己fork的项目，点击compare：

![](https://github.com/HackTec/wiki/blob/master/img/compare.png?raw=true)

* 然后create pr：

![](https://github.com/HackTec/wiki/blob/master/img/createpr.png?raw=true)

* 最后在检查无误后merge pr：

![](https://github.com/HackTec/wiki/blob/master/img/createpr.png?raw=true)


##同步

* git remote add upstream git@github.com:HackTec/Effective-Python.git
* git fetch upstream
* git merge upstream/master
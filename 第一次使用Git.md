Git 是目前世界上被最广泛使用的现代软件版本管理系统。Github是目前世界上最大的开源社区，如果你想利用好Github，Git是你必须要掌握的工具。

[git简易指南](http://rogerdudler.github.io/git-guide/index.zh.html)，这个教程很简单，快速帮你了解git，13页PPT形式的内容就说明了git最基本的操作精华。

## 第一次安装 Git

#### Mac

你既然是mac电脑，别急于单独安装git。

Mac电脑自带Xcode开发软件，Xcode有一款工具叫Command Line Tools(Xcode默认不带这个工具)。所以我们先安装Xcode的Command Line Tools即可。

打开Mac的终端
![](https://raw.githubusercontent.com/wiki/xugy0926/getting-started-with-javascript/terminal.png)

并输入下面指令
```
xcode-select --install
```

![](https://raw.githubusercontent.com/wiki/xugy0926/getting-started-with-javascript/xcode-select-install.png)

如何判断xcode的Command Line Tools呢？
在终端再次输入`xcode-select --install`， 如果终端出现以下信息表面你已经安装完Command Line Tools了。
```
xcode-select: error: command line tools are already installed, use "Software Update" to install updates
```
Xcode的Command Line Tools安装成功后，Git也意味着安装成功了。

检查Git命令是否成功，在终端输入`git --version`

![](https://raw.githubusercontent.com/wiki/xugy0926/getting-started-with-javascript/git-check.png)

#### windows
下载 Git SCM, https://git-scm.com/download/win

#### Linux

在终端输入
```
sudo apt-get install git
```

安装成功后，执行下面命令检查git的安装状态。
```
git --version
```

## 第一次上手

#### 1. 第一次克隆一个项目到你的电脑上

```
// 创建一个工作用的文件夹，命名为my_project。这样做的目的是把你从git上下载下来的项目都规整到文件夹my_project里。
mkdir my_project 

// 进入文件夹my_project 
cd my_project

// 开始克隆项目    
git clone https://github.com/xugy0926/getting-started-with-javascript.git
```
注意：

git clone的时候要使用https的url。不建议用ssh那个地址。

![](https://raw.githubusercontent.com/wiki/xugy0926/getting-started-with-javascript/https-clone-url.png)

克隆成功后，在文件夹my_project下就会有一个项目文件夹getting-started-with-javascript。

如果你真的要用ssh那个url，可能会出现下面的错误提示
```
Warning: Permanently added the RSA host key for IP address '#{Some IP address}' to the list of known hosts.
```
这是因为你本地电脑没有和github建立安全的链接。使用ssh连接配置请参考https://help.github.com/articles/connecting-to-github-with-ssh/

git clone 

![](https://raw.githubusercontent.com/wiki/xugy0926/getting-started-with-javascript/git-check.png)

#### 2. 第一次改动

1. 你可以修改项目getting-started-with-javascript里面的文件。
2. 你也可以添加一张图片或一个文件。

#### 3. 第一次查看你改动的文件

```
// 确保你当前的终端进入到了项目getting-started-with-javascript
cd getting-started-with-javascript

// 查看文件的变化状态
git status
```

#### 4. 第一次把改动在本地做一次提交

```
// 把修改过的文件做全部的添加
git add -A

// 把被添加的文件做本地提交
git commit -m "代码提交的日志信息"
```

#### 5. 第一次把提交都本地仓库的代码推送到远程（服务器）仓库

```
git push origin master
```

注意：
因为git@github.com:xugy0926/getting-started-with-javascript.git项目是我的，所以你推送一定会失败。
如果你想推送成功，你可以尝试在github上自己新建一个项目来试验上面的动作。

#### 6. 第一次在github上创建一个项目

进入github.com，点击new repository

![](https://raw.githubusercontent.com/wiki/xugy0926/getting-started-with-javascript/new-repository.png)

项目创建以后，你可以用你自己的项目重复1-5的步骤。

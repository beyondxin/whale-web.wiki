## 0

> python版本切换 2.X -> 3.X

参考：https://blog.csdn.net/wz947324/article/details/80228679

---

git 同步远程仓库到本地的傻瓜教程

https://www.cnblogs.com/codehome/p/10075823.html

建议先学习一下git入门了解运行机制

https://www.liaoxuefeng.com/wiki/896043488029600

### 1

> 安装完pipenv，同步依赖包: `pipenv sync`，报错Python 3.8 was not found on your system...
>
> 升级3.8后依然报错

可能是pipfile中记录的python版本与本地的python版本不一致导致

解决方案参考：https://www.cnblogs.com/kaerxifa/p/11875710.html

## 2

安装完pipenv，pipenv sync报错 “pipenv: command not found”

原因可能是未添加路径，可尝试两种解决方案：

1

```
$sudo pip install pipenv
```

2

```python
PYTHON_BIN_PATH="$(python -m site --user-base)/bin"
PATH="$PATH:$PYTHON_BIN_PATH"
```

参考：https://stackoverflow.com/questions/46391721/pipenv-command-not-found

## 3

>  系统默认的python版本是2，后来用anaconda安装了3，使用python manage.py 报错

通过以下代码可切换python环境

```
source activate python36
```

在此之前可通过

```
conda info --envs
```

查看电脑中有哪些python版本

参考：https://zhuanlan.zhihu.com/p/36386617

## 5

django需要3.2版本，安装django的时候要声明版本

```
pip3 install django==3.2
```

## 4

> 已安装过npm依赖包，启动前端：`npm run serve`无效

如果项目换文件夹，要重新安装一遍依赖包



# Task 1

> 安装docker出错：
>
> Failure while executing; `git clone https://github.com/Homebrew/homebrew-cask /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask --origin=origin` exited with 128.
>
> 

  

修改密码，吐血了快！！！！！！

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root1234';

https://www.cnblogs.com/yalong/p/14136997.html

https://blog.csdn.net/say_c_box/article/details/72842286?utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-1.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-1.control



# Task 4



1、环境已安装完成，则

```
pipenv shell #激活环境
python manage.py runserver 127.0.0.1:$PORT
```

可启动服务



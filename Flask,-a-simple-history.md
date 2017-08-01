有一个开源组织叫做Pocoo,开始为了做出一个类似phpBB的BBS系统，期间就开发出了许多出名的工具，如下:
* Flask
* Jinja
* Werkzeug
* Sphinx
* Pygments
* etc

如今这个BBS早已经销声匿迹，但是这些子项目却声名鹊起。

Pocoo这个组织的主要著名开发者如下：
### Georg Brandl
Georg Brandl is a Python core developer since 2005, and cares for its documentation at docs.python.org.He is blogging on pythonic.pocoo.org. Follow Georg on twitter: @birkenfeld
![Georg Brandl](http://www.pocoo.org/_images/georg-brandl.png)

### Armin Ronacher
Armin Ronacher is a passionate Python, Ruby, PHP, C, C#, Java and JavaScript developer with interest in web development, 3D graphics and Open Source. He is blogging on lucumr.pocoo.org. Follow Armin on twitter: @mitsuhiko

![Armin Ronacher](http://www.pocoo.org/_images/armin-ronacher.png)

etc ...

如下列表是Armin Ronacher主要的project:
* Jinja
* Werkzeug
* Flask
* Flask-SQLAlchemy
* Flask-OpenID
* Flask-OAuth
* Flask-Babel

这里要说的Flask微框架就是Armin Ronacher开发出来的。

在2010年快四月的时候，Ronacher决定在Apr 1st的时候开个玩笑，所以他就将做Pocoo过程中的一些组件工具如：Werkeug, Jinja, Simpljson打包进入一个文件，并添加了一些胶水代码，就组装成了一个十分简单的micro-framework -- **Denied**
![Denied Framework](https://lh3.googleusercontent.com/-x3bL6Yq5zDM/WX_612x8FoI/AAAAAAAACS8/YdYWFuubLqoL3FwfEeoXEyEw9_IdSh21ACL0BGAYYCw/h827/2017-07-31.png)

为了使这件事情更加逼真，Ronacher专门为Denied写了一个主站，并且里面提供简单的example。
![Denied Official Site](http://ww2.sinaimg.cn/mw690/006faQNTgw1f2gypgqnwej30ml0keadj.jpg)

```Python
from deny import *

@route('/')
def welcome():
  return "welcome to deny"

if __name__ == '__main__':
  run()
```

Reference:   
[Pocoo](http://www.pocoo.org/team/#team)  
[Flask, Armin Ronacher](http://lucumr.pocoo.org/2010/4/3/april-1st-post-mortem/)  
[Armin Ronacher](https://en.wikipedia.org/wiki/Armin_Ronacher)  
[april fools joke](http://codingpy.com/article/april-fools-joke-became-flask/)  


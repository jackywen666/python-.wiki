一、可以安装专门的str字符编码判断模块来判断字符编码
下载地址：
1.推荐地址： http://download.csdn.net/download/aqwd2008/4256178 
2.官方地址： http://pypi.python.org/pypi/chardet

安装chardet模块
chardet文件夹放在/usr/lib/python2.4/site-packages目录下

[root@sha-sso-data01 chardet]# python
Python 2.4.3 (#1, Sep 21 2011, 19:55:41) 
[GCC 4.1.2 20080704 (Red Hat 4.1.2-51)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import chardet
>>> chardet.detect("我")
{'confidence': 0.505, 'encoding': 'utf-8'}

二、手动转义编码格式

新手写pyhton程序经常遇到编码问题，其实是对py的编码不熟悉，经常范小毛病，郁闷好久。。。
今天终于搞懂的py的编码。
1. pyhton的所有内置库、方法接受的是unicode编码的字符串。
2. str.decode 函数就是转成unicode编码，所以能decode的字符串传级python的内置库、函数都能正确运行。
3.问题在于这个decode函数解码时到底要传哪个参数：utf-8,gbk,gb2312......等N种编码。参数不当，就会抛类似异常：
UnicodeDecodeError: 'gbk' codec can't decode bytes in position 2-3: illegal multibyte sequence
   UnicodeDecodeError: 'utf8' codec can't decode bytes in position 0-1: invalid data
下面举个例子：
#coding:utf-8    
 #指定本文件编码为utf8   
import os   
# 以下为示例代码，不一定能运行。随意写的，无编译运行过。   
# 例子以XP平台为例，因为linux平台编码（UTF-8）与window平台（GBK）不一样。   
# 假设D盘下面有很多中文名称文件   
filelist = os.listdir(r"d:\\") # 此处返回的list中的中文是以GBK编码的，你可以通过查看cmd窗口属性看到。   
for path in filelist:   
    if os.path.isdir(path): continue   
     fp = open(path.decode("GBK") , 'rb')  # 如果此处用 path.decode("UTF-8") 就会抛异常，原因是wind的dir命令返回的是GBK编码   
    print len(fp.read())   
     fp.close()   
filepath =r"d:\\中文文件.doc"             # 假设此文存在，记得要带中文   
fp = open(filepath.decode('utf-8'), "rb") #这里使用utf8参数进行解码，原因是文件头里有句coding: utf-8   
print len(fp.read())   
fp.close()   
path2 = u"d:\\中文文件.doc"  # 假如这里有个u在前面，这个变量就是unicode编码了，不用解码。   
fp = open(path2, 'rb')   
print len(fp.read())   
fp.close()   




三、编码问题
1、使用该连接（conn=MySQLdb.connect(self.host,self.user,self.passwd,self.db,self.port,self.charset,cursorclass = MySQLdb.cursors.DictCursor)）语句时，当sql条件或sql查询结果中包含中文时，中文一直显示问号（?）

def selSql(self,selSql):
     #创建数据库连接
    conn=MySQLdb.connect(self.host,self.user,self.passwd,self.db,self.port,self.charset,cursorclass = MySQLdb.cursors.DictCursor)
    try:
        #创建游标
        cur=conn.cursor()
        #执行sql并保存执行结果
        cur.execute(selSql)
        number=cur.fetchall()
        #print number
    except Exception as e:
        print e
    #关闭数据库连接
    cur.close()
    return number

解决方法：

1、在脚本开头添加
# -*- coding: UTF-8 -*-
import  sys
reload(sys)
sys.setdefaultencoding('utf8')

2、将上述sql连接语句修改为：

conn=MySQLdb.connect(host=self.host,user=self.user,passwd=self.passwd,db=self.db,port=self.port,charset=self.charset,cursorclass = MySQLdb.cursors.DictCursor)


通过上述两种方法问题得到完美解决。

原因分析：

1、查看mysql连接connect方法如下：

def Connect(*args, **kwargs):
    """Factory function for connections.Connection."""
    from connections import Connection
    return Connection(*args, **kwargs)


该方法支持两种类型的参数传递方式，其中*arg以元组方式进行传递，**kwargs以dict方式（键值）传递，且参数可为空。
从上述问题可分析出python2.7中的connect方法当以dict方式传参时可以支持中文字符

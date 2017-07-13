#!/usr/bin/python
# -*- coding: utf-8 -*-
import MySQLdb,types
import MySQLdb.cursors
import sys
import chardet
from lyFunction import PubFunction
reload(sys)
sys.setdefaultencoding('utf8')
#####数据库操作类，主要用于执行增删改查等方法
class MySqlAct:
    def __init__(self,host="127.0.0.1",user="root",passwd="111111",db="autotest_3core",port=3306,charset='utf8'):
        self.host=host
        self.user=user
        self.passwd=passwd
        self.db=db
        self.port=port
        self.charset=charset
        self.pubf = PubFunction()
    #-------执行查询sql语句----------
    def selSql(self,selSql):
         #创建数据库连接
        conn=MySQLdb.connect(host=self.host,user=self.user,passwd=self.passwd,db=self.db,port=self.port,charset=self.charset,cursorclass = MySQLdb.cursors.DictCursor)
        number=""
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

if __name__=='__main__':
    test=MySqlAct(host="127.0.0.1",user="root",passwd="111111",db="autotest",port=3306,charset='utf8')
    #print "字符编码1为：", chardet.detect(condition)
    sql1="select * from interface where interface_order = '1001003'"
    is_run=test.selSql(sql1)
    print is_run[0]['case_name']

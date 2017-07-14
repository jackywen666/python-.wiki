一、sql语句包含多个变量通过%将字符串和变量进行拼接

updateSql="update interface t set t.response_head =%s,t.response_body=%s where t.interface_order=%s"%(postRequest[0],postRequest[1],CaseNum[i]["interface_order"])
testDB.selUpdate(updateSql)

tips：如果需要修改的变量内容为字符串，则需要添加引号，如：'%s'

updateSql="update interface t set t.response_head ='%s' ,t.response_body='%s' where t.interface_order=%s"%(text,postRequest[1],CaseNum[i]["interface_order"])

二、使用update语句操作时，set字段值内容太多，字符超限（如上，将请求报文体更新到数据库），如何解决？
如下语句所示：

updateSql="update interface t set t.response_head =%s,t.response_body=%s where t.interface_order=%s"%(postRequest[0],postRequest[1],CaseNum[i]["interface_order"])

错误提示信息如下：

MySql操作--执行update操作失败： must be string or read-only buffer, not tuple

原因分析：
并不是因为字符太长，只要数据库的表字段类型设置为mediumtext或longtext，是允许这样更新的。
实际原因在于：更新sql语句应该是string类型，而给的却是tuple类型。正如错误信息所示。


解决方法：将函数selUpdate(self,*updateSql)中的*给去掉，问题得到解决。

三、mysql出现死锁

错误信息如下：
 (1205, 'Lock wait timeout exceeded; try restarting transaction')

原因分析：死锁

1）特别是当一个SQL执行完了，但未COMMIT，后面的SQL想要执行就是被锁，超时结束；
DBA光从数据库无法着手找出源头是哪个SQL锁住了；
有时候看看show engine innodb status , 并结合 show full processlist; 能暂时解决问题；但一直不能精确定位；

2）information_schema 库中增加了三个关于锁的表（MEMORY引擎）；
innodb_trx ## 当前运行的所有事务
innodb_locks ## 当前出现的锁
innodb_lock_waits ## 锁等待的对应关系

解决方法：kill ‘线程ID’ ，问题得以解决
命令： KILL 50



四、执行update语句时，没有报错也没有成功

原因分析：
1）执行update语句后没有进行提交
2）执行update后也没有关闭连接
以上错误（1）也是导致锁表的主要原因

解决方法：添加红色部分问题得以解决

def selUpdate(self,updateSql):
    conn=MySQLdb.connect(host=self.host,user=self.user,passwd=self.passwd,db=self.db,port=self.port,charset=self.charset,cursorclass = MySQLdb.cursors.DictCursor)
    number=""
    try:
        #创建游标
        cur=conn.cursor()
        #执行sql并保存执行结果
        cur.execute(updateSql)
        conn.commit()
    except Exception as e: 
        print "MySql操作--执行update操作失败：",e
    cur.close()


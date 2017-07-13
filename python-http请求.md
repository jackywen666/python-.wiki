Welcome to the python- wiki!
一、python自带库----urllib2
 python自带库urllib2使用的比较多，简单使用如下：
1）简单的get请求
import urllib2
response = urllib2.urlopen('http://localhost:8080/jenkins/api/json?pretty=true')
print response.read()

二、python自带库--httplib
httplib是一个相对底层的http请求模块，urlib就是基于httplib封装的。简单使用如下：
1）以post请求为例
import httplib, urllib
params = urllib.urlencode({'@number': 12524, '@type': 'issue', '@action': 'show'})
headers = {"Content-type": "application/x-www-form-urlencoded",  "Accept": "text/plain"}

conn = httplib.HTTPConnection("bugs.python.org")
conn.request("POST", "", params, headers)
response = conn.getresponse()
data = response.read()
print data
conn.close()

备注：请求参数都是以dict类型传递的

三、第三方库--requests
1、以post为例

payload = {'key1': 'value1', 'key2': 'value2'}
r = requests.post("http://httpbin.org/post", data=payload)
print r.text

2、实际项目例子

import httplib,urllib,requests
class httpAct:
    def __init__(self,request_header={"Accept-Language":"zh-CN,zh"},request_body={'UserID':'xn001241','Password':'Nc@20170210'},url="http://10.18.4.7:8080/nc/Logon.jsp",request_ip="10.18.4.7",port=8080):
        self.request_header=request_header
        self.request_body=request_body
        self.url=url
        self.request_ip=request_ip
        self.port=port
    ###使用第三方方法发送post请求
    def postRequestTest(self):
        try:
            r = requests.post(self.url, data=self.request_body)
            response_status =r.status_code
            response_head=r.headers
            response_body=r.text
            requests_cookie=r.cookies
            response_list=[response_head,response_body,response_head["Set-Cookie"]]
            #####将请求返回的cookie进行保存
            # print "cookie is：",response_head["Set-Cookie"]
            return  response_list
        except Exception as e:
            print "请求连接异常信息为：",e
    def getRequestTest(self,requests_cookie):
        try:
            self.url=self.url.strip()
            print "请求的cookie：",requests_cookie
            test_cookie=requests_cookie
            print "url 为:",self.url
            print "url 类型2为:",type(self.url)
            r = requests.get(self.url, cookies=test_cookie)
            response_status =r.status_code
            response_head=r.headers
            response_body=r.text
            requests_cookie=r.cookies
            # print response_head
            response_list=[response_head,response_body]
            #####将请求返回的cookie进行保存
            return  response_list
        except Exception as e:
            print "请求连接异常信息为：",e
    #以下函数主要用设置保存cookies
    def set_cookie(self,request_cookie):
        try:
            cookies={}#初始化cookies字典变量
            for line in request_cookie.split(';'):   #按照字符：进行划分读取
                #其设置为1就会把字符串拆分成2份
                name,value=line.strip().split('=',1)
                cookies[name]=value  #为字典cookies添加内容
                return cookies
                # cookies=req_cookie.split(";")
                # return cookies[0]
        except Exception as e:
            print "获取cookie信息异常：",e

if __name__=='__main__':
    test=httpAct()
    print test.postRequestTest()[1]

##备注：cookie处理方式，1）先将请求响应的cookie存放在变量中或存在某个文件中 2）然后将cookie字符进行处理，最终修改为dict类型进行返回 3）获取处理过的cookie作为参数传递给后续的请求
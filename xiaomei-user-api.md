### 整体描述
- 接口地址
  123.56.219.148:8080
- 接口返回
  `{"ec":xx,"data":xx,"em","this is a msg"}`
  `ec == 0 表示成功,否则失败`   
- 提交数据 基本使用 post + application/json 方式
- 读取数据 Get 即可
### 接口描述
##### 注册用户接口

Example:
~~~
 curl -X POST -H 'Content-type: application/json' http://123.56.219.148:8080/api/user/student/register --data '{"password":"password","phone":123456789,"inviteCode":123,"verifyCode":10000}'
{"data":{"register":"success","token":"5f29250b518645b6891f1a7c76af76ef","sid":10000,"role":"student"},"ec":0}
~~~
Result:
 - 注册成功后 自动登录
 - ec =  1; 表示验证码不对
 - ec = 500; 内部错误



##### 发送验证码接口

Example:
~~~
curl -X POST -H 'Content-type: application/json' http://123.56.219.148:8080/api/sendCode --data '{"phone":"123456789"}'
{"msg","xx",ec":0}
~~~

##### 登录接口
Example
~~~
 curl -X POST -H 'Content-type: application/json' http://123.56.219.148:8080/api/user/student/login --data '{"phone":"123456789","loginWay":"PASSWORD","password":"password"}'
{"data":{"login":"success","token":"0e8d51606e824384b91d43e07177b24f","sid":10001,"role":"student"},"ec":0}
~~~
Params:
 - 登录可能分为多种形式，现有 phone+password 或者 phone + 验证码
 - loginWay（登录方式）必传，PASSWORD | PHONE_CODE

Result:
 - ec=0
 - ec=500 内部error

##### 找回密码接口
Example
~~~
curl -X POST -H 'Content-type: application/json' http://123.56.219.148:8080/api/user/student/resetPassword --data '{"phone":"123456789","verifyCode":"XX","pssword":"123456"}'
{"data":{"reset":"success","token":"1c546fa7522c4cc080410961cb7d88ad","sid":10001,"role":"student"},"ec":0}
~~~

Result:
 - 修改完密码之后 自动重新登录 给了一个新的token 有效期是24h
 - ec = 1 验证码不对

##### 更改用户信息
Example
~~~
curl -X POST -H 'Content-type: application/json' http://123.56.219.148:8080/api/user/student/update --data '{"name":"xxx"}'
~~~
Params:
- 可更改的字段
~~~
  phone              VARCHAR(20)  NOT NULL,
  english_name       VARCHAR(20)           DEFAULT NULL,
  chinese_name       VARCHAR(20)           DEFAULT NULL,
  sex                TINYINT(1)   NOT NULL DEFAULT 0
  COMMENT '0 未设置，1 男, 2女',
  age                TINYINT(2)   NOT NULL DEFAULT -1,
  english_learn_age  TINYINT(2)   NOT NULL DEFAULT -1,
  birth_day          DATETIME              DEFAULT NULL,
  profile            VARCHAR(255)          DEFAULT NULL,
  portrait           VARCHAR(255)          DEFAULT NULL,
  address            VARCHAR(255)          DEFAULT NULL,
  email              VARCHAR(64)           DEFAULT NULL,
~~~
.....

权限：需要学生用户登录

Result:
- ec = 0
- ec = 403 未登录 权限不足

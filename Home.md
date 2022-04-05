下载项目,导入maven依赖。
<br/><br/>
注册腾讯云
<br/>
在https://console.cloud.tencent.com/cam/capi 里面找到访问密钥->API密钥管理->新建密钥。拿到SecretId和SecretKey
<br/>
在https://console.cloud.tencent.com/aiface 找到人员库管理,新建人员库。名称随意。人员库ID尽量不要带中文,算法模型选择3.0。记住人员库ID

<br/><br/>
将项目中src\main\java\fun\china1\service\FaceService.java文件中的三个常量(ID,KEY,GROUPID)分别替换为在腾讯云拿到的SecretId、SecretKey、人员库的ID。
<br/><br/>
启动项目
<br/>
访问loaclhost:8080
<br/>
在欢迎页输入数据库的配置信息
<br/><br/>
录入超级管理员信息
<br/><br/>
完成配置,进入导航页。
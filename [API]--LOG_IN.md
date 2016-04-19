### 说明：
    必须使用登录API创建Session才能进行其他API的调用。
    登陆的流程图如下图所示：
![](http://a2.qpic.cn/psb?/V14D2Gbd1ik5kf/bf.BTxb5JZKDerwhRXOvUnY0ObgEwa*dbV7AjrL1hwQ!/b/dPoAAAAAAAAA&bo=AQKPAQAAAAADAKg!&rf=viewer_4&t=5)

### 输入参数XML格式
    <parameters>
	    <username> Tom.Zhang@163.com </username>
	    <password> #$sd32@%^ </password>
	    <language> ZH </language>
    </parameters>

### 返回值编码及XML格式
    * 0:   登陆成功
    <result code="0">
	    <session-id> ERTTXD45S3DT5S4DG </session-id>
    </result>

    * 100：    用户名和密码校验失败

    * 200：    用户已经创建的Session数量达到上限
    <result code="200">
	    <session-upper-limit> 10 </session-upper-limit>
    </result>
 

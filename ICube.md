## 说明：
本接口是所有Cube的接口，其中定义了一个Cube必须有的字段

## 包：
com.viridisio.cp4cloud.core.cube

## 继承于：
无

## 属性：
### GUID
    公有    [string]    读/写    云端物件唯一标识
### Type
    公有    [CubeType]    读/写    Cube的类型
### Description    string    读/写    Cube的描述
    公有    [string]    读/写    Cube的描述
### Owner
    公有    [User]    读/写    Cube的创建者
### Status
    公有    [CubeStatus]    读/写    Cube的状态
### PublishedDate
    公有    [Date]    读/写    Cube的发布时间   
### TerminatedDate
    公有    [Date]    读/写    Cube的终止时间
### IsDynamic
    公有    [boolean]    读/写    Cube是否会在发布后继续更新  
### LastModifidDate
    公有    [Date]    读/写    Cube的终止时间
### Size
    公有    [int]    读/写    Cube内容的估计占用的字节数

## 方法：
### Create
    公有/静态    根据参数中的xml内容以及Cube的类型构建Cube对象，并保存Cube的内容在数据库中
    输入参数：    contentXml    [Xml]    构建Cube需要的内容，由实现ICube接口的类来决定格式
    输出参数：    [ICube]    构建好的对象

### Delete
    公有    将当前ICube对象所对应的Cube内容从数据库中删除
    输入参数：    无
    输出参数：    无

### GetHeader
    公有    返回当前实现ICube的对象的头信息
    输入参数：    无
    输出参数：    [Xml]    Cube的头信息

### Publish
    公有    将当前Cube的状态转换成 CubeStatusPublished
    输入参数：    无
    输出参数：    无

### Terminate
    公有    将当前Cube的状态转换成 CubeStatus.Terminated
    输入参数：    无
    输出参数：    无

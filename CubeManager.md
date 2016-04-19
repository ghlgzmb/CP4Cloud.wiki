## 说明：
本类用于为当前登陆用户的会话构建Cube对象，每一个会话都根据登陆用户的权限构建本次对话的CubeManager对象

## 包：
Com.Viridisio.Cp4cloud.Core.Cube

## 继承于：
无

## 属性：
### cubeTypes
    私有    [IList<CubeType>]    当前会话允许创建的Cube的类型


## 方法：
### GetInstance
    公有/静态/同步    根据当前会话的用户来构建对象，本类因此没有构造函数
    输入参数：    user    [User]    根据用户的权限来构建对象
    输出参数：    [CubeManager]    构建好的对象

### CreateCube
    公有    创建一个Cube
    输入参数：    contentXml    [Xml]    构建Cube使用的xml，格式由Cube类型决定
                 type    [CubeType]    要构建的Cube的类型
    输出参数：    [ICube]    构建好的Cube

### GetCube
    公有    获取一个已经存在的Cube
    输入参数：    cubeId    [string]    待获取Cube的GUID
    输出参数：    [ICube]    构建好的Cube

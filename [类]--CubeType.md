## 说明：
本接口是所有Cube的接口，其中定义了一个Cube必须有的字段

## 包：
Com.Viridisio.Cp4cloud.Core.Cube

## 继承于：
无

## 属性：
### cubeTypes
    私有/静态    [IList<CubeType>]    读/写    已经创建了的CubeType对象的列表，为了实现CubeType的单例模式
### GUID
    公有    [string]    只读    云端物件唯一标识
### TypeName
    公有    [string]    只读    Cube的类型
### ClassName
    公有    [string]    只读    Cube类型对应的类的全称

## 方法：
### 构造函数
    公有    
    输入参数：    id    [string]
                 name    [string]
                 className    [string]
    输出参数：    无

### GetCubeType
    公有/静态/同步    根据GUID去数据库中找到类型的名称和类全称，然后调用构造函数来构造，如果对象已经存在就直接返回
    输入参数：    typeId    [string]    Cube类型对应的GUID
    输出参数：    [CubeType]    构建好的对象


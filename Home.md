## 系统的总体架构图
![CP4 on Cloud 总体结构图](http://a3.qpic.cn/psb?/V14D2Gbd1ik5kf/ta4l02YVr4SEhPSBB9tIAmCoNPVjGjnsznpLOeatOYw!/b/dKQAAAAAAAAA&bo=XAJtAVwCbQEDACU!&rf=viewer_4&t=5)

* CP4云端系统包含两个部分：
  * 云端部分，使用C#开发
  * 驻留在其他系统里面的API 包，API包根据驻留程式的语言需要开发多种
* 云端和API包之间使用xml联系（httpservice）


## 系统主要物件关系图
![主要组件关系图](http://a1.qpic.cn/psb?/V14D2Gbd1ik5kf/BAzVZBrSaEpadPW6Exnci3d70WysXFNw3srqaoB5IK4!/b/dAIBAAAAAAAA&bo=KgLLAQAAAAADAMc!&rf=viewer_4&t=5)

* 黄色的部分是Master Data，是四种主要数据的类型（虚线模块基于四种基本类型后的衍生类型）
* 蓝色的部分是用户使用过程中创建的Transaction data

## 类库设计
[云端核心类和接口目录](https://github.com/ghlgzmb/CP4Cloud/wiki/%E4%BA%91%E7%AB%AF%E6%A0%B8%E5%BF%83%E7%B1%BB%E5%92%8C%E6%8E%A5%E5%8F%A3%E7%9A%84%E7%9B%AE%E5%BD%95)
## 数据库设计
[云端核心数据库表目录](https://github.com/ghlgzmb/CP4Cloud/wiki/%E4%BA%91%E7%AB%AF%E6%95%B0%E6%8D%AE%E5%BA%93%E7%9B%AE%E5%BD%95)
## API设计 
[云端基础API目录](https://github.com/ghlgzmb/CP4Cloud/wiki/%E4%BA%91%E7%AB%AFAPI%E7%9B%AE%E5%BD%95)
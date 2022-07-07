


- 客户服务接口地址: [http://ntgcrm4appqa01:8100/swagger-ui/index.html](http://ntgcrm4appqa01:8100/swagger-ui/index.html)
- 调用会员服务请使用`apiclient sdk`(`apiclient-2.0.28-SNAPSHOT`)
- 客户相关错误码信息：[接口响应的返回值说明和返回码表](https://gitlab.ap.acxiom.net/newcrm/crm4app/wikis/p001)

## 数据结构介绍

1. 客户和会员：客户(bcustomer)，会员(bmember)，渠道(bsocial)
2. 开卡和入会：`bsocial.scl_binded_flag=1` 表示单渠道开卡，且全渠道入会(bmember有记录)；如果全渠道入会，那么必定至少有一个渠道开卡成功。
3. 绑定：绑定是指为某个全渠道客户增加一条渠道记录了表示绑定

#### Customer (全渠道客户表）






![image](https://user-images.githubusercontent.com/610316/176590889-144707b3-5bcf-4df7-b6c9-530d532522c9.png)







- 客户服务接口地址: [http://ntgcrm4appqa01:8100/swagger-ui/index.html](http://ntgcrm4appqa01:8100/swagger-ui/index.html)
- 调用会员服务请使用`apiclient sdk`(`apiclient-2.0.28-SNAPSHOT`)
- 客户相关错误码信息：[接口响应的返回值说明和返回码表](https://gitlab.ap.acxiom.net/newcrm/crm4app/wikis/p001)

## 数据结构介绍

1. 渠道/平台：渠道指店铺，如：欧莱雅天猫旗舰店；平台指：天猫/JD等
2. 客户和会员：客户(bcustomer)，会员(bmember)，渠道客户(bsocial)
3. 开卡和入会：`bsocial.scl_binded_flag=1` 表示单渠道开卡，且全渠道入会(bmember有记录)；如果全渠道入会，那么必定至少有一个渠道开卡成功。
4. 绑定：绑定是指为某个全渠道客户增加一条渠道记录了表示绑定

#### bcustomer (全渠道客户表）

只记录全渠道客户信息+明文手机号
- cst_id (全渠道客户ID)
- cst_mobile (全渠道客户明文手机号）
- cst_deleted_flag (是否逻辑删除，会员合并时会触发全渠道客户的逻辑删除）


#### bmember (全渠道会员表）

记录会员信息和入会时间，一个全渠道客户ID唯一对应一个会员ID

- mbr_id (会员ID)
- mbr_cst_id (全渠道客户ID）
- mbr_ctt_start_date (入会时间）
- mbr_deleted_flag (退会或会员合并时，触发会员的逻辑删除）

积分/等级不存储在CRM，存储在Loyalty

#### bsocial (渠道客户表）

记录渠道客户信息+明文密文手机号+开卡信息
- scl_id （渠道客户ID)
- scl_cst_id (全渠道客户ID，会员合并时，更新为被合并客户的cst_id)
- scl_code （渠道客户唯一标识，如: ouid）
- scl_channel_code (跨渠道平台唯一标识，如: omid）
- scl_bind_mobile (客户明文手机号）
- scl_mix_bind_mobile (客户密文手机号）
- scl_binded_flag (客户开卡标识，0：未开卡，1：开卡）
- scl_binded_dt （客户最近开卡时间）

#### rsocialchannel 渠道表（对应店铺）

- sch_id （渠道ID）
- sch_brd_id （品牌ID）
- sch_chl_id （渠道分类ID，如：线上/线下，渠道分类(rchannel)支持多级结构，可根据品牌需求定义）
- sch_code（渠道编码）
- sch_name（渠道名称）
- sch_platform_code（平台编码(小写): tmall, jd, douyin, wechat, vip, youzan）
- sch_mixmobile_key（渠道密文手机号加密密钥）
- sch_mixmobile_rule_class（渠道密文手机号加密规则类）


#### 业务定义与OpenAPI，内部接口 和 数据表字段之间的映射关系

| 业务定义 | OpenAPI接口字段 | 内部接口字段 | 数据表字段 |
| --- | --- | --- | --- |
| 品牌ID | brand_id | brd_id | bbrand.brd_id |
| 渠道ID | channel_id | sch_id | bsocialchannel.sch_id |
| 客户ID | omni_customer_id | cst_id | customer.cst_id |
| 会员ID | member_id | mbr_id | bmember.mbr_id |
| 渠道客户ID | customer_id | scl_id | bsocial.scl_id |
| 渠道客户唯一标识 | customer_code/channel_code | scl_code | bsocial.scl_code |
| 跨渠道平台唯一标识 | platform_code | scl_channel_code | bsocial.scl_channel_code |
| 是否同意个人隐私条款 | consent_flag | scl_consent_flag | bsocial.scl_csl_flag |
| 隐私条款版本号 | consent_version | consent_version | bsocial.scl_key04 |
| 保留字段01 | reserve_key_one | reserve_key_one | bsocial.scl_key05 |
| 保留字段02 | reserve_key_two | reserve_key_two | bsocial.scl_key06 |
| 保留字段03 | reserve_key_three | reserve_key_three | bsocial.scl_key07 |
| 保留字段04 | reserve_key_four | reserve_key_four | bsocial.scl_key08 |
| 保留字段05 | reserve_key_five | reserve_key_five | bsocial.scl_key09 |

#### 客户(bcustomer)/渠道客户(bsocial)表的使用说明

| 对接平台 | 渠道唯一标识(openapi.customer_code/bsocial.scl_code) | 跨渠道平台唯一标识(openapi.channel_code/bsocial.scl_channel_code) |
| --- | --- | --- |
| tmall | ouid | omid |
| wechat | openid | unionid |
| youzan | yz_open_id | / |
| jd | jd_pin | / |
| douyin | dy_open_id | / |
| yintai | yt_open_id | / |
| pos | mobile | / |
| 线下导入 | mobile (没有手机号就是不留资数据)  | / |

- 天猫平台
  - 渠道客户唯一标识(customer_code)：ouid
  - 跨渠道平台唯一标识(platform_code)：omid

- 微信平台
  - 渠道客户唯一标识(customer_code)：openid
  - 跨渠道平台唯一标识(platform_code)：unionid




## 会员查询流程示意图

![image](https://user-images.githubusercontent.com/610316/180134856-dfbbbfdc-9bbb-418f-b83f-484ee5e62f18.png)




## 手机号碰撞策略

- **明文手机号**查询全渠道会员时，系统会遍历当前支持的平台，根据平台的加密规则将明文手机号加密为对应平台的密文手机号进行碰撞。同时，优先碰撞当前查询渠道的密文手机号，如果匹配到一个全渠道客户ID，就返回成功。

- **密文手机号**查询全渠道会员时，系统会遍历同一平台下加密密钥相同的渠道的密文手机号进行碰撞。同时，优先碰撞当前查询渠道的密文手机号，如果匹配到一个全渠道客户ID，就返回成功。


## FAQ

#### 1. 注册接口中的customer_code/scl_code(渠道客户唯一标识)和ouid是同一条数据吗？

是的。对于天猫渠道，customer_code/scl_code传ouid值，ouid字段也传ouid值，两个字段都要传。同理，platform_code/scl_channel_code传omid值，omid字段也传omid值。

#### 2. 复杂会员合并场景，能否提供一个示例？

- step1: 客户A，在天猫旗舰店发生交易，获得全渠道客户ID(c1)，渠道客户ID(s1)
- step2: 客户A，在天猫美发店发生交易，获得全渠道客户ID(c2)，渠道客户ID(s2)
- step3: 客户A，在天猫旗舰店开卡，走会员查询流程，获得s1和c1，调用注册（绑定）接口，获得会员ID(m1)
- step4: 客户A，在天猫美发店开卡:
  - 如果客户使用相同手机号开卡，走会员查询流程获得c1和s2,c2，调用注册（绑定）接口，发起会员合并后: c2删除，s2-mfd关联到c1
  - 如果客户使用不同手机号开卡，走会员查询流程通过omid判断仍然能够获得c1和s2，调用注册（绑定）接口，发起会员合并后: c2删除，s2-mfd关联到c1
- step5：客户A，在微信渠道使用明文手机号注册绑定(如果使用了美发店的手机号）
  - 走会员查询流程获得c1，调用注册（绑定）接口，获得渠道客户ID（s3），明文手机号更新到c1上






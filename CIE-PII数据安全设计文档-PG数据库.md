
## CIE PG数据库涉及的加密方式介绍
SHA1: 是一种MD5加密方式，不可逆，加密后的数据不属于PII
AES256: 是一种对称加密方式，可通过密钥解密，PII数据采用这种方式加密

## CIE PII相关的数据结构
![image](https://user-images.githubusercontent.com/610316/189312582-985738f0-2116-46ef-b9fa-1f7732128601.png)



## CIE PII改造

### 改造规则
| 规则编码 | 规则描述 |
| --- | --- |
| PII_SOCIAL_RULE_1 | 原字段SHA1加密(不可逆)，加密字段(AES256)保存在xsocial表中(字段名映射规则: bsocial.scl_xxx => xsocial.xsc_xxx，如bsocial.scl_code => xsocial.xsc_code) |
| PII_SOCIAL_RULE_2 | 原字段留空，加密字段(AES)保存在xsocial表中 |
| PII_CUSTOMER_RULE_1 | 原字段SHA1加密(不可逆)，加密字段(AES256)保存在xcustomer表中(字段名映射规则: bcustomer.cst_xxx => xcustomer.xcs_xxx，如bcustomer.cst_mobile => xcustomer.xcs_mobile) |
| PII_CUSTOMER_RULE_2 | 原字段留空，加密字段(AES256)保存在xcustomer表中 |



### bsocial表改造
| 字段 | 描述 | 调整方式 |
| --- | --- | --- |
| scl_code | 渠道唯一标识 | PII_SOCIAL_RULE_1 |
| scl_channel_code | 平台唯一标识 | PII_SOCIAL_RULE_1 |
| scl_nick_name | 昵称 | PII_SOCIAL_RULE_2 |
| scl_bind_mobile | 手机号 | PII_SOCIAL_RULE_1 |
| scl_first_name | 名字 | PII_SOCIAL_RULE_2 |
| scl_last_name | 姓氏 | PII_SOCIAL_RULE_2 |
| scl_full_name | 全名 | PII_SOCIAL_RULE_2 |
| scl_gnd_id | 性别ID | PII_SOCIAL_RULE_2 |
| scl_avatar | 头像 | PII_SOCIAL_RULE_2 |
| scl_omid | 阿里平台ID | PII_SOCIAL_RULE_2 |
| scl_ouid | 阿里唯一标识 | PII_SOCIAL_RULE_2 |
| scl_openid | openid | PII_SOCIAL_RULE_2 |
| scl_unionid | unionid | PII_SOCIAL_RULE_2 |
| scl_address | 详细地址 | PII_SOCIAL_RULE_2 |
| scl_email | 邮箱 | PII_SOCIAL_RULE_2 |
| scl_birth_year | 生日年 | PII_SOCIAL_RULE_2 |
| scl_birth_month | 生日月 | PII_SOCIAL_RULE_2 |
| scl_birth_day | 生日天 | PII_SOCIAL_RULE_2 |
| scl_company | 公司 | PII_SOCIAL_RULE_2 |
| scl_membershipnum | 会员卡号 | PII_SOCIAL_RULE_2 |

### bcustomer表改造
| 字段 | 描述 | 调整方式 |
| --- | --- | --- |
| cst_nick_name | 昵称 | PII_SOCIAL_RULE_2 |
| cst_mobile | 手机号 | PII_SOCIAL_RULE_1 |
| cst_first_name | 名字 | PII_SOCIAL_RULE_2 |
| cst_last_name | 姓氏 | PII_SOCIAL_RULE_2 |
| cst_full_name | 全名 | PII_SOCIAL_RULE_2 |
| cst_gnd_id | 性别ID | PII_SOCIAL_RULE_2 |
| cst_address | 详细地址 | PII_SOCIAL_RULE_2 |
| cst_email | 邮箱 | PII_SOCIAL_RULE_2 |
| cst_birth_year | 生日年 | PII_SOCIAL_RULE_2 |
| cst_birth_month | 生日月 | PII_SOCIAL_RULE_2 |
| cst_birth_day | 生日天 | PII_SOCIAL_RULE_2 |
| cst_company | 公司 | PII_SOCIAL_RULE_2 |
| cst_membershipnum | 会员卡号 | PII_SOCIAL_RULE_2 |

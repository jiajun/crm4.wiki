# CRM 4.0 交易模块设计文档

## 更新记录
> * 2022-06-13: 添加 bcounter 柜台表, badvisor 营业员表相关信息，对request_id补充说明，订单数据流图微调，文档格式微调。
> * 2022-06-14: 更新 business-openapi-purchase 业务流程图，添加调用忠诚度引擎，及相关说明，添加客户表的使用说明，添加字段描述。

## 数据结构

### 涉及表
> * new_crm.bpurchase 订单/退单主表
> * new_crm.lpursku 订单退单明细表
> * new_crm.bpayment 支付记录表
> * new_crm.bsku SKU记录表
> * new_crm.bpromotion 订单优惠记录表
> * new_crm.bcustomer 全渠道客户表
> * new_crm.bsocial 渠道客户表
> * new_crm.rsocialchannel 渠道表
> * new_crm.bcounter 柜台表
> * new_crm.badvisor 销售员表
> * crm4_nonmember.bpurchase_nonmember 不留资客户订单表
> * crm4_nonmember.lpursku_nonmember 不留资客户订单明细表
> * crm4_nonmember.bpromotion_nonmember 不留资客户订单优惠记录表
> * `crm4_log.log_order` 正单日志表
> * `crm4_log.log_refund` 退单日志表

### 字段描述
[数据库文档字段关系描述](https://gitlab.ap.acxiom.net/newcrm/crm4app/tree/master/database/dm)，见日期最新的对应数据库的html文件

### 订单表简介

#### 订单表: bpurchase
> * pur_id: 订单号
> * pur_order_pay_dt: 付款时间
> * pur_amount: 整单实付金额 （包含优惠的购买后总金额，正单正值，退单负值）
> * pur_total_amount：整单应付金额 （正单正值，退单负值）
> * pur_discount_amount：整单优惠金额 （正单正值，退单为空）

#### 订单明细表: lpursku
> * lpk_pur_id: 订单号
> * lpk_sku_id: SKU编号
> * lpk_return_flag: 0正值，1负值。对于正单,0表示购买,1表示优惠；对于退单，0表示退款金额，1表示优惠抵扣金额
> * lpk_qty: 商品数量
> * lpk_amount: 当件商品应付总金额, 正单/退单都是正值， 优惠券也是正值
> * lpk_pay_amount: 当件商品实付总金额, 正单/退单都是正值， 优惠券金额为0

#### 正单示例（来自Prism生产环境）

bpurchase
| pur_id | pur_amount |
| --- | --- |
| 131092974 | 189 |


lpursku
| lpk_pur_id | lpk_return_flag | lpk_unit_price | lpk_qty | lpk_amount | lpk_discount_amount | lpk_pay_amount |
| --- | --- | --- | --- | --- | --- | --- |
| 131092974 | 0 | 129 | 2 | 258 | 151.07 | 106.93 |
| 131092974 | 0 | 99 | 2 | 198 | 115.93 | 82.07 |
| 131092974 | 1 | 267 | 1 | 267 | 0 | 0 |


计算公式
```sql
单笔金额 (lpk_return_flag表示退单或优惠)
－－－－－－－－－－－－－－－－－
lpursku.lpk_amount = lpursku.lpk_unit_price * lpursku.lpk_qty 
258 = 129 * 2 (lpk_return_flag=0) 
198 = 99 * 2 (lpk_return_flag=0)
267 = 267 * 1 (lpk_return_flag=1) 优惠

整单实付金额
－－－－－－－－－－－－
-- 任何情况下同一笔订单的订单明细实付金额之和，应当等于订单实付金额
bpurchase.pur_amount = sum(lpursku.lpk_pay_amount)
106.93 + 82.07 = 189


bpurchase.pur_amount = when lpk_return_flag=0 sum(lpursku.lpk_amount) - when lpk_return_flag=1 sum(lpursku.lpk_amount)  - sum(lpursku.lpk_discount_amount)
258 + 198 - 267 = 189
```
(UnitTest Required)

#### 退单示例（来自Prism生产环境）

bpurchase
第二条记录为退单，第一条记录为退单对应的正单
| pur_id | pur_code | pur_return_code | pur_cst_id | pur_amount |
| --- | --- | --- | --- | --- |
| 190948497 | TMALLMAKEUP1463562687445945179 | NULL | 133405470 | 218 |
| 190967283 | TMALLMAKEUP1463562687445945179-230 | TMALLMAKEUP1463562687445945179 | 133405470 | -218 |


lpursku
| lpk_pur_id | lpk_return_flag | lpk_unit_price | lpk_qty | lpk_amount | lpk_discount_amount | lpk_pay_amount |
| --- | --- | --- | --- | --- | --- | --- |
| 190948497 | 1 | NULL | 0 | 72 | 0 | 72 |
| 190948497 | 0 | NULL | 1 | 145 | 0 | 145 |
| 190948497 | 0 | NULL | 1 | 145 | 0 | 145 |
| 190967283 | 0 | NULL | 0 | 72 | 0 | 72 |
| 190967283 | 1 | NULL | 1 | 145 | 0 | 145 |
| 190967283 | 1 | NULL | 1 | 145 | 0 | 145 |


计算公式
```sql
bpurchase.pur_amount = when lpk_return_flag=0 sum(lpk_amount) - when lpk_return_flag=1 sum(lpk_amount)

218 = (145+145) - 72
-218 = 72 - 145 - 145
```

(UnitTest Required)

### 订单表重要字段解析

#### bpurchase 订单表


#### `pur_code`和 ` pur_order_number`

作为交易中台系统，存储了各外部系统导入的订单数据，原渠道的原始订单编号保存在`pur_code`中，CRM4 也会为每条订单记录生成一个本系统的订单编号，保存在`pur_order_number`中，使用`PurchaseUtil.generateOrderNo()`方法生成内部订单号

#### `pur_return_code`

退单需要关联原订单的订单号，此字段保存原订单记录的`pur_code`中的值。

#### `pur_order_received_dt`

退单的`refundInfo.successTime`保存在`bpurchase.pur_order_received_dt`。


#### `pur_amount`

正单为正值，退单转换为负值

#### `pii`信息加密
需要加密存储的字段包括：
> * pur_account
> * pur_receiver_name
> * pur_receiver_phone
> * pur_receiver_mobile
> * pur_receiver_address

从兼容性考虑，注意解密时如果解密失败则原值输出。

(UnitTest Required)

### `lpursku` 订单明细表

*订单明细表中不论正单退单，金额字段都是正值。*

#### `lpk_sub_code`

为原渠道的子订单编号，对应`purchaseDetail.subCode`如果没有则不存。

#### `lpk_sub_order_number`

为CRM4生成的子订单编号，当创建一条新纪录时，赋值为: `bpurchase.pur_order_number + "-" + orderDetailList.indexId`

#### `lpk_return_flag`

金额是正值时为"0"，金额是负值时为"1"


### `bpayment` 支付表

只有正单可以有对应的`bpayment`记录，退单没有`bpayment`记录

 (UnitTest Required)
 
### 订单/退单的类型，状态和交易方式

系统可用的订单类型，订单状态，交易方式记录在[数据字典](https://gitlab.ap.acxiom.net/newcrm/crm4app/blob/master/database/init_data/bdictitem.xlsx)中，方式如下：

##### 订单/退单的类型

* 订单/退单类型: 校验参数传入的`purchaseInfo/refundInfo.purchaseType`。 订单：如果不在系统可用的订单类型中，强制设置为"NORMAL"; 退单: 如果不在系统可用的退单类型中，设置为`NULL`

* 原订单/退单类型: 原渠道的订单/退单类型通过`purchaseInfo/refundInfo.purchaseOriginType`传入，直接保存到`bpurchase.pur_origin_type`中。


##### 订单/退单的状态 

* 订单状态: 订单在不同阶段，状态会发生变化，但是当订单状态为终态(`TRADE_SUCCESS`)时，订单不允许再更新（状态）。
* 退单状态: 退单在不同阶段，状态会发生变化，但是当退单状态为终态(`REFUND_SUCCESS`)时，退单不允许再更新（状态）。

保存订单时，校验参数传入的`purchaseInfo/refundInfo.status`，如果不在系统可用的订单状态中，设置为`NULL`，并在`bpurchase.pur_remark`中附加参数传入的订单状态值。

如果参数中未传入version，那么更新订单时，将原有version字段值+1。

不同订单状态时，更新数据的需求如下：
> * `WAIT_BUYER_PAY`时：创建订单
> * `WAIT_CONFIRM`时：更新订单状态，相关时间
> * `WAIT_SELLER_SEND_GOODS`时：更新状态，支付信息
> * `WAIT_BUYER_CONFIRM_GOODS`时：更新订单状态，相关时间
> * `TRADE_SUCCESS`时：更新状态，订单完成时间
> * `TRADE_CLOSE`时：更新状态，关闭原因

不同退单状态时，更新数据的需求如下：
> * `REFUND_WAIT_RECEIVED`时：创建退单
> * `REFUND_RECEIVED`时：更新退单状态，相关时间
> * `REFUND_SELLER_REFUSE`时：更新订单状态，相关时间
> * `REFUND_SUCCESS`时：更新订单状态，退单完成时间
> * `REFUND_CLOSE`时：更新订单状态，相关时间


(UnitTest Required)

##### 交易方式

保存支付信息时，校验参数传入的`paymentInfo.payType`，如果不在系统可用的订单状态中，设置为`NULL`，并在`bpayment.pyt_remark`中附加参数传入的支付方式值; 原支付方式通过`paymentInfo.payOriginType`传入, 直接保存到`bpayment.pyt_origin_type`中。


### 订单优惠表介绍 
`bpromotion`表记录每个订单的优惠信息，随着订单创建/更新时插入/更新订单优惠记录。

(UnitTest Required)

### 柜台表 bcounter

`bcounter`表记录订单相关的柜台信息，如果是线下订单会有柜台编码，订单记录中携带的柜台编码需要转换为`bcounter.cnt_id`并正确插入`bcounter`表中。

(UnitTest Required)

### 营业员表 badvisor

`badvisor`表记录订单相关的营业员信息，如果是线下订单会有营业员编码，订单记录中携带的营业员编码需要转换为`badvisor.adv_id`并正确插入`badvisor`表中。

(UnitTest Required)

### 不留资客户订单表(crm4_nonmember)

当渠道导入的订单的客户唯一标识为0时，表示创建一条不留资客户的订单，此时订单记录插入crm4_nonmember库中，`pur_cst_id`设置为0

(UnitTest Required)

### 正单退单日志表(crm4_log)

在订单业务服务接收到订单消息时，需要将原始消息插入订单日志表，推荐的插入方式:
```java
OrderLog orderLog = createOrderLog(purchaseMessage);
try {   
  // 处理订单业务逻辑
}} catch (Exception e) {    
  orderLog.setSuccess(false);    
  orderLog.setError(e.getMessage());    
  e.printStackTrace();    
  throw e;
} finally {    
  try {       
    insertOrderLog(orderLog);    
  } catch (Exception e) {        
    throw e;    
  }
}
```
(UnitTest Required)


## 客户(bcustomer)/渠道客户(bsocial)表的使用说明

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

## 数据流和模块

![image](https://user-images.githubusercontent.com/610316/173308042-88f4a053-1b34-4923-8a84-4886eff7d79b.png)




### 项目划分建议:

* [crm4app-business-purchase](https://gitlab.ap.acxiom.net/newcrm/crm4app-business-purchase)项目可分为如下子模块：
  * business-openapi-purchase
  * business-tmall-purchase
* [crm4app-purchase](https://gitlab.ap.acxiom.net/newcrm/crm4app-purchase)项目可分为如下子模块：
  * purchase-server
  * nonmember-purchase-server

### OpenAPI 订单/退单接口（openapi-purchase)

#### 接口定义
见 openapi-purchase 项目，[在线文档](https://ciedoc.acxiom.com.cn)由项目中的接口定义生成。

- openapi-purchase 模块，OrderCO.orderDetails.refundStatus: 子订单退款状态: 0-没有退款, 1-退款，该字段允许在正单明细中包含部分退款的明细；在这种场景下，发生退款的商品会有两条明细，一条refundStatus==0，另一条refundStatus==1。

#### 业务逻辑
1. 启用输入输出日志切面工具LogUtil
2. 校验require=true的必填字段
3. 把数据发送到消息队列，topic: crm4_openapi_order_topic，数据格式：
    ```json
    {"request_id": "xxx","order": "Object of OrderCO"}
    ```
    request_id由openapi-gateway网关带入HTTP header中，见[接口验签说明](https://ciedoc.acxiom.com.cn/%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97/%E6%8E%A5%E5%8F%A3%E9%AA%8C%E7%AD%BE%E8%AF%B4%E6%98%8E.html)。如果没有收到request_id, 不要抛出异常，可以自己创建一个，格式例如(前缀+[brandId]+[channelId]+unixtimstamp+6位随机数)，前缀格式，例如（正单: OAO，退单：OAR）。
4. 捕获异常并使用ExceptionUtil打印堆栈错误到日志

### business-openapi-purchase

业务流程图

![1656562534972](https://user-images.githubusercontent.com/610316/176591524-1784f398-0d48-48f9-bf29-16c68ee95491.png)


会员注册流程见：[CRM 4.0 会员查询流程图](https://github.com/jiajun/crm4/wiki/CRM-4.0-%E4%BC%9A%E5%91%98%E6%A8%A1%E5%9D%97%E8%AE%BE%E8%AE%A1%E6%A6%82%E8%BF%B0)




处理业务流程时，需要调用到会员服务和忠诚度引擎：

* [会员服务接口文档](http://ntgcrm4appqa01:8100/swagger-ui/index.html?configUrl=/api/swagger-config)
* [忠诚度引擎接口文档](http://ntgcrm4appqa01:8101/swagger-ui/index.html)





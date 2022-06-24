# CRM 4.0 Event事件模块设计文档


## 更新记录
> * 2022-06-17: init 

## 数据结构

### 涉及表
> * new_crm_config.event_type 事件类型表
> * new_crm_config.event_consumer 事件订阅者表
> * new_crm_config.event_rule 事件规则表
> * new_crm_config.event_group 事件分组表
> * crm4_log.log_event 事件日志表

### 字段描述
[数据库文档字段关系描述](https://gitlab.ap.acxiom.net/newcrm/crm4app/tree/master/database/dm)


### 事件表简介

#### 事件类型表: event_type

[https://gitlab.ap.acxiom.net/newcrm/crm4app/blob/master/database/init_data/event_type.xlsx](https://gitlab.ap.acxiom.net/newcrm/crm4app/blob/master/database/init_data/event_type.xlsx)

#### 事件分组表: event_group
事件分组表中的一条记录对应**互动营销**中的一个活动，一个事件分组可以关联多个事件规则(event_rule)

#### 事件规则表（待更新完善）
事件规则支持：积分（静态/动态），成长值，优惠券，券礼包，短信，微信消息）
```json
{
    // 表示所有渠道
    "all": {
        // 积分
        "points": [
            {
                // static-静态积分（待完善）
                "type": "static",
                "value": 2,
                "rule_id": xx
            }
        ],
        // 成长值
        "growth": [
            {
                // 描述同积分（待完善）
                "type": "static",
                "value": 2,
                "rule_id": 1
            }
        ],
        // 优惠券
        "coupon": [
            {
                "coupon_id": 1,
                // 发放次数限制
                "limit": 1,
                // 发放频率限制
                "frequency": "once"/"daily"/"weekly"/"x-days"/"monthly"/"yearly"
            }
        ],
        // 券礼包
        "group_coupon": [
            {
                "group_coupon_id": 1,
                // 发放次数限制
                "limit": 1,
                // 发放频率限制
                "frequency": "once"/"daily"/"weekly"/"x-days"/"monthly"/"yearly"
            }
        ],
        "sms_template": [
            {
                "sms_template_id": 1,
                "limit": 1,
                // 发放频率限制
                "frequency": "once"/"daily"/"weekly"/"x-days"/"monthly"/"yearly" 
            }
        ],
      "wx_template": [
            {
              "wx_template_id": 1,
                "limit": 1,
                // 发放频率限制
                "frequency": "once"/"daily"/"weekly"/"x-days"/"monthly"/"yearly" 
            }
      ]
    },
    // 渠道编号
    "1": {
        // 规则同上
       ......
    },
    // 渠道编号
    "2": {
        // 规则同上
       ......
    },
}
```

对于积分翻倍，大致流程如下：
1. Loyalty定义了基础交易积分规则[交易满xx加xx分]。而事件引擎调用loyalty标准交易加积分接口，由loyalty调整交易积分。
2. loyalty积分调整完成后，发送积分调整事件给事件引擎（包含整单积分调整数据和明细积分调整数据）。
3. 事件引擎检查活动规则发现有多倍积分的配置，如果对应数据满足相关配置，则调用loyalty积分调整接口加积分，传入参数包括：积分类型为：活动-积分翻倍，调整值为N分。


#### 事件模块交互数据流示意图
![image](https://user-images.githubusercontent.com/610316/175460375-7ff7bb8c-f362-4806-aec1-8652e283c846.png)




### 项目划分建议:

* [crm4app-event](https://gitlab.ap.acxiom.net/newcrm/crm4app-event)项目可分为如下子模块：
  * event-server 消息订阅服务
  * loyalty-event（积分，成长值）
  * coupon-event (券和券包）
  * message-event（短信和模板消息）


### 消息订阅服务记录日志表(crm4_log.log_event)

消息订阅服务按照消费者的顺序调用消费者接口，推荐的日志插入方式如下:
```java
EventLog eventLog = createEventLog(eventMessage);
// 处理消费者1 (封装为函数）
try {   
  // process consumer 1
}} catch (Exception e) {    
  eventLog.setSuccess(false, 1);    
  eventLog.setError(e.getMessage(), 1);    
  e.printStackTrace();    
}     
// 处理消费者2 (封装为函数）
try {   
  // process consumer 2
}} catch (Exception e) {    
  eventLog.setSuccess(false, 2);    
  eventLog.setError(e.getMessage(), 2);    
  e.printStackTrace();    

}  
// 插入日志
try {       
insertEventLog(eventLog);    
} catch (Exception e) {        
throw e;    
}

```
(UnitTest Required)


处理业务流程时，需要调用到忠诚度引擎：
* [忠诚度引擎接口文档](http://ntgcrm4appqa01:8101/swagger-ui/index.html)
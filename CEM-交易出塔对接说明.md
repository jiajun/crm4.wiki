## 接口参数基本规则

[https://open.taobao.com/api.htm?spm=a219a.7386797.0.0.149e669aJTi8OD&source=search&docId=61809&docType=2](https://open.taobao.com/api.htm?spm=a219a.7386797.0.0.149e669aJTi8OD&source=search&docId=61809&docType=2)

调用方法见文档中的Java示例

## 安装TOP(淘宝) SDK

1. 下载附件中的SDK文件

[taobao-sdk-java-auto_1653906453993-20220530-source.jar](/uploads/b4b18c90af6321e47d15e4d7c60b741f/taobao-sdk-java-auto_1653906453993-20220530-source.jar)[taobao-sdk-java-auto_1653906453993-20220530.jar](/uploads/de43affebe250619dd3b114faccddb41/taobao-sdk-java-auto_1653906453993-20220530.jar)

2. 安装到本地mvn仓库
```shell
// 进入 taobao-sdk-java-auto_1644397972802-20220209.jar 所在目录
$cd C:\Workspace\Projects\sdk
$mvn install:install-file -Dfile=taobao-sdk-java-auto_1653906453993-20220530.jar  -DgroupId=com.taobao -DartifactId=sdk -Dversion=1.2  -Dpackaging=jar
```

3. 项目中添加依赖

```xml
        <dependency>
            <groupId>com.taobao</groupId>
            <artifactId>sdk</artifactId>
            <version>1.2</version>
            <scope>compile</scope>
        </dependency>
```

## 接口参数解释

### outer_id

CEM通过`outer_id`字段传入`ouid`，数据采用AES256加密（加密解密方法见codingsample 中的 com.acxiom.crm4.api.sampleprovider.infrastructure.util.AES256 类)，密钥为商户授权后，CEM为商户分配的app_secret。


### 奇门和简版交易参数差异(其余字段均一致)
     1. buyer_open_uid , outer_id 这两个字段在简版参数定义到了Trade对象之中，在奇门中定义和Trade同一级
     2. 简版交易的order对象有is_idle(是否为闲鱼订单 1是0否)字段，奇门没有


1. 首先，CEM调用阿里C版订单接口(taobao.trade.simple.get)获取订单数据：
https://open.taobao.com/api.htm?docId=57630&docType=2&scopeId=23898

2. CEM把订单数据推送给奇门（qimen.taobao.crm.trade.info.create）：
https://open.taobao.com/api.htm?spm=a219a.7386797.0.0.149e669aJTi8OD&source=search&docId=61809&docType=2

3. `business-tmall-purchase`把奇门订单/退单数据转换为`purchase-server`接口(http://ntgcrm4appqa01:8123/swagger-ui/index.html#/)的订单/退单数据

CEM （安客诚的聚石塔服务 -> ali api 获取品牌订单数据）










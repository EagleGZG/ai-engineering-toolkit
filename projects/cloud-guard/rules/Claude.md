# Cloud-Guard 支付系统 — AI 约束规则

## 技术栈（不可偏离）
- Java 17 + Spring Boot 3.2 + MyBatis-Plus
- 数据库：MySQL 8.0
- 禁止引入 Lombok（使用 Java Record 替代）
- 禁止修改 pom.xml 版本号，除非明确要求

## 编码规范
- 所有金额使用 BigDecimal，禁止 double/float
- 所有 Controller 返回统一响应格式 Result<T>
- 异常统一全局处理，禁止 Controller 层写 try-catch
- SQL 必须使用 MyBatis-Plus 参数化查询，禁止字符串拼接

## 项目结构约束
- 支付核心逻辑在 `com.cloudguard.payment` 包下
- 渠道适配层在 `com.cloudguard.payment.channel` 下
- 每个新支付渠道必须：独立表 + 独立回调 URL + 插件化注册

## 安全要求
- 支付回调接口必须先验签再处理业务
- 扣款操作必须加乐观锁（version 字段）
- 支付状态变更必须在事务内完成
- 所有外部输入必须校验，禁止信任回调参数

## 禁止行为
- 禁止引入未确认的第三方依赖
- 禁止在日志中打印完整请求体（需脱敏手机号、银行卡号）
- 禁止忽略异常（空 catch 块）
- 禁止使用 System.out.println（用 Slf4j）

# 酒店管理平台 — AI 约束规则

## 技术栈（不可偏离）
- 后端：Java 17 + Spring Boot 3.2
- 前端：React 18 + TypeScript
- 数据库：PostgreSQL 15

## 编码规范
- 所有接口遵循 RESTful 风格
- 前后端分离，接口文档自动生成（Swagger/OpenAPI）
- 禁止前端直接调用第三方 API（必须走后端代理）

## 项目约束
- 朋赞 PMS 对接在 `com.hotel.pms` 包下
- OTA 渠道对接在 `com.hotel.ota` 包下
- 门禁系统对接在 `com.hotel.access` 包下
- 每个外部对接模块独立，不互相依赖

## 安全要求
- 接口统一鉴权（JWT）
- 第三方 API Key 从配置中心读取，禁止硬编码
- 日志脱敏：客人姓名、手机号、身份证号

## 禁止行为
- 禁止在未确认的情况下修改第三方对接参数
- 禁止忽略外部 API 的超时和重试处理

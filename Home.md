# 订单改造笔记

青鸟外卖从课程版苍穹外卖的单店流程开始。首轮改造选择订单域，因为支付、后厨、配送和收货都依赖同一笔订单的状态。每增加一个动作，都可以沿现有管理端和样例订单做回归。 [项目 README](https://github.com/Yukk1o/qingniao-takeout#readme)

## 为什么先改订单状态

课程版用数字表示状态，业务判断分散在不同接口和定时任务里。现在用可读的枚举名保存 `orders.status`，例如 `ACCEPTED` 和 `READY_FOR_PICKUP`，再把合法的「当前状态、事件、目标状态」集中到 `OrderRules`。接口收到接单、出餐或送达动作后，先用规则推导目标状态，再写入数据库。 [订单状态枚举](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/sky-pojo/src/main/java/com/sky/order/model/OrderStatus.java) · [订单规则](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/sky-server/src/main/java/com/sky/business/order/state/OrderRules.java)

`orders.status` 描述订单处于哪一段履约流程，`pay_status` 记录支付结果。这样订单可以继续表达「已支付且配送中」等组合，后续接入支付通知和售后时，各自有清晰的更新条件。

## 为什么还需要原子更新

状态机做判断时，另一个请求可能已经更新了订单。出餐、取餐、送达和确认收货都在写入时再次匹配旧状态。以确认送达为例，同一条更新里写入目标状态和送达时间：

```sql
UPDATE orders
SET status = 'DELIVERED', delivery_time = ?
WHERE id = ? AND status = 'DELIVERING';
```

先提交的请求能更新订单，后提交的请求会因为旧状态已变更而更新零行。用户主动确认收货还会校验订单归属。定时任务和主动确认同时处理一笔订单时，也会竞争同一条 `DELIVERED → COMPLETED` 更新。 [订单 Mapper](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/sky-server/src/main/java/com/sky/mapper/OrderMapper.java)

## 为什么单独做待出餐队列

接单和出餐之间有一段备餐时间。增加 `READY_FOR_PICKUP` 后，后厨能看到仍在备餐的订单，取餐也只能在出餐确认后进行。

工作台按 `accept_time` 从早到晚排列，接单满 15 分钟提示超时。旧订单缺少接单时间时排在末尾，并显示「未记录」。出餐后由状态决定订单退出工作台并进入待取餐队列。 [后厨工作台](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/frontend/admin/src/views/orderDetails/index.vue) · [列表查询](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/sky-server/src/main/java/com/sky/mapper/OrderMapper.java)

## 为什么送达和完成分两步

确认送达代表配送结束，订单进入 `DELIVERED` 等待收货确认。用户可主动确认，系统也能在送达满一小时后自动完成。自动任务每分钟通过 `status` 和 `delivery_time` 条件批量处理到期订单，时间从实际送达起算。建表脚本为这两个字段组合建索引。 [自动确认任务](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/sky-server/src/main/java/com/sky/business/order/task/OrderTask.java) · [建表脚本](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/db/schema.sql)

## 为什么先沿用单体和原订单表

当前由一个 Spring Boot 应用承接商家和用户端接口，订单代码按业务归入 `com.sky.business.order`。分页与条件更新逐步迁移到 MyBatis-Flex，已有查询继续复用 XML。这样可以先验证状态写入和页面交互，再处理多门店数据归属和独立派送单。

Docker Compose 使用临时 MySQL 和 Redis。测试时可从同一组样例数据复现接单、出餐、送达及收货，避免上一次演示的数据影响下一轮验证。 [测试环境](https://github.com/Yukk1o/qingniao-takeout/blob/5c65a797a4ac0ec6781a5e07a5edfece36f41716/compose.yaml)

## 下一步

S01 还要把支付成功和未支付超时取消接入原子流转。先用 Mock 验证支付成功、重复通知和并发条件，再用支付宝沙箱验证异步通知与关单。 [支付改造 Issue #1](https://github.com/Yukk1o/qingniao-takeout/issues/1)

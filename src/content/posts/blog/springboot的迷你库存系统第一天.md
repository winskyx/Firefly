---
title: Springboot的迷你库存系统（第一天）
published: 2026-12-18
description: Java练手
date: 2026-12-18
updated: 2026-12-18
tags:
  - 小项目
image: ./cover.jpg
category: Java
draft: false
author: winskyx
---
# 表设计
---



供应商表

|             | 数据类型     |     | 备注     |
| ----------- | -------- | --- | ------ |
| id          | int      |     | 供应商id  |
| name        | varchar  |     | 供应商的名字 |
| phone       | varchar  |     | 手机号    |
| email       | varchar  |     | 电子邮箱   |
| address     | varchar  |     | 地址     |
| create_time | DATETIME |     | 创建时间   |
| update_Time | DATETIME |     | 更新时间   |

产品表

|               | 数据类型         | 备注           |
| ------------- | ------------ | ------------ |
| id            | int          | 产品id         |
| sku           | varchar      | 库存量          |
| name          | varchar      | 产品名          |
| category      | varchar      | 分类           |
| unit          | varchar      | 计量单位         |
| specification | varchar      | 规格型号         |
| unit_price    | Decimal      | 单位价格         |
| safety_stock  | Int unsigned | 安全库存量        |
| status        | Tinyint      | 状态：1-启用，0-停用 |
| create_time   | DATETIME     | 创建时间         |
| updated_time  | DATETIME     | 更新时间         |
仓库表

|              | 数据类型     | 备注           |
| ------------ | -------- | ------------ |
| id           | int      | 仓库id         |
| name         | varchar  | 仓库名          |
| location     | varchar  | 地点           |
| manager      | varchar  | 管理员          |
| phone        | varchar  | 联系电话         |
| status       | tinyint  | 状态：1-启用，0-停用 |
| create_time  | DATETIME | 创建时间         |
| updated_time | DATETIME | 更新时间         |

库存表

|              | 数据类型 | 备注      |
| ------------ | ---- | ------- |
| id           | int  | 库存id    |
| product_id   | int  | 产品id    |
| warehouse_id | int  | 仓库id    |
| quantity     | int  | 当前库存数量  |
| reserved_qty | int  | 预留/锁定数量 |

库存交易流水表

|              | 数据类型 | 备注      |
| ------------ | ---- | ------- |
| id           | int  | 库存id    |

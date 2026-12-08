---
layout: ../../../layouts/Layout.astro
title: From PostgreSQL to Kafka on AWS with CDC and Outbox
locale: en
page: outbox
---

# From PostgreSQL to Kafka on AWS with CDC and Outbox

I built this lab to follow an order event from Aurora PostgreSQL to a Kafka topic. I wanted to see where the database's responsibility ends, what Debezium reads and what the consumer needs to handle when it receives the event.

## When to use CDC and when to use an outbox

When I need to keep a copy of the data up to date, I can use change data capture (CDC) to track inserts, updates and deletes in the source tables. For example, I can capture changes to an orders table to feed an analytics system.

When a consumer needs to react to a business event, such as an order being created, I prefer to publish an explicit event. With the Transactional Outbox pattern, the application writes the order and a row describing the event in the same PostgreSQL transaction. The database commits or rolls back both writes together. Debezium still uses CDC in this design, reading changes from the outbox table.

The choice depends on what the consumer needs. For replication, the change format follows the source table. For service integration, the event can have its own contract and describe what happened without exposing the database schema.

## Following an event through the lab

1. I insert an `OrderCreated` event into `public.outbox`, with `aggregate_type` set to `orders`.
2. Debezium runs on MSK Connect and reads the change from the PostgreSQL transaction log. The Outbox Event Router sends the message to the `outbox.event.orders` topic.
3. On the lab's EC2 instance, I use a Kafka consumer to verify that the topic receives the order payload.

The lab starts with a direct `INSERT` into the outbox so the path to the topic is easy to follow. In an application, the order and outbox writes would share a transaction. This gives atomicity within the database. On the Kafka side, consumers still need to handle possible redelivery and can use the event ID to deduplicate processing.

The deployment steps, producer and consumer commands, screenshots and cleanup are in the [Aurora PostgreSQL, Debezium and MSK Connect lab](https://github.com/caiocf/estudos_aws/tree/main/msk/msk-kafka-connect).

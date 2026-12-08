---
layout: ../../layouts/Layout.astro
title: Do PostgreSQL ao Kafka na AWS com CDC e Outbox
page: outbox
---

# Do PostgreSQL ao Kafka na AWS com CDC e Outbox

Montei este lab para acompanhar um evento de pedido desde o Aurora PostgreSQL até um tópico Kafka. Queria entender onde termina a responsabilidade do banco, o que o Debezium lê e o que o consumidor precisa tratar quando recebe o evento.

## Quando usar CDC e quando usar Outbox

Se eu preciso manter uma cópia dos dados atualizada, posso usar CDC (*Change Data Capture*) para acompanhar inserções, atualizações e exclusões nas tabelas de origem. Por exemplo, posso capturar mudanças em uma tabela de pedidos para alimentar um sistema de análise.

Se o consumidor precisa reagir a um fato de negócio, como um pedido criado, prefiro publicar um evento explícito. No padrão Transactional Outbox, a aplicação grava o pedido e uma linha descrevendo o evento na mesma transação do PostgreSQL. Assim, o banco confirma ou desfaz as duas gravações juntas. O Debezium também usa CDC nesse desenho, mas lê as mudanças da tabela de outbox.

A escolha depende do que o consumidor precisa receber. Para replicação, o formato da mudança acompanha a tabela. Para integração entre serviços, o evento pode ter um contrato próprio, com campos que descrevem o que aconteceu sem expor toda a estrutura interna do banco.

## O caminho de um evento no lab

1. Insiro um evento `OrderCreated` em `public.outbox`, com `aggregate_type` igual a `orders`.
2. O Debezium, executado no MSK Connect, lê a alteração no log transacional do PostgreSQL. O Outbox Event Router direciona a mensagem para o tópico `outbox.event.orders`.
3. Na EC2 do lab, uso o consumidor Kafka para verificar se o tópico recebe o payload do pedido.

O exemplo começa com um `INSERT` direto na outbox para mostrar o caminho até o tópico. Em uma aplicação, a gravação do pedido e da outbox faria parte da mesma transação. A atomicidade dessa transação vale dentro do banco. No lado do Kafka, o consumidor precisa lidar com possíveis reentregas e pode usar o ID do evento para deduplicar o processamento.

Os passos de provisionamento, os comandos de publicação e consumo, as capturas e a limpeza estão no [lab de Aurora PostgreSQL, Debezium e MSK Connect](https://github.com/caiocf/estudos_aws/tree/main/msk/msk-kafka-connect).

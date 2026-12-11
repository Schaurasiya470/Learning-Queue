=============== Roadmap: Queues, Async Processing and RabbitMQ =====================

1. Sync vs async, the event loop, why not everything in the request
2. Queue fundamentals: job, message, producer, consumer, in-memory vs DB vs broker
3. RabbitMQ core: connection, channel, exchange, queue, binding, vhost
4. The four exchange types, plus decoding inbound_gateway_jobs, trigger_event, background, inbound_gateway
5. The Sales Order flow end to end, with sequence diagrams and MySQL job status
6. Ten enterprise use cases
7. Reliability I: ACK/NACK, redelivery, delivery guarantees, idempotency
8. Reliability II: retries, backoff, DLX/DLQ, TTL, poison messages, crashes
9. Scaling and performance: prefetch, backlog math, isolation, priorities
10. Monitoring and troubleshooting a growing queue
11. Messaging patterns and the Transactional Outbox
12. Saga, CQRS, circuit breaker, job dependencies
13. Capstone: the full Node.js + Express + RabbitMQ + MySQL project
14. Enterprise blueprint: multi-tenancy, millions of jobs, runbooks

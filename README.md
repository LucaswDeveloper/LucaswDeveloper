# Lucas William Balduino

**Desenvolvedor Backend Sênior · PHP/Laravel e Node.js · Sistemas Distribuídos de Alta Escala**

15+ anos construindo e escalando sistemas críticos. Nos últimos anos, atuei em plataformas de envio em massa processando dezenas de milhões de operações por dia, com arquitetura orientada a eventos, observabilidade estruturada do zero e otimização pesada de banco de dados.

📍 Minas Gerais, Brasil · [LinkedIn](https://www.linkedin.com/in/lucaswdeveloper/) · lucasw.developer@gmail.com

---

## 📊 Números que entreguei

| Resultado | Contexto |
|---|---|
| **5M → 90M push/dia** | Reescrevi o pipeline de web push (Laravel + Horizon, VAPID). Meta de 16M/dia atingida no 1º dia de testes, 400M/dia em testes de carga, sem troca de infraestrutura |
| **80M deliveries/dia em banco de ~1 TB** | Particionamento, agregação e limpeza automática a cada 4 dias com DROP PARTITION, tratamento de rate limit HTTP 429 e reconciliação de jobs travados |
| **97% de uptime** | Observabilidade estruturada do zero: métricas diárias de banco, filas, push e leads onde antes havia apenas logs, com alertas via webhook |
| **Cobertura de testes 60% → 85%** | Junto à migração do core de PHP 5.6/7.4 para 8.3, reduzindo ~30% do tempo de deploy |
| **Vendas R$25 mil → R$350 mil (14x)** | Marketplace B2B/B2C que arquitetei e desenvolvi do zero: Laravel, Vue.js, split de pagamentos via Mercado Pago, integração Bling e Correios |
| **Servidor MCP em produção** | Conectei modelos de IA ao banco de dados da empresa com guardrails read-only, com análise automatizada diária e skills de IA em uso pelo time |

## 🏗️ Como trabalho

- **Arquitetura orientada a eventos**: Transactional Outbox (FOR UPDATE SKIP LOCKED, publicação idempotente, retry e fan-out) com AWS SNS/SQS, consumers com deduplicação de webhooks
- **Mensageria e filas em produção**: RabbitMQ, SQS, Redis Streams, circuit breakers. Atuei na evolução do pipeline de envio para uma segunda geração poliglota de alto throughput(Python/FastAPI + Dramatiq, workers em Go, PostgreSQL, AWS SQS)
- **Banco de dados sob pressão**: particionamento de tabelas com centenas de milhões de linhas, estratégias de agregação, índices, recuperação de incidentes em produção
- **Observabilidade**: Grafana, OpenTelemetry, SigNoz, métricas de saúde e investigação de incidentes
- **IA aplicada à engenharia**: servidor MCP conectando modelos de IA ao banco de produção com guardrails read-only, IA integrada ao fluxo de code review
- **Fundamentos**: Clean Architecture, DDD, SOLID, Design Patterns, testes com PHPUnit

## 🧰 Stack principal

**Backend:** PHP/Laravel · Node.js/NestJS/TypeScript · Python (FastAPI) · Go
**Dados:** MySQL · PostgreSQL · MongoDB · Redis
**Infra:** AWS (SNS/SQS, EC2, RDS, S3, Lambda) · Docker · Terraform · CI/CD (GitLab)
**Mensageria:** RabbitMQ · SQS · Redis Streams
**Observabilidade:** Grafana · OpenTelemetry · SigNoz

---

## 🇺🇸 English summary

Senior Backend Developer with 20 years of experience, focused on PHP/Laravel and Node.js for high-scale distributed systems. I scaled a web push pipeline from 5M to 90M deliveries/day (400M/day under load testing), optimized a ~1TB database ingesting 80M rows/day through partitioning and automated aggregation, and built observability from scratch reaching 97% uptime in an event-driven ecosystem. Experienced with Transactional Outbox patterns, AWS SNS/SQS, RabbitMQ, Redis, and applied AI in engineering workflows (MCP servers, AI-assisted code review). Former Tech Lead of a 6-person squad.

📫 **Contact:** [LinkedIn](https://www.linkedin.com/in/lucaswdeveloper/) · lucasw.developer@gmail.com

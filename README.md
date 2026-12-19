# 您好，我是石国林 👋

北京交通大学计算机专业硕士28届在读，主要方向是 **AI全栈开发与 AI Agent 开发**，偏后端方向。擅长微服务接口设计、异步任务编排和问题排查，具备多 Agent 协作、模型微调与自动化评测实践经验。

## 技术栈与实践

- **多语言后端开发**｜熟悉 Java、Python、Go，掌握面向对象编程、常用数据结构与并发编程。熟悉 Java JUC、JVM、Python 异步编程以及 Go Goroutine、Channel 等并发机制，具备 RESTful API 开发、微服务架构设计及异步任务处理经验。熟悉 Spring Boot、Spring Cloud Alibaba，了解 FastAPI、Gin 等主流后端框架。
- **数据与中间件**｜MySQL、Redis、Caffeine、RabbitMQ、Elasticsearch。实践过多级缓存、消息幂等、库存对账与全文检索。
- **AI Agent 开发**｜Function Calling、MCP、多 Agent 编排、上下文与记忆管理、RAG。具备工具调用、运行链路追踪和自动化回归经验。
- **模型微调与评测**｜具备面向业务任务的模型微调实践，了解训练数据整理、指令样本构造、训练验证及微调前后对比流程。结合准确率、召回率、Hit Rate 和 MRR 评估任务表现，并通过错误样本分析定位问题。
- **AI Coding**｜熟练使用 OpenAI Codex、ChatGPT 和豆包辅助代码阅读、方案设计、跨文件重构、问题排查与测试编写。对 AI 生成的改动进行人工审查，并通过本地测试和回归用例验证。
- **机器学习与深度学习**｜掌握分类、回归、决策树与集成学习等基础方法，理解交叉验证、过拟合与正则化。熟悉反向传播、损失函数和梯度优化，理解 CNN、注意力机制与 Transformer 的基本原理。

## 代表项目

**PsyFlow｜多 Agent 心理健康服务平台**  
设计统一的 Agent 运行层，编排任务分发、工具调用、安全审查与异步执行。构建意图识别和 RAG 自动化评测，在 100 条意图样本上取得 96% 的总体准确率和 93% 的高风险意图召回率。RAG 检索命中率为 96.67%，MRR 为 0.9083。

**黑马点评 Plus｜本地生活平台微服务改造**  
使用 Redis Lua 与 RabbitMQ 实现库存预扣和异步下单，通过库存对账处理差异。接入 DeepSeek Function Calling，将自然语言中的区域、预算和类目转换为结构化查询条件，复用 Elasticsearch 完成商户检索。

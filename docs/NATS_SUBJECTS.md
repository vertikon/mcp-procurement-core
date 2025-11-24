# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-procurement-core.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-procurement-core.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-procurement-core.state.mcp.create` - Criação de novo MCP
- `mcp-procurement-core.state.mcp.update` - Atualização de MCP existente
- `mcp-procurement-core.state.mcp.delete` - Exclusão de MCP
- `mcp-procurement-core.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-procurement-core.state.events.>` - Todos os eventos de estado
- `mcp-procurement-core.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-procurement-core.state.events.template` - Eventos relacionados a templates
- `mcp-procurement-core.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-procurement-core.state.cache.invalidate` - Invalidação de cache
- `mcp-procurement-core.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-procurement-core.mcp.generate` - Geração de projeto MCP
- `mcp-procurement-core.mcp.validate` - Validação de projeto MCP
- `mcp-procurement-core.mcp.deploy` - Deploy de projeto MCP
- `mcp-procurement-core.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-procurement-core.mcp.handlers.>` - Todos os handlers MCP
- `mcp-procurement-core.mcp.handlers.tools` - Handlers de tools
- `mcp-procurement-core.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-procurement-core.ai.chat` - Requisições de chat
- `mcp-procurement-core.ai.rag` - Operações de RAG
- `mcp-procurement-core.ai.memory` - Operações de memória
- `mcp-procurement-core.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-procurement-core.ai.models.>` - Operações com modelos
- `mcp-procurement-core.ai.models.load` - Carregamento de modelo
- `mcp-procurement-core.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-procurement-core.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-procurement-core.infrastructure.storage.>` - Operações de storage
- `mcp-procurement-core.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-procurement-core.services.orchestration.>` - Operações de orquestração
- `mcp-procurement-core.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-procurement-core.monitoring.metrics.>` - Publicação de métricas
- `mcp-procurement-core.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-procurement-core.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-procurement-core.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-procurement-core.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-procurement-core.<componente>.<evento>` ou `mcp-procurement-core.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-procurement-core-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-procurement-core.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-procurement-core.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-procurement-core.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-procurement-core.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18


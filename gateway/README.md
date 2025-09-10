


```
api-gateway/
│── src/
│   │── main.ts                
│   │── app.module.ts          
│   │
│   ├── common/                # recursos compartilhados
│   │   ├── interceptors/
│   │   │   └── logging.interceptor.ts
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts
│   │   │   └── roles.guard.ts
│   │   ├── decorators/
│   │   │   └── roles.decorator.ts
│   │   └── filters/
│   │       └── http-exception.filter.ts
│   │
│   ├── auth/                  # autenticação e autorização
│   │   ├── auth.module.ts
│   │   ├── auth.service.ts
│   │   ├── jwt.strategy.ts
│   │   └── auth.controller.ts
│   │
│   ├── proxy/                 # roteamento para microserviços
│   │   ├── proxy.module.ts
│   │   ├── account.controller.ts
│   │   ├── payment.controller.ts
│   │   ├── transaction.controller.ts
│   │   ├── user.controller.ts
│   │   └── notification.controller.ts
│   │
│   ├── dashboard/             # endpoints que agregam dados (BFF)
│   │   ├── dashboard.module.ts
│   │   └── dashboard.controller.ts
│   │
│   ├── observability/         # logs, métricas e tracing
│   │   ├── observability.module.ts
│   │   ├── logging.service.ts
│   │   └── metrics.service.ts
│   │
│   └── config/                # configs globais
│       ├── config.module.ts
│       ├── config.service.ts
│       └── http.config.ts
│
│── test/                      # testes unitários e e2e
│
│── package.json
│── tsconfig.json
│── nest-cli.json

```

## O que cada parte faz?

**common/** → utilitários genéricos (guards, interceptors, decorators).

**auth/** → módulo de autenticação (JWT, Passport strategies, login, refresh token).

**proxy/** → controllers que fazem proxy para cada microserviço (User, Account, Payment, etc.).

**dashboard/** → módulo que expõe endpoints agregadores (ex.: dashboard financeiro chamando saldo + transações).

**observability/** → logs, métricas e tracing (pode plugar em Prometheus / OpenTelemetry).

**config/** → centraliza configurações (envs, URLs dos microserviços, timeouts).
[![arckhe-tam — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-tam/)

# 🏥 Sistema TAM - Telessaúde e Telemedicina Móvel

Sistema integrado para gestão de atendimentos de telessaúde em unidades móveis, conectando pacientes em comunidades vulneráveis com médicos especialistas remotos.

## 📋 Sobre o Projeto

O Sistema TAM é uma plataforma completa que permite:
- ✅ Atendimento médico remoto via telemedicina
- ✅ Prontuário eletrônico do paciente (PEP)
- ✅ Funcionamento offline em áreas remotas
- ✅ Integração com e-SUS e DATASUS
- ✅ Gestão de agendamentos e relatórios

**Meta**: Atender 6.000 pessoas/ano, reduzindo tempo de espera em 30%

## 📚 Documentação

- [Viabilidade Técnica](./docs/viabilidade-tecnica.md) - Análise completa de viabilidade
- [PRD - Product Requirements](./docs/prd.md) - Requisitos do produto
- [Arquitetura](./docs/architecture.md) - Arquitetura do sistema
- [Tech Stack](./docs/tech-stack.md) - Stack tecnológico

## 🚀 Quick Start

### Pré-requisitos
- Node.js 20+
- PostgreSQL 15+
- Redis 7+
- Docker (opcional, mas recomendado)

### Instalação com Docker

```bash
# Clone o repositório
git clone https://github.com/seu-org/tam.git
cd tam

# Inicie com Docker Compose
docker-compose up -d

# Acesse:
# Frontend: http://localhost:3000
# API: http://localhost:4000
```

### Instalação Manual

```bash
# Instale dependências
npm install

# Configure variáveis de ambiente
cp .env.example .env
# Edite .env com suas configurações

# Execute migrations
npm run migration:run

# Inicie em desenvolvimento
npm run dev
```

## 🏗️ Estrutura do Projeto

```
tam/
├── src/
│   ├── frontend/          # Aplicação React
│   │   ├── components/    # Componentes React
│   │   ├── pages/         # Páginas
│   │   ├── services/      # API clients
│   │   └── store/         # State management
│   │
│   └── backend/           # API Node.js
│       ├── controllers/   # Controllers
│       ├── services/      # Business logic
│       ├── repositories/  # Data access
│       ├── entities/      # TypeORM entities
│       └── routes/        # Express routes
│
├── docs/                  # Documentação
├── tests/                 # Testes
└── docker/                # Docker configs
```

## 🛠️ Scripts Disponíveis

```bash
# Desenvolvimento
npm run dev              # Inicia frontend + backend
npm run dev:frontend     # Apenas frontend
npm run dev:backend      # Apenas backend

# Build
npm run build           # Build completo
npm run build:frontend  # Build frontend
npm run build:backend   # Build backend

# Testes
npm test               # Todos os testes
npm run test:unit      # Testes unitários
npm run test:e2e       # Testes E2E

# Qualidade
npm run lint           # ESLint
npm run format         # Prettier
npm run type-check     # TypeScript check

# Database
npm run migration:generate  # Gera migration
npm run migration:run       # Executa migrations
npm run seed               # Popula dados de teste
```

## 🔐 Segurança

- Autenticação JWT com refresh tokens
- Criptografia AES-256 para dados sensíveis
- HTTPS obrigatório em produção
- Conformidade LGPD
- Audit trail de acessos

## 📊 Tecnologias

**Frontend**: React, TypeScript, TailwindCSS, Zustand
**Backend**: Node.js, Express, TypeORM, PostgreSQL
**Telemedicina**: WebRTC (Mediasoup), Socket.io
**Infraestrutura**: Docker, AWS, Nginx

Ver [Tech Stack completo](./docs/tech-stack.md)

## 🤝 Contribuindo

```bash
# Crie uma branch
git checkout -b feature/minha-feature

# Commit com conventional commits
git commit -m "feat: adiciona funcionalidade X"

# Push e abra PR
git push origin feature/minha-feature
```

## 📝 Licença

Este projeto é licenciado sob [MIT License](./LICENSE)

## 👥 Time

**Instituto Casa do Pai**
- Projeto de Telessaúde e Telemedicina Móvel
- Contato: contato@casadopai.org.br

## 📞 Suporte

- **Documentação**: [docs/](./docs/)
- **Issues**: [GitHub Issues](https://github.com/seu-org/arckhe-tam/issues)
- **Email**: suporte@tam.com.br

---

**Versão**: 1.0.0
**Status**: Em Desenvolvimento
**Última atualização**: Outubro 2025

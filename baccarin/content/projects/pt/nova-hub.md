---
title: "NovaHub"
category: "Plataforma Operacional"
date: "2026"
image: "/Portfolio/images/projects/novahublogo.png"
tech:
  [
    "Next.js",
    "React",
    "TypeScript",
    "FastAPI",
    "Python",
    "PostgreSQL",
    "SQLAlchemy",
    "Docker",
    "Caddy",
    "Leaflet",
    "Tailwind CSS",
    "RBAC",
  ]
description: "Plataforma operacional interna que unifica telemetria, gestão comercial, estoque, agenda técnica e atendimento em uma única interface."
---

> **Desenvolvedor**

O **NovaHub** é a plataforma operacional interna desenvolvida para uma empresa de rastreamento veicular, reunindo em uma única interface dados e processos que antes ficavam espalhados em portais de diferentes provedores. Em vez de a equipe alternar entre vários sistemas, o hub centraliza telemetria, operação comercial, estoque, agenda técnica e atendimento — cada usuário vendo apenas os módulos permitidos para o seu perfil.

---

### 🚀 Funcionalidades Principais

- **Telemetria e mapas:** alertas de condução com filtros, indicadores e evidências fotográficas sob demanda; ranking de motoristas; mapas de calor de eventos e histórico de posições; classificação de rastreadores por modelo.
- **Gestão comercial:** funil de leads com kanban, metas, instalações e painel para TV; contratos com processamento de documentos e fluxo de confirmação para cadastro operacional.
- **Operação e estoque:** bancada técnica para conferência e liberação de equipamentos, estoque com movimentos e vínculos, importação e conciliação de ativos, agendamento de serviços em kanban e ordens de serviço.
- **Conectividade:** consulta de linhas M2M/IoT e consumo, com apoio de base espacial local de estações rádio-base para análise de cobertura.
- **Acesso por perfil e white-label:** autenticação com permissões por módulo e papéis distintos (administração, vendas, operação, técnicos e clientes), além de portal do cliente filtrado por empresa parceira (tenant), com branding próprio.

---

### 🛠️ Stack Técnica

| Camada           | Tecnologias                                                     |
| ---------------- | --------------------------------------------------------------- |
| **Frontend**     | Next.js, React, TypeScript, Tailwind CSS, Leaflet (mapas)       |
| **Backend**      | FastAPI (Python), SQLAlchemy, Pydantic                          |
| **Banco de dados** | PostgreSQL (configuração Docker atual)                        |
| **Infra**        | Docker Compose, Caddy (HTTPS/proxy), deploy automatizado por CI |
| **Integrações**  | APIs de telemetria/GPS, conectividade M2M, importação de ativos e documentos |

---

### 💡 Desafios Técnicos

1. **Quebra de monolitos:** páginas e camada de API gigantes foram decompostas em componentes e módulos por domínio (ex.: cliente HTTP separado dos módulos de telemetria, comercial e estoque), mantendo uma fachada (re-export) 100% compatível para não quebrar nenhum import existente.
2. **Tipagem estrita no backend:** conectores antes tratados como `Any` passaram a seguir protocolos tipados (`typing.Protocol`), eliminando a perda de contrato entre serviços de telemetria e histórico de posições.
3. **Escopo por tenant:** as consultas de telemetria respeitam o escopo de cliente/empresa parceira no backend, para que cada portal white-label enxergue somente os seus próprios dados.

---

### 📺 Demonstração do Projeto

_Plataforma interna em produção — sem repositório público. A descrição acima resume, em alto nível, áreas funcionais do sistema._

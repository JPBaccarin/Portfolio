---
title: "LearnSpace"
category: "EdTech com IA"
date: "2022 - 2024 (TCC) · Atualizado em 2026"
image: "/Portfolio/images/projects/learnspacelogo.png"
tech:
  [
    "Next.js",
    "Express",
    "MySQL",
    "OpenAI",
    "ElevenLabs",
    "OAuth",
    "JWT",
    "Sequelize",
    "RBAC",
    "Tailwind CSS",
    "Shadcn UI",
    "Framer Motion",
    "TypeScript",
    "Tauri v2",
    "Rust",
    "SQLite (FTS5)",
    "React",
    "Vite",
    "Excalidraw",
    "KaTeX",
  ]
description: "Plataforma educacional com IA generativa para aprendizado personalizado — TCC de 2024, refeito em 2026 como aplicativo desktop em Tauri/Rust focado no vestibular UNIVESP."
---

> **Líder de Projeto & Desenvolvedor Full-stack**
> _Projeto de Conclusão de Curso (TCC) — 2024_

O **LearnSpace** é uma plataforma educacional completa que utiliza IA generativa para personalizar o aprendizado. O sistema foi projetado para atender tanto alunos quanto professores, oferecendo desde correção automatizada de redações até treinamento de pronúncia em inglês em tempo real.

---

### 🚀 Funcionalidades Principais

- **IA para Correção de Redações:** Análise instantânea baseada em critérios oficiais utilizando a API da OpenAI.
- **Conversação em Inglês:** Treinamento de pronúncia e fluidez com feedback via IA e síntese de voz.
- **Planos de Estudo Automatizados:** Cronogramas gerados dinamicamente de acordo com o objetivo do aluno.
- **Gestão de Perfis (RBAC):** Sistema de permissões distinto para Professores e Alunos, além de suporte a planos Gratuitos e Premium.
- **Ecossistema de Estudo:** Banco de questões de vestibulares, Dashboards de progresso, Tabela Periódica interativa e Blog de artigos.

---

### 🛠️ Stack Técnica

| Camada           | Tecnologias                                                 |
| ---------------- | ----------------------------------------------------------- |
| **Frontend**     | Next.js, TypeScript, Shadcn UI, Tailwind CSS, Framer Motion |
| **Backend**      | Express.js, MySQL (Prisma/Sequelize), JWT                   |
| **IA & Audio**   | Vercel AI SDK, OpenAI API (GPT-4), ElevenLabs               |
| **Autenticação** | Next Auth, OAuth (Google/GitHub), RBAC                      |
| **Deployment**   | Vercel                                                      |

---

### 💡 Desafios Técnicos e Liderança

Como **Líder de Projeto**, gerenciei uma equipe de 5 pessoas, sendo responsável pelo System Design, modelagem do Banco de Dados e arquitetura Full-stack. Os principais desafios superados foram:

1. **Otimização de Performance:** Reduzi o tempo de carregamento inicial de **2 minutos para apenas 40 segundos**, aplicando técnicas de _Server-Side Rendering (SSR)_ e otimização de imagens e fontes nativas do Next.js.
2. **Gestão de Custos de API:** Implementei estratégias de cache e refinamento de prompts para minimizar o consumo das APIs da OpenAI e ElevenLabs, garantindo a viabilidade financeira do projeto.
3. **Liderança de Equipe:** Coordenação de sprints, revisão de código e alinhamento entre as áreas de design e desenvolvimento para garantir a entrega dentro do prazo.

---

---

### 🔄 Atualização 2026 — Reescrita como aplicativo desktop

Em **2026**, o LearnSpace foi refeito do zero como **aplicativo desktop nativo (Tauri v2 + Rust)**, mantendo a proposta pedagógica original do TCC — estudo personalizado com revisões espaçadas, questões e redação — mas agora focado na preparação para o **vestibular UNIVESP 2026**:

- **Banco local SQLite com FTS5:** busca textual instantânea no acervo de questões, sem depender de servidor — a semente já traz a prova UNIVESP 2026 (56 questões em 8 matérias, tópicos mapeados e recortes das figuras).
- **Extrator de PDFs em Rust:** leitura de cadernos de prova em duas colunas (Vunesp/ENEM), extração do gabarito oficial e recorte automático das imagens das questões.
- **Planejador inteligente:** cronograma por lacunas diagnosticadas no simulado, reagendamento suave da semana e repetição espaçada no método Piazzi (revisões D+1, D+7 e D+30) — sem punições por dia perdido.
- **Simulado oficial:** prova completa de 5 horas com cronômetro regressivo, auto-save transacional, gabarito oculto até a finalização e devolutiva analítica que recalibra o plano.
- **Sala de estudo:** lousa infinita com Excalidraw, fórmulas com KaTeX, videoaulas sugeridas por tópico e elaboração ativa passo a passo.
- **Redação e tutor local:** folha de redação em pauta de 33 linhas (temas UNIVESP 2022–2026) com avaliação por critérios oficiais e trava de confirmação do estudante, além do tutor socrático contextual — tudo rodando localmente, sem custo de API.
- **Design & testes:** direção de arte Swiss/Washi com **50 paletas de estudo** configuráveis e suíte de testes E2E + integração em Rust (163 verificações).

![LearnSpace 2026 - Cronograma de estudos com repetição espaçada](/Portfolio/images/projects/learnspacedemo1.png)

![LearnSpace 2026 - Sala de estudo e caderno digital](/Portfolio/images/projects/learnspacedemo2.png)

![LearnSpace 2026 - Simulado oficial UNIVESP](/Portfolio/images/projects/learnspacedemo3.png)

![LearnSpace 2026 - Folha de redação](/Portfolio/images/projects/learnspacedemo4.png)

---

### 📺 Demonstração do Projeto

_Para uma melhor visualização, você pode acessar o [Repositório no GitHub](https://github.com/JPBaccarin) ou testar o [Live Demo (interface 2026)](/Portfolio/learnspace/). No demo web, apenas a interface roda no GitHub Pages — banco local, importação de PDF e simulado completo funcionam no aplicativo desktop._

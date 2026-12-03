<div align="center">
  <img src="./public/Topic.png" alt="Logo da Topic" width="260" />

  <h3>Inovação aberta para transformar desafios em soluções</h3>

  <p>
    A Topic conecta empresas e startups por meio de desafios corporativos,
    colaboração e acompanhamento de provas de conceito.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15" />
    <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  </p>
</div>

---

## Prévia da aplicação

<p align="center">
  <a href="./public/video-plataforma-topic.mp4">
    <img src="./public/previa-topic.gif" alt="Prévia da plataforma Topic" width="900" />
    <br />Assistir ao vídeo completo da Topic
  </a>
</p>

<p align="center"><a href="https://plataforma-inovacao-aberta.vercel.app/">Acessar a aplicação</a></p>

## Sobre o projeto

A **Topic** é uma plataforma de inovação corporativa que aproxima empresas e startups. Empresas podem organizar desafios de inovação e acompanhar propostas; startups podem descobrir oportunidades e apresentar provas de conceito (POCs) relacionadas aos desafios.

Este repositório contém a aplicação **front-end** da Topic. A interface inclui páginas públicas, autenticação, formulários, dashboards e ferramentas administrativas que consomem uma API REST.

## A dor

O desafio proposto pela **Pague Menos** parte da necessidade de organizar a inovação aberta: reunir desafios corporativos, aproximar empresas de startups e acompanhar propostas ao longo do processo de avaliação. Quando essas informações ficam dispersas, encontrar soluções e acompanhar sua evolução exige mais esforço de quem participa da iniciativa.

## A solução

A Topic reúne esses processos em uma plataforma, conectando a publicação de desafios à participação das startups e à gestão de provas de conceito.

## Principais funcionalidades

- Página pública para apresentar o programa e seus serviços.
- Cadastro de empresa e de usuário organizador associado à empresa.
- Login com direcionamento de acordo com o perfil recebido no token.
- Consulta e busca de startups e desafios públicos.
- Criação, edição, visualização e remoção de desafios.
- Comentários e votos em desafios, além de objetivos estratégicos.
- Envio de POC vinculada a um desafio, com descrição, contato e arquivo PDF.
- Gestão e avaliação de POCs nos estados pendente, aceita e rejeitada.
- Dashboards gerais e administrativos com indicadores.
- Gestão de usuários, perfil, calendário e formulários configuráveis.
- Interface adaptável a diferentes tamanhos de tela.

## Jornada dos usuários

As jornadas abaixo representam os caminhos disponíveis na interface. As ações efetivamente autorizadas dependem das permissões aplicadas pela API.

### Visitante

```mermaid
flowchart LR
    A[Acessa a página inicial] --> B[Conhece a Topic e os serviços]
    B --> C[Entra na plataforma]
```

### Administrador

```mermaid
flowchart LR
    A[Faz login] --> B[Acessa o dashboard administrativo]
    B --> C[Consulta indicadores]
    C --> D[Acessa a organização]
    D --> E[Gerencia usuários]
```

### Organizador

```mermaid
flowchart TD
    A[Cadastra empresa e organizador ou faz login] --> B[Acessa o dashboard]
    B --> C[Organiza objetivos e desafios no funil]
    C --> D[Cria, edita e publica desafios]
    D --> E[Consulta startups e propostas de POC]
    E --> F[Avalia e atualiza o status das propostas]
    F --> G[Acompanha indicadores e gerencia usuários]
```

### Integrante de startup

```mermaid
flowchart TD
    A[Faz login] --> B[Acessa desafios publicados]
    B --> C[Consulta detalhes de um desafio]
    C --> D[Preenche a proposta de POC]
    D --> E[Anexa um PDF de até 10 MB e envia]
    E --> F[Consulta a área de POCs]
```

### Colaborador, observador e escritório de transformação

```mermaid
flowchart TD
    A[Recebe acesso e faz login] --> B[Acessa o dashboard]
    B --> C[Consulta desafios e funil de inovação]
    C --> D[Explora startups e propostas]
    D --> E[Participa conforme suas permissões]
```

Esses três perfis compartilham a navegação geral exibida pelo frontend. O perfil de cada usuário e as permissões concedidas pela API determinam as operações disponíveis.

### Análise de uma POC

```mermaid
flowchart TD
    A[Proposta enviada] --> B[Consulta na gestão de POCs]
    B --> C[Análise dos detalhes]
    C --> D{Decisão}
    D -->|Aceita| E[Status ACCEPTED]
    D -->|Rejeitada| F[Status REJECTED]
    D -->|Em análise| G[Status PENDING]
```

## Arquitetura

A Topic neste repositório é uma aplicação **Next.js com App Router**, React e TypeScript. O frontend utiliza Axios para se comunicar com os endpoints da API; a URL base vem da variável `NEXT_PUBLIC_API_URL`.

```text
plataforma-inovacao-squad03-front-end/
├── public/                 # Logos, imagens e arquivos estáticos
├── src/
│   ├── api/                # Cliente HTTP e configuração da API
│   ├── app/                # Rotas e layouts do Next.js
│   ├── components/         # Componentes de página e reutilizáveis
│   ├── context/            # Contextos de interface e filtros
│   ├── hooks/              # Integrações com API e lógica reutilizável
│   ├── layout/             # Navegação e estrutura administrativa
│   ├── lib/                # Utilitários e estado compartilhado
│   ├── schemas/            # Validações de formulários
│   └── types/              # Tipos TypeScript
├── package.json
└── README.md
```

O backend, sua persistência e suas regras de negócio são mantidos fora deste repositório. A aplicação depende de uma API compatível e configurada para o ambiente usado.

## Tecnologias

As imagens das logos abaixo são servidas pelo [Simple Icons](https://simpleicons.org/), via CDN.

<p align="center">
  <kbd>
    <kbd>Front-end</kbd>
    <br /><br />
    <img src="https://cdn.simpleicons.org/nextdotjs/000000" width="48" height="48" alt="Next.js" title="Next.js" />
    &nbsp;
    <img src="https://cdn.simpleicons.org/react/149ECA" width="48" height="48" alt="React" title="React" />
    &nbsp;
    <img src="https://cdn.simpleicons.org/typescript/3178C6" width="48" height="48" alt="TypeScript" title="TypeScript" />
    &nbsp;
    <img src="https://cdn.simpleicons.org/tailwindcss/06B6D4" width="48" height="48" alt="Tailwind CSS" title="Tailwind CSS" />
    &nbsp;
    <img src="https://cdn.simpleicons.org/axios/5A29E4" width="48" height="48" alt="Axios" title="Axios" />
    &nbsp;
    <img src="https://cdn.simpleicons.org/zod/3E67B1" width="48" height="48" alt="Zod" title="Zod" />
    <br /><br />
    Next.js 15 · React 19 · TypeScript 5 · Tailwind CSS 4 · Axios · Zod
  </kbd>
  &nbsp;
  <kbd>
    <kbd>Formulários e validação</kbd>
    <br /><br />
    React Hook Form · Zod · @hookform/resolvers
    <br /><br />
    Validação de entradas e gerenciamento de formulários.
  </kbd>
  &nbsp;
  <kbd>
    <kbd>Interface e visualização</kbd>
    <br /><br />
    Radix UI · Lucide React · Framer Motion · Sonner
    <br /><br />
    ApexCharts · FullCalendar · dnd-kit · Swiper
  </kbd>
</p>

Outras dependências da interface incluem Axios, React Icons, React DnD, AOS, Flatpickr e bibliotecas de componentes e utilitários. As versões estão declaradas em [`package.json`](./package.json).

## Parceiros

A Topic foi desenvolvida a partir de um desafio proposto pela **Pague Menos**, com participação de **Amontada Valley** e **Ninna Hub**.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://github.com/Amontada-Valley-Codes.png?size=180" alt="Amontada Valley" width="120" />
      <br /><strong>Amontada Valley</strong>
    </td>
    <td align="center" width="33%">
      <img src="./public/logo-nina-light.png" alt="Ninna Hub" width="150" />
      <br /><strong>Ninna Hub</strong>
    </td>
    <td align="center" width="33%">
      <img src="./public/logo_pague_menos.png" alt="Pague Menos" width="150" />
      <br /><strong>Pague Menos</strong>
    </td>
  </tr>
</table>

## Equipe

Colaboradores humanos listados na página de contribuições do [repositório no GitHub](https://github.com/Amontada-Valley-Codes/plataforma-inovacao-squad03-front-end/graphs/contributors). Os nomes são os informados nos perfis públicos; quando o perfil não informa nome, usamos o usuário do GitHub.

<table>
  <tr>
    <td align="center" width="16.66%">
      <img src="https://github.com/SamuelMelo08.png?size=180" width="130" height="130" alt="Foto de Samuel Melo" />
      <br /><strong>Samuel Melo</strong>
      <br /><a href="https://github.com/SamuelMelo08">GitHub</a>
    </td>
    <td align="center" width="16.66%">
      <img src="https://github.com/DanielVerissimo1.png?size=180" width="130" height="130" alt="Foto de Daniel Verissimo" />
      <br /><strong>Daniel Verissimo</strong>
      <br /><a href="https://github.com/DanielVerissimo1">GitHub</a>
      · <a href="https://br.linkedin.com/in/daniel-verissimo">LinkedIn</a>
    </td>
    <td align="center" width="16.66%">
      <img src="https://github.com/Dev-Giovanna.png?size=180" width="130" height="130" alt="Foto de Dev-Giovanna" />
      <br /><strong>Dev-Giovanna</strong>
      <br /><a href="https://github.com/Dev-Giovanna">GitHub</a>
    </td>
    <td align="center" width="16.66%">
      <img src="https://github.com/Iankev3.png?size=180" width="130" height="130" alt="Foto de Iankev3" />
      <br /><strong>Iankev3</strong>
      <br /><a href="https://github.com/Iankev3">GitHub</a>
    </td>
    <td align="center" width="16.66%">
      <img src="https://github.com/andressaskm.png?size=180" width="130" height="130" alt="Foto de Andressa Soares" />
      <br /><strong>Andressa Soares</strong>
      <br /><a href="https://github.com/andressaskm">GitHub</a>
    </td>
    <td align="center" width="16.66%">
      <img src="https://github.com/Davi-santos16.png?size=180" width="130" height="130" alt="Foto de Davi Castro" />
      <br /><strong>Davi Castro</strong>
      <br /><a href="https://github.com/Davi-santos16">GitHub</a>
      · <a href="https://www.linkedin.com/in/davicastro213/">LinkedIn</a>
    </td>
  </tr>
</table>

---

<p align="center">
  Topic — conectando empresas, startups e oportunidades de inovação.
</p>

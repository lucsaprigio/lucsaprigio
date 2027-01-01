<h1 align="center">Lucas Aprigio 👋</h1>

<p align="center">
  Engenheiro de Software • Delphi • Go • TypeScript • Node.js • IA aplicada a desenvolvimento e QA
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=lucsaprigio&color=0e75b6&style=flat" alt="profile views" />
</p>

---

## 🚀 Sobre mim

Engenheiro de Software com foco em sistemas corporativos e integrações financeiras. Trabalho com **Delphi** para sistemas legados e novos, **Go** e **NestJS** para APIs robustas e de alta performance, **React** e **Electron** para aplicações web e desktop, e **React Native/Expo** para mobile. Tenho experiência sólida em integrações com APIs bancárias (Sicredi e Sicoob) e sistemas ERP. Também já desenvolvi em **Java com Spring Boot** uma aplicação de organização de XML, utilizando **JasperReports** para impressão de relatórios, **JWT** para autenticação e **RabbitMQ** para filas e envio por e-mail de XMLs compactados.

Hoje também desenvolvo ferramentas com **IA para desenvolvimento e QA**: criei um servidor **MCP** que testa APIs, sites e sistemas desktop, e o **Dev Agents**, app desktop que reúne agentes, repositórios e chamadas no mesmo lugar.

---

## 💡 Projetos em destaque

### 🤖 Dev Agents
App desktop para Windows e Mac que reúne em uma janela as conversas com o Claude Code por projeto, as chamadas da equipe, branches, diffs, terminal e base de conhecimento. As sessões também podem ser acompanhadas e aprovadas pelo celular, na mesma rede.

**Stack:** Electron, React 19, TypeScript, Vite, Tailwind CSS, Zustand, Radix UI, Monaco Editor, xterm.js, Claude Agent SDK e MCP.

Inclui uma central de aprendizado em **Python** (scikit-learn e pandas), treinada com o histórico de chamadas para estimar prazo e indicar chamadas parecidas e arquivos que devem mudar.

### 🧪 QA com agentes de IA
Servidor MCP que já vem no Dev Agents e também funciona em outros clientes MCP. O trabalho é dividido entre dois agentes:

- **Analista:** lê o pedido e o diff e escreve a demanda de teste, com critérios verificáveis.
- **QA:** executa a demanda e fecha com um relatório. Ela só é aprovada se todos os critérios foram testados e passaram.

O que ele testa:

- **APIs:** chamadas HTTP com tempo de resposta medido, e geração de collections do Postman e arquivos `.http`.
- **Web:** navegação em um Chrome próprio, com Playwright.
- **Desktop:** sistemas Windows (Delphi/VCL) operados pela tela, sem tomar o mouse de quem está usando a máquina.
- **Banco:** conferência no SQL Server, somente leitura.

**Stack:** Node.js, JavaScript, MCP SDK, Playwright, SQL Server, Zod e C# (agente de desktop).

### 🏷️ Sistema de criação de etiquetas com IA
Sistema desktop para a indústria de etiquetas, desenvolvido em equipe, com geração de texto e imagem por IA, fichas técnicas, precificação e relatórios em PDF.

**Stack:** NestJS, Prisma, SQL Server, Socket.IO, React 19, Electron, TanStack Query, Tailwind CSS, APIs do Gemini e da OpenAI, Jest, e Go com SQLite no painel de uso.

---

## 🛠️ Stack Tecnológico

### Backend & Desktop
![Delphi](https://img.shields.io/badge/Delphi-XE7%2B-EE1F35?style=for-the-badge&logo=delphi&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

### Web, Mobile & Desktop
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

### Node & Frameworks
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)

### IA & Agentes
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Claude Agent SDK](https://img.shields.io/badge/Claude%20Agent%20SDK-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

### QA & Testes
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Node Test Runner](https://img.shields.io/badge/Node%20Test%20Runner-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

### Relatórios, Auth & Mensageria
![JasperReports](https://img.shields.io/badge/JasperReports-CC0000?style=for-the-badge&logo=jasperreports&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)

### Integrações Financeiras
![Sicredi](https://img.shields.io/badge/API%20Sicredi-009B3A?style=for-the-badge)
![Sicoob](https://img.shields.io/badge/API%20Sicoob-003087?style=for-the-badge)

### Ferramentas
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## 📊 Estatísticas

<p align="center">
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=lucsaprigio&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true"/>
  <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lucsaprigio&layout=compact&langs_count=7&theme=tokyonight"/>
</p>

---

## 🐍 Contribuições

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lucsaprigio/lucsaprigio/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lucsaprigio/lucsaprigio/output/github-contribution-grid-snake.svg">
    <img alt="snake animation" src="https://raw.githubusercontent.com/lucsaprigio/lucsaprigio/output/github-contribution-grid-snake.svg">
  </picture>
</p>

---

## 📫 Contato

<p align="center">
  <a href="mailto:lucas.zxcs1@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://linkedin.com/in/lucsaprigio" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>

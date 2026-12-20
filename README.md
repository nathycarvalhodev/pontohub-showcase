[Português](README.md) | [English](README.en.md)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,50:2563eb,100:7c3aed&height=220&section=header&text=PontoHub&fontSize=72&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Gest%C3%A3o%20completa%20de%20projetos%2C%20clientes%20e%20opera%C3%A7%C3%A3o%20com%20automa%C3%A7%C3%A3o%20e%20IA&descAlignY=58&descSize=17" width="100%" alt="PontoHub" />

![Print do sistema](print.png)


<br />

**Um sistema só para cuidar da empresa inteira: do primeiro contato com o cliente até a entrega, o financeiro, o jurídico e o time.**

<br />

<a href="https://nathycarvalhodev.github.io/pontohub/"><img src="https://img.shields.io/badge/%E2%96%B6%20TESTAR%20AGORA-abrir%20a%20demonstra%C3%A7%C3%A3o-7c3aed?style=for-the-badge" alt="Testar agora" /></a>

<br /><br />

<img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/API%20REST-2563eb?style=flat-square" alt="API REST" />
<img src="https://img.shields.io/badge/N8N-automa%C3%A7%C3%B5es-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="N8N" />
<img src="https://img.shields.io/badge/IA-LLM%20em%20produ%C3%A7%C3%A3o-7c3aed?style=flat-square" alt="IA" />
<img src="https://img.shields.io/badge/76-p%C3%A1ginas-1e3a8a?style=flat-square" alt="76 páginas" />

</div>

---

## 📖 Índice

1. [O que é o PontoHub](#-o-que-é-o-pontohub)
2. [Para quem ele foi feito](#-para-quem-ele-foi-feito)
3. [O problema que ele resolve](#-o-problema-que-ele-resolve)
4. [Galeria de telas](#-galeria-de-telas)
5. [Mapa das áreas](#️-mapa-das-áreas)
6. [Funcionalidades detalhadas por área](#-funcionalidades-detalhadas-por-área)
7. [Fluxos passo a passo](#-fluxos-passo-a-passo)
8. [Resultados e impacto](#-resultados-e-impacto)
9. [Stack e tecnologias](#-stack-e-tecnologias)
10. [Arquitetura em linguagem simples](#️-arquitetura-em-linguagem-simples)
11. [Meu papel no projeto](#-meu-papel-no-projeto)
12. [Como testar](#-como-testar)
13. [Observações honestas](#-observações-honestas)
14. [Sobre mim](#-sobre-mim)

---

## 🎯 O que é o PontoHub

Oi! Eu sou a Nathália Carvalho, engenheira de software e desenvolvedora fullstack júnior, e este é o PontoHub, o sistema que eu construí e evoluí liderando a equipe de automação e IA na Territorialize, entre agosto de 2025 e maio de 2026.

Pensa numa empresa que vende projetos de tecnologia e automação para vários clientes ao mesmo tempo. Ela precisa vender, montar proposta, assinar contrato, tocar o projeto, cobrar, pagar o time, cuidar do jurídico e ainda não perder nenhum prazo. Normalmente isso fica espalhado em planilha, WhatsApp, e-mail, bloco de notas e na cabeça das pessoas.

O PontoHub junta tudo isso num lugar só. Ele tem **76 páginas** organizadas por área da empresa, e cada área conversa com a outra. O lead que o comercial cadastra vira proposta, a proposta aprovada vira contrato, o contrato assinado vira projeto, o projeto gera demandas para o time, as demandas geram entregas, e o financeiro enxerga o dinheiro entrando e saindo de cada cliente. No meio do caminho, automações e IA avisam as pessoas certas na hora certa, pelo sistema e pelo WhatsApp.

> 💡 **Em uma frase:** o PontoHub é o sistema operacional da empresa. Se aconteceu alguma coisa importante, está registrado nele.

## 👥 Para quem ele foi feito

| Perfil | O que essa pessoa faz no PontoHub |
|---|---|
| 💼 **Comercial** | Cadastra leads, move negociações no funil, monta propostas, acompanha metas e comissões |
| 🧑‍💻 **Desenvolvedores e designers** | Recebem demandas, trabalham em sprints, atualizam o andamento dos projetos |
| 🗂️ **Gestores de projeto** | Acompanham prazos, fases, riscos e a carga de trabalho do time |
| 💰 **Financeiro** | Controla receitas, parcelas, folha de pagamento, bonificações e pendências |
| ⚖️ **Jurídico** | Acompanha contratos de clientes e demandas jurídicas internas |
| 🌱 **Gestão de pessoas** | Cuida de competências, avaliações, folha e visão do time |
| 📈 **Diretoria** | Vê dashboards executivos, relatórios, QBR e planejamento trimestral |
| 🤝 **Sucesso do cliente** | Acompanha a saúde da relação com cada cliente depois da entrega |
| 🙋 **Cliente final** | Recebe formulários de atualização, feedback e propostas para aprovar |

Cada perfil entra com seu login e enxerga só o que faz sentido para o seu papel. Isso é controlado por permissões por função, como admin, gestor, desenvolvedor, designer, financeiro e gestor comercial.

## 😖 O problema que ele resolve

Antes de um sistema assim, o dia a dia costuma ser mais ou menos este:

- ❌ O comercial fecha uma venda no WhatsApp e o time técnico só descobre dias depois.
- ❌ A proposta fica numa versão perdida no e-mail e ninguém sabe qual vale.
- ❌ O prazo do projeto está numa planilha que só uma pessoa atualiza.
- ❌ O financeiro não sabe qual cliente já pagou e qual está atrasado.
- ❌ O contrato assinado fica numa pasta que ninguém encontra.
- ❌ A diretoria pergunta "como estamos?" e cada área responde uma coisa diferente.

O PontoHub resolve isso colocando **uma fonte única de verdade**. Todo mundo olha para os mesmos dados, cada mudança fica registrada com data e responsável, e as automações cuidam dos avisos que antes dependiam de alguém lembrar de avisar.

## 📸 Galeria de telas

Antes de entrar nos detalhes, veja o sistema funcionando. Todas as telas abaixo usam **dados de exemplo**, criados só para a demonstração. Nenhum dado real de cliente aparece aqui.

### 🏠 Dashboard: o resumo do dia em uma tela só

![Dashboard do PontoHub com demandas, projetos ativos, leads, pipeline, alertas de prazos e atalhos rápidos](print.png)

*Legenda: ao entrar, a pessoa já enxerga suas demandas pendentes, os projetos ativos, os leads em andamento e o valor do pipeline comercial. Do lado direito, os alertas mostram o que está atrasado e pede atenção primeiro. Embaixo ficam os atalhos para criar demanda, lead, projeto ou evento sem caçar menu. É a tela que responde "o que eu preciso fazer hoje?" logo de manhã.*

Repare que o menu da esquerda já conta a história do sistema: geral, executivo e estratégico, comercial e as outras áreas da empresa, tudo no mesmo lugar.

### ✅ Demandas: nenhuma tarefa fica perdida

![Gestão de Demandas do PontoHub em quadro kanban, com colunas de parada, backlog, a fazer, em progresso e em revisão](demandas.png)

*Legenda: cada demanda é um cartão com projeto ligado, prazo e responsável. Os cartões andam pelas colunas do kanban, de "A Fazer" até "Em Revisão", e dá para trocar para a visão em lista quando a pessoa prefere enxergar tudo de uma vez. No topo ficam a busca, os filtros, o alerta de alta prioridade, as atrasadas e os botões de aviso por WhatsApp e de revisão de duplicadas.*

É aqui que o trabalho do dia a dia ganha dono e prazo. Se algo trava, a demanda vai para a coluna de parada com o motivo registrado, em vez de sumir numa conversa.

### 📁 Projetos: cada entrega com fase, progresso e prazo

![Tela de Projetos do PontoHub com cartões de projetos de exemplo, status, prioridade, barra de progresso, prazo e gestor responsável](projetos.png)

*Legenda: cada projeto vira um cartão com cliente, status, prioridade, barra de progresso, período, dias restantes e gestor responsável. As abas do topo separam projetos, fases ativas, QA, solicitações, plataformas, documentos e cancelados. A busca e os filtros por fase ajudam a achar qualquer entrega com rapidez, mesmo com muitos projetos rodando ao mesmo tempo.*

Juntando as três telas, dá para ver a lógica do PontoHub: o dashboard mostra o panorama, os projetos mostram as entregas e as demandas mostram o trabalho de cada pessoa. Nas próximas seções eu explico cada área com calma.

## 🗺️ Mapa das áreas

| Área | Páginas principais | Para que serve |
|---|---|---|
| 🏠 **Início e dashboards** | Dashboard, Minha Gestão, Executivo, Dashboard Executivo | Visão do dia, alertas, indicadores e atalhos |
| 📁 **Projetos** | Projetos, Gestão de Projetos, Projetos Internos, Portfólio, Roadmap, Sprints | Acompanhar cada entrega do início ao fim |
| ✅ **Demandas** | Demandas, Meu Dev | Organizar o trabalho em kanban e lista |
| 🤝 **Clientes** | Clientes, Sucesso do Cliente, Financeiro de Clientes, Contratos de Clientes | Histórico completo de cada cliente |
| 💼 **Comercial** | Comercial, Meu Comercial, Dashboard Comercial, Time Comercial, Gestão de Propostas, Gerador de Propostas | Funil de vendas, propostas, metas e comissões |
| 💰 **Financeiro** | Financeiro, Folha de Pagamento, Solicitações de Plataformas | Receitas, despesas, parcelas e pagamentos |
| 👥 **Pessoas** | Equipe, Pessoas, Visão de Pessoas, Competências, Gestão do Time Tech | Time, habilidades e avaliações |
| ⚖️ **Jurídico** | Jurídico, Jurídico Interno, Contratos de Clientes | Contratos e demandas legais |
| 🤖 **Automações e IA** | Editor de IA, Prompts, Laboratório, Diagnóstico, Fluxogramas, Jornadas | IA aplicada ao trabalho real da empresa |
| 📣 **Marketing com IA** | Marketing, Roteiro, Pitch, Social, Design, Ferramentas de Crescimento | Conteúdo e crescimento com ajuda de IA |
| 📅 **Eventos e comunicação** | Eventos, Notificações, Relatórios de WhatsApp, Tickets de Suporte | Agenda, avisos e suporte interno |
| 📚 **Conhecimento** | Documentos, Glossário, Soluções por Segmento, Auditorias | Wiki interna e padronização |
| ⚙️ **Administração** | Configurações, Permissões, Configuração de Tipos de Projeto, Planejamento Trimestral, QBR, Relatórios Executivos | Controle de acesso e visão estratégica |

## ✨ Funcionalidades detalhadas por área

### 🏠 Início e dashboards

A primeira tela que a pessoa vê já responde as perguntas mais importantes do dia.

- 👋 Saudação personalizada com o resumo do seu trabalho.
- 📌 Suas demandas pendentes e o que está atrasado.
- 🚨 Alertas de prazos, pagamentos pendentes e leads em risco.
- 📊 Indicadores de projetos, comercial e financeiro em cartões.
- 🔔 Notificações recentes e atividade da equipe.
- ⚡ Ações rápidas para criar demanda, lead, projeto ou evento sem caçar menu.
- 📈 Dashboard executivo com projetos pausados, prazos gerais, MVPs concluídos e carga do time, inclusive em versão para imprimir.

### 📁 Projetos

O coração do sistema. Cada projeto tem dono, cliente, fase, prazo e histórico.

- 🗂️ Lista e visão de gestão de todos os projetos, com filtros por status, cliente e responsável.
- 🔄 Fases do projeto com insights por etapa, para saber onde as coisas travam.
- 🛣️ **Roadmap** visual do que vem pela frente.
- 🏃 **Sprints** para organizar o trabalho em ciclos curtos.
- 🏠 **Projetos internos**, para as iniciativas da própria empresa.
- 🎨 **Portfólio**, para apresentar os trabalhos concluídos.
- 🧩 Tipos de projeto configuráveis, porque nem todo projeto segue o mesmo fluxo.
- 🔍 Auditorias de projetos, com relatório personalizado e aviso aos responsáveis.

### ✅ Demandas

Demanda é cada tarefa que precisa ser feita. Aqui ela nunca fica perdida.

- 🃏 **Kanban** com arrastar e soltar entre as colunas de status.
- 📋 **Visão em lista** para quem prefere enxergar tudo de uma vez.
- ➕ Criação rápida com responsável, prazo, prioridade e projeto ligado.
- ⏸️ Registro de motivo de parada quando algo trava, para o gestor entender o porquê.
- 🎉 Modal de conclusão e notificação automática para quem pediu.
- 🔁 Detecção de demandas duplicadas antes de criar trabalho repetido.
- 🧑‍💻 **Meu Dev**, a tela pessoal do desenvolvedor com o que é dele.

### 🤝 Clientes e sucesso do cliente

- 👤 Cadastro completo de clientes com histórico de projetos, contratos e financeiro.
- 💚 **Sucesso do cliente**, para acompanhar a saúde da relação depois da entrega.
- 💳 Financeiro por cliente, mostrando o que foi contratado, pago e o que está pendente.
- 📝 Formulário público de atualização para o próprio cliente preencher, com link protegido por token.
- ⭐ Formulário de feedback de gestão para ouvir o cliente de forma estruturada.

### 💼 Comercial

Esta é uma das áreas mais completas, porque vender bem precisa de processo.

- 🎯 **Funil de leads** em kanban e em tabela, com arrastar e soltar entre etapas.
- 🤝 **Funil de negociações** com cartões detalhados de cada oportunidade.
- 👤 Ficha completa do lead: linha do tempo, observações, anexos, propostas, contratos, demandas, eventos e próxima ação.
- 📥 Importação de leads em lote, com histórico de importações.
- 🔁 Encontro e revisão de leads duplicados, com histórico das decisões.
- 🧊 Visão de leads frios e alertas de leads em risco ou sem solicitação.
- 📅 Calendário comercial e registro de atividades, com edição e lembretes.
- 📄 **Gestão de propostas** e **gerador de propostas**, incluindo propostas em análise.
- ✍️ Solicitação de contrato direto da negociação, com upload do contrato assinado.
- 🎯 Metas do mês, funil de vendas em gráfico, performance por pessoa e ritmo de vendas.
- 💸 Comissões com projeção, auditoria e visão detalhada por vendedor.
- 🏆 Meu desempenho, para cada pessoa comercial ver seus próprios números.
- 📚 Base de conhecimento, scripts de venda e soluções por segmento.
- 📉 Análise de negociações perdidas, com motivo da perda registrado.
- 🩺 Gerador de diagnóstico para o cliente, com mapa de soluções e relatório.
- 📊 Relatório executivo semanal do comercial.

### 💰 Financeiro

- 📊 Dashboard financeiro com gráficos de receita e despesa.
- 🧾 Transações, planos de pagamento e parcelas com detalhe de cada uma.
- 📅 Pagamentos mensais e pagamentos únicos, separados para não confundir.
- ⏳ Kanban de pendências financeiras e alerta de pagamentos pendentes.
- 👥 **Folha de pagamento** do time, com bonificações e comissões.
- 🚗 Controle de deslocamentos e reembolsos.
- 🖥️ **Solicitações de plataformas**, para pedir acesso a ferramentas pagas com aprovação registrada. É por este menu que você também pode pedir acesso na demonstração.

### 👥 Pessoas e competências

- 👥 Cadastro da equipe com função e permissões de cada pessoa.
- 👀 Visão de pessoas para gestores acompanharem o time.
- 🧠 **Competências**: catálogo de habilidades, mapa de calor do time, especialistas por tema, lacunas críticas e evolução ao longo do tempo.
- 📈 Comparação de perfis e próximas avaliações.
- 🛠️ Gestão do time tech e do time comercial, cada um com sua visão.

### ⚖️ Jurídico

- 📜 Contratos de clientes com status, prazos e documentos anexados.
- 🏛️ Jurídico interno para as demandas legais da própria empresa.
- 🔔 Avisos automáticos quando um contrato é solicitado ou fica aguardando assinatura.

### 🤖 Automações, WhatsApp e integrações Google

Aqui mora a parte que eu mais gosto, porque foi onde eu liderei a equipe.

- 💬 **WhatsApp integrado**: avisos de conclusão de demanda, lembretes de evento, notificação de contrato e relatórios de mensagens.
- 📧 **Integrações Google**: login com conta Google e conexão com os serviços do Google usados no dia a dia da empresa.
- 🔗 **Automações com N8N**: fluxos que ligam o PontoHub a outras ferramentas, movem dados entre sistemas e disparam mensagens sem ninguém precisar copiar e colar.
- 🔔 Notificações dentro do sistema para tudo que é importante, com central própria.
- 🎫 Tickets de suporte internos, com assistente virtual ajudando a abrir o chamado certo.

### 🧠 Inteligência artificial aplicada

IA aqui não é enfeite. Ela trabalha dentro do fluxo real da empresa.

- ✏️ **Editor de IA** com painéis de análise, estilos e histórico de versões do texto.
- 📄 **Análise de documentos por IA**, para resumir e extrair o que importa de arquivos longos.
- 🎬 **Análise de vídeo por IA**, para tirar insights de gravações de reunião.
- 🗂️ **Biblioteca de prompts**, para o time reutilizar os comandos que funcionam.
- 🧪 **Laboratório**, espaço para testar ideias novas de automação e IA.
- 🩺 **Diagnóstico inteligente** do cliente, com radar, mapa de dores e relatório de soluções.
- 🔀 **Fluxogramas interativos** e **jornadas**, para desenhar processos e enxergar gargalos.
- 🤖 **Assistente virtual** dentro do sistema para tirar dúvidas e abrir tickets.

### 📣 Marketing e crescimento com IA

- 📝 **Roteiro de IA** para vídeos e conteúdos.
- 🎤 **Pitch de IA** para montar apresentações de venda.
- 📱 **Social de IA** para redes sociais.
- 🎨 **Design de IA** e produtos de design.
- 🚀 **Ferramentas de crescimento**, incluindo idioma, fala e gestão de pessoas com apoio de IA.
- 🎓 Experiência PontoHome, página de apresentação da empresa e dos serviços.

### 📅 Eventos, documentos e conhecimento

- 📅 Eventos com criação, edição, detalhe, gravações e aviso aos participantes pelo WhatsApp. Tem até página pública de eventos.
- 📚 Documentos com pastas, editor de notas, links salvos e referências visuais, como uma wiki interna.
- 📖 Glossário global para todo mundo falar a mesma língua.
- 🧭 Soluções por segmento de mercado, para o comercial vender com repertório.
- 🔎 Auditorias gerais com itens acompanhados e responsáveis avisados.

### ⚙️ Administração e estratégia

- 🔐 Permissões de visualização por função, para cada pessoa ver só o que deve.
- ⚙️ Configurações gerais do sistema e dos tipos de projeto.
- 🗓️ Planejamento trimestral da empresa.
- 📊 QBR, a revisão trimestral de resultados com indicadores.
- 📑 Relatórios executivos para a diretoria decidir com dado, não com achismo.
- 🌙 Tema claro e escuro, porque ninguém merece tela branca de madrugada.

## 🔄 Fluxos passo a passo

### 1️⃣ Uma demanda virando projeto

1. Alguém identifica uma necessidade e cria uma **demanda** com descrição, responsável e prazo.
2. A demanda entra no **kanban** e o responsável é avisado.
3. Se for algo maior, a demanda vira **solicitação de projeto** e entra para análise da gestão.
4. Aprovada, nasce o **projeto** com cliente, fase inicial, equipe e prazos.
5. O projeto é quebrado em **sprints** e novas demandas menores para cada pessoa.
6. Cada demanda concluída notifica quem pediu, e o andamento aparece no dashboard.
7. No fim, o projeto entra para o **portfólio** e para a auditoria de qualidade.

### 2️⃣ Uma proposta comercial do lead ao contrato

1. O lead chega e é cadastrado no **funil comercial**, ou importado em lote.
2. O vendedor registra atividades, reuniões e a **próxima ação** na ficha do lead.
3. Com o diagnóstico pronto, ele usa o **gerador de propostas** para montar a proposta.
4. A proposta fica **em análise**, com status visível para todo o comercial.
5. Cliente aprovou? O vendedor **solicita o contrato** direto da negociação.
6. O jurídico recebe o aviso, o contrato é assinado e o arquivo volta para o sistema.
7. A venda gera **comissão** calculada, **parcelas** no financeiro e um **projeto** novo para o time técnico. Tudo ligado, sem redigitar nada.

### 3️⃣ Uma automação trabalhando sozinha

1. Algo acontece no PontoHub, por exemplo uma demanda é concluída.
2. O sistema dispara um evento para o **fluxo de automação no N8N**.
3. O fluxo decide quem precisa saber e monta a mensagem.
4. A pessoa recebe o aviso no **WhatsApp** e também na central de notificações.
5. Se for reunião, o evento já está na agenda com os participantes avisados.
6. Tudo fica registrado, então dá para auditar o que foi enviado e quando.

### 4️⃣ IA ajudando no trabalho real

1. A pessoa abre o **editor de IA** ou a análise de documento.
2. Ela cola o texto ou envia o arquivo, e a IA devolve análise, resumo ou versão melhorada.
3. Os **prompts** bons ficam salvos na biblioteca para o time inteiro reutilizar.
4. No comercial, a IA ajuda no **diagnóstico do cliente** e no relatório de soluções.
5. No marketing, a IA apoia **roteiro, pitch, social e design**.
6. A pessoa sempre revisa antes de usar. A IA acelera, quem decide é gente.

## 🌟 Resultados e impacto

Eu não vou inventar um número bonito para esta seção. O impacto do PontoHub aparece no jeito de trabalhar da empresa, e é isso que dá para afirmar com honestidade:

| Antes, com tudo espalhado | Com o PontoHub |
|---|---|
| A demanda era pedida no WhatsApp ou no corredor e se perdia | ✅ **A demanda não se perde.** Ela nasce como cartão com responsável, prazo, prioridade e projeto ligado, anda pelo kanban e avisa quem pediu quando é concluída |
| Projeto numa planilha, cliente num caderno, proposta no e-mail e cobrança em outra planilha | ✅ **Projeto, cliente, comercial e financeiro moram no mesmo lugar.** O lead vira proposta, a proposta vira contrato, o contrato vira projeto e as parcelas aparecem no financeiro, sem redigitar a mesma informação em cada área |
| Cada área respondia "como estamos?" com uma versão diferente da verdade | ✅ **Todo mundo olha para os mesmos dados.** Dashboard, alertas de prazo e relatórios executivos mostram a mesma operação para o time, para os gestores e para a diretoria |
| Avisos e lembretes dependiam de alguém lembrar de avisar | ✅ **As automações trabalham na operação.** Fluxos no N8N e avisos por WhatsApp e pela central de notificações chamam a pessoa certa na hora certa, quando uma demanda é concluída, um contrato é solicitado ou um evento se aproxima |
| Texto, documento e diagnóstico eram feitos do zero, toda vez | ✅ **A IA trabalha dentro do fluxo real.** Editor de IA, análise de documentos e de vídeo, biblioteca de prompts, diagnóstico do cliente e apoio em roteiro, pitch, social e design aceleram o trabalho, com a pessoa sempre revisando antes de usar |

Na prática, o resultado é uma operação que se enxerga: o comercial sabe o que vendeu, o time técnico sabe o que precisa entregar, o financeiro sabe o que entra e o que sai, o jurídico sabe o que falta assinar e a diretoria decide olhando para o mesmo painel que todo mundo usa. Menos retrabalho, menos informação perdida e menos dependência da memória de uma pessoa só.

> 💡 Se você quiser conferir esse impacto com os próprios olhos, abra a [demonstração](#-como-testar) e passe pelo dashboard, pelas demandas e pelos projetos. O que está descrito aqui é o que você vai ver clicando.

## 🧰 Stack e tecnologias

| Camada | Tecnologia | Para que eu usei |
|---|---|---|
| 🎨 Interface | **React 18** com **TypeScript** | Telas rápidas, componentes reutilizáveis e código com tipo seguro |
| ⚡ Build | **Vite** | Desenvolvimento ágil e build otimizado |
| 💅 Estilo | **Tailwind CSS** com componentes acessíveis | Visual consistente em azul e roxo, tema claro e escuro |
| 🧭 Rotas | **React Router** | Navegação entre as 76 páginas com rotas protegidas por permissão |
| 🔄 Dados na tela | **React Query** | Cache, atualização e estado das consultas sem gambiarra |
| 📝 Formulários | **React Hook Form** com **Zod** | Validação clara antes de salvar qualquer coisa |
| 📊 Gráficos | **Recharts** | Dashboards comerciais, financeiros e executivos |
| 🃏 Arrastar e soltar | **dnd-kit** | Kanbans de demandas, leads e negociações |
| 🔀 Fluxogramas | **React Flow** | Desenho interativo de processos e jornadas |
| 🗄️ Banco de dados | **PostgreSQL** | Dados relacionais da empresa com integridade |
| 🔌 Comunicação | **API REST** | Front-end conversando com o back-end de forma padronizada |
| 🔐 Acesso | Autenticação com login e permissões por função | Cada perfil enxerga só o que deve |
| 🤖 Automações | **N8N** | Fluxos entre sistemas, avisos e integrações |
| 🧠 IA | **LLM em produção** | Análise de texto, documento e vídeo, diagnóstico e conteúdo |
| 💬 Mensagens | **WhatsApp** | Notificações para equipe e clientes |
| 🔗 Integrações | **Google** | Login e serviços do Google no fluxo de trabalho |
| 📄 Documentos | Geração de PDF e planilhas | Propostas, relatórios e exportações |

## 🏗️ Arquitetura em linguagem simples

Pensa no PontoHub como uma casa bem organizada:

```text
┌─────────────────────────────────────────────────────────────┐
│  🖥️  TELAS (React + TypeScript + Tailwind)                  │
│  76 páginas por área: projetos, comercial, financeiro...    │
└──────────────────────────┬──────────────────────────────────┘
                           │  API REST
┌──────────────────────────▼──────────────────────────────────┐
│  ⚙️  REGRAS E ACESSO                                        │
│  Login, permissões por função, validações                   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  🗄️  BANCO DE DADOS (PostgreSQL)                            │
│  Clientes, projetos, demandas, contratos, financeiro...     │
└──────┬───────────────────┬───────────────────┬──────────────┘
       │                   │                   │
┌──────▼──────┐    ┌───────▼───────┐   ┌───────▼────────┐
│ 🤖 N8N      │    │ 🧠 IA (LLM)   │   │ 💬 WhatsApp e  │
│ automações  │    │ análises e    │   │ 🔗 Google      │
│ e avisos    │    │ conteúdo      │   │ integrações    │
└─────────────┘    └───────────────┘   └────────────────┘
```

- A **tela** só cuida de mostrar e coletar informação bonita e rápida.
- A **API** é a ponte padronizada entre a tela e os dados.
- O **banco PostgreSQL** guarda tudo com relação entre as coisas: projeto ligado ao cliente, parcela ligada ao contrato, demanda ligada ao responsável.
- As **automações e a IA** ficam ao redor, reagindo ao que acontece e ajudando as pessoas sem travar o sistema principal.

## 👩‍💻 Meu papel no projeto

Eu sou engenheira de software e desenvolvedora fullstack júnior e, na Territorialize, de agosto de 2025 a maio de 2026, eu **liderei a equipe júnior de automação e IA**. No PontoHub, meu trabalho foi:

- 🧭 Levantar com cada área o que precisava sair da planilha e entrar no sistema.
- 🎨 Construir e evoluir telas em React e TypeScript, do dashboard ao funil comercial.
- 🔌 Ligar o front-end à API REST e modelar os dados no PostgreSQL.
- 🤖 Criar fluxos de automação no N8N, incluindo avisos por WhatsApp.
- 🧠 Colocar IA com LLM para trabalhar em produção, em análise, diagnóstico e conteúdo.
- 👥 Orientar a equipe júnior, revisar entregas e organizar prioridades.
- 🔐 Cuidar de permissões por função, para cada área ver só o que deve.

Sou júnior e falo isso com orgulho e honestidade. Ao mesmo tempo, automação e IA em produção é a área em que eu tenho experiência prática avançada, porque foi exatamente o que eu fiz todos os dias nesse período.

## ▶️ Como testar

A forma mais fácil é abrir a demonstração pública:

### 👉 [https://nathycarvalhodev.github.io/pontohub/](https://nathycarvalhodev.github.io/pontohub/)

1. Abra o link acima. A demonstração já vem com **dados de exemplo**, então você pode clicar sem medo.
2. Passe pelo **dashboard** para ver o resumo do dia e os alertas.
3. Entre em **Projetos** e **Demandas** e arraste um cartão no kanban.
4. Visite o **Comercial** e abra a ficha de um lead para ver a linha do tempo completa.
5. Dê uma olhada no **Financeiro**, nas **Competências** e no **Editor de IA**.
6. Quer pedir acesso a alguma plataforma ou falar comigo sobre o sistema? Use o menu **Plataformas**, em Solicitações de Plataformas, dentro da própria demonstração.

> 🔒 Os dados da demonstração são fictícios e servem só para você conhecer o sistema. Nenhum dado real de cliente está publicado aqui.

Para rodar o código localmente:

```bash
git clone https://github.com/nathycarvalhodev/pontohub.git
cd pontohub
npm install
npm run dev
```

Depois abra o endereço que o Vite mostrar no terminal. Para gerar a versão de produção, use `npm run build`.

## 📌 Observações honestas

- 🌱 Este é um projeto real de trabalho, evoluído ao longo de meses com pedidos de várias áreas. Ele cresceu organicamente, e isso aparece no tamanho: são 76 páginas.
- 🧪 A demonstração pública usa dados de exemplo. Algumas integrações que dependem de chaves privadas, como envios reais de WhatsApp e chamadas de IA em produção, ficam desativadas na versão pública por segurança.
- 🔐 Nenhuma senha, chave ou dado real de cliente faz parte deste repositório público.
- 🛠️ Como todo sistema vivo, sempre há o que melhorar: testes automatizados mais amplos, refinamento de performance em telas muito grandes e documentação interna ainda maior estão na minha lista.
- 📊 Eu não vou inventar número bonito aqui. O que eu posso afirmar é o que você mesmo pode ver clicando na demonstração e lendo o código.

## 🙋 Sobre mim

<div align="center">

**Nathália Carvalho de Albuquerque**

Desenvolvedora Fullstack, Automação, IA e Dados

Professora de Biologia e Ciências, licenciada pela UERJ, estudante de Engenharia de Software

<br />

<a href="https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque"><img src="https://img.shields.io/badge/LinkedIn-conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/nathycarvalhodev"><img src="https://img.shields.io/badge/GitHub-nathycarvalhodev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="mailto:nathycarvalhoflu@gmail.com"><img src="https://img.shields.io/badge/E--mail-nathycarvalhoflu@gmail.com-7c3aed?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>

</div>

<br />

Se você chegou até aqui, obrigada pela visita. 💙💜

O PontoHub me ensinou que sistema bom não é o que tem mais tela, é o que faz a empresa inteira enxergar a mesma verdade e trabalhar sem retrabalho. Se quiser conversar sobre automação, IA em produção ou sobre como eu posso ajudar o seu time, me chama no LinkedIn ou pelo menu Plataformas da demonstração.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:2563eb,100:1e3a8a&height=110&section=footer" width="100%" alt="" />

**PontoHub, feito com código, automação e IA pela Nathália Carvalho**

</div>

# MediSync

### Sistema de agendamento e comunicação médica

O **MediSync** é um projeto acadêmico do curso de **Tecnologia em Sistemas para Internet da FATEC Rubens Lara**, desenvolvido para reunir agenda, comunicação e acompanhamento de consultas em uma experiência integrada. O foco inicial é a área do médico, com uma área de paciente destinada à demonstração dos fluxos compartilhados.

Esta wiki transforma o conteúdo da **apresentação inicial da P1** em documentação consultável e registra a evolução do protótipo. As informações sobre a versão atual foram conferidas no repositório em **23 de outubro de 2026**.

| Informação | Descrição |
| --- | --- |
| Projeto | MediSync |
| Equipe da P1 | Luiz Henrique dos Passos Silva · Danilo Almeida Brito · Leandro |
| Foco inicial | Organização da rotina e do atendimento médico |
| Versão documentada | Protótipo da área médica v0.5 |
| Repositório | [fatecrl-ite004/MediSync](https://github.com/fatecrl-ite004/MediSync) |

> **Situação do projeto:** protótipo acadêmico em evolução, destinado à demonstração com dados fictícios. Não representa um sistema clínico pronto para produção.

## Público-alvo

| Público | Necessidade principal | Participação no projeto |
| --- | --- | --- |
| Médicos | Organizar agenda, apresentar o perfil profissional e acompanhar atendimentos. | Público prioritário do protótipo e do MVP inicial. |
| Pacientes | Consultar informações do atendimento, receber avisos e manter contato com o médico. | Participam dos fluxos demonstrativos de chat, chamadas e avaliações. |
| Clínicas e recepção | Centralizar informações operacionais e reduzir atividades dispersas. | Fazem parte da visão de evolução; o fluxo completo ainda não está implementado. |

A priorização da área médica permite validar uma jornada delimitada antes de ampliar o sistema para todos os perfis.

## Índice

1. [Problema e contexto](#problema-e-contexto)
2. [Público-alvo](#público-alvo)
3. [Objetivos](#objetivos)
4. [Solução e jornada de atendimento](#solução-e-jornada-de-atendimento)
5. [Funcionalidades e regras](#funcionalidades-e-regras)
6. [Diferenciais e referências de experiência](#diferenciais-e-referências-de-experiência)
7. [Escopo do MVP e evolução](#escopo-do-mvp-e-evolução)
8. [Tecnologias e arquitetura](#tecnologias-e-arquitetura)
9. [Modelo de dados](#modelo-de-dados)
10. [Design, navegação e acessibilidade](#design-navegação-e-acessibilidade)
11. [Execução e demonstração](#execução-e-demonstração)
12. [Próximas etapas](#próximas-etapas)
13. [Organização da apresentação da P1](#organização-da-apresentação-da-p1)
14. [Fontes e manutenção da wiki](#fontes-e-manutenção-da-wiki)

## Problema e contexto

A proposta parte de um problema de organização: o atendimento pode ficar dividido entre agendas, aplicativos de mensagens, lembretes e registros separados. Essa fragmentação dificulta acompanhar o contexto de cada consulta e exige trabalho manual para conectar as informações.

| Dificuldade identificada na proposta | Consequência no atendimento |
| --- | --- |
| Informações espalhadas | Médico, paciente e recepção podem consultar informações diferentes sobre a mesma consulta. |
| Comunicação sem contexto | Uma mensagem pode ficar desvinculada do atendimento que a originou. |
| Controle manual da rotina | Conferir horários, retornos e lembretes exige esforço repetitivo. |
| Acompanhamento disperso | É mais difícil localizar o histórico e dar continuidade à comunicação após a consulta. |

O MediSync busca reduzir essa dispersão ao usar a **consulta como ponto de conexão** entre agenda, paciente, mensagens, chamadas e acompanhamento. Esses benefícios são objetivos do projeto; a apresentação da P1 não estabelece resultados quantitativos de redução de tempo ou de custos.

## Objetivos

### Objetivo geral

Centralizar o agendamento, a comunicação e o acompanhamento de consultas em uma experiência simples para médicos e pacientes.

### Objetivos específicos

- Apresentar o médico por meio de um perfil com CRM, especialidades e informações profissionais.
- Organizar consultas por horário, paciente e situação do atendimento.
- Vincular as conversas ao contexto de cada consulta.
- Reunir notificações e preferências de comunicação na plataforma.
- Permitir a criação de salas de voz ou vídeo pelo médico para consultas elegíveis.
- Oferecer feedback, denúncia e avaliação da experiência.
- Validar os fluxos do protótipo antes da integração de um banco de dados definitivo.

## Solução e jornada de atendimento

A solução proposta reúne cinco momentos da jornada:

| Momento | O que o usuário encontra | Conexão com a consulta |
| --- | --- | --- |
| Perfil profissional | Apresentação do médico, CRM, especialidades, formação, experiência e serviços. | Ajuda a compreender quem atende e quais atendimentos são oferecidos. |
| Agenda | Consultas com data, duração e status. | Define o atendimento que será acompanhado. |
| Comunicação | Chat e notificações. | Mantém mensagens e avisos relacionados ao atendimento. |
| Telemedicina | Sala de voz ou vídeo criada pelo médico. | A sala é vinculada a uma consulta. |
| Pós-consulta | Histórico, acompanhamento, feedback e avaliação. | Preserva o contexto após o encerramento. |

Na versão v0.5, a jornada médica demonstrativa inclui cadastrar um paciente, agendar uma consulta, iniciar o atendimento, registrar resumo e orientações e concluir a consulta. A comunicação pode ser acessada a partir da agenda, com retorno à tela de origem.

## Funcionalidades e regras

### Perfil profissional do médico

O perfil reúne nome, foto, capa, CRM, especialidades, apresentação, experiências, formação e catálogo de serviços. A intenção é tornar as informações profissionais claras e acessíveis ao paciente.

Na versão v0.5, a edição contempla nome, CRM, título profissional, cidade, estado, especialidades e apresentação. Formação, experiências e catálogo permanecem com exemplos da base demonstrativa; não devem ser descritos como módulos de edição completos.

### Agenda e gerenciamento de consultas

O painel apresenta consultas e acessos para a rotina médica. A agenda v0.5 oferece cadastro, pesquisa por paciente ou serviço, filtros por data e status, reagendamento, cancelamento com motivo, início e conclusão do atendimento.

| Regra da versão v0.5 | Comportamento esperado |
| --- | --- |
| Data do agendamento | Novas consultas e reagendamentos usam horários futuros. |
| Duração | O atendimento deve ter entre 10 e 240 minutos. |
| Conflitos | A agenda bloqueia sobreposição de consultas. |
| Cancelamento | O médico informa o motivo do cancelamento. |
| Registro | O resumo do atendimento deve ser salvo antes da conclusão. |
| Encerramento | Após concluir, o registro fica disponível para leitura. |

Os status apresentados são **Confirmada**, **Em atendimento**, **Concluída** e **Cancelada**. Consultas passadas ainda confirmadas continuam visíveis para que o médico possa resolvê-las.

### Pacientes e registros de atendimento

A versão v0.5 permite cadastrar e buscar pacientes, consultar contato e alergias informadas e acessar o histórico individual. O registro demonstrativo contém resumo e plano ou orientações, com edição durante o atendimento e leitura após a conclusão.

Esse registro organiza a demonstração acadêmica. Ele não constitui prontuário certificado, receita ou documento assinado digitalmente.

### Chat vinculado à consulta

O chat utiliza mensagens em tempo real, confirmação de entrega e leitura e silenciamento por conversa. A conversa é relacionada a uma consulta, para preservar o contexto do contato.

| Modo definido pelo médico | Funcionamento proposto |
| --- | --- |
| Aberto | Permite iniciar a comunicação pelos participantes, conforme as regras do protótipo. |
| Prioritário | Apenas o médico pode iniciar uma conversa. |
| Oculto | A abertura e a visualização das conversas ficam desativadas. |

A confirmação de leitura é configurável pelo médico. A interface também oferece denúncia de conversa ou usuário.

### Notificações

As preferências separam avisos de **consultas**, **mensagens**, **telemedicina** e **sistema**. Também é possível silenciar uma conversa individualmente.

A proposta de lembretes da P1 não deve ser confundida com uma integração já pronta com serviços externos: notificações por canais externos continuam como evolução futura.

### Telemedicina

A regra central apresentada na P1 é que **somente o médico cria a sala**. O paciente entra quando há uma sala disponível e vinculada à sua consulta.

1. O médico seleciona uma consulta elegível.
2. Cria uma sala de voz ou vídeo.
3. O paciente recebe uma notificação.
4. Os participantes entram e autorizam o uso de câmera e microfone.
5. A sala é encerrada de acordo com as ações do atendimento.

Na versão v0.5, consultas canceladas ou concluídas não podem abrir novas salas; salas vinculadas são encerradas quando a consulta é concluída ou cancelada. Para demonstrar os dois participantes, utiliza-se a consulta de **João Silva**, pois os demais cadastros de exemplo não possuem login próprio.

O uso de WebRTC demonstra a base de comunicação audiovisual. A operação entre dispositivos e redes depende de permissões, infraestrutura e validação específica; não é uma garantia de funcionamento em todas as redes.

### Feedback, denúncia e avaliação

| Recurso | Finalidade |
| --- | --- |
| Feedback | Receber reclamações, pedidos e sugestões sobre a experiência. |
| Denúncia | Registrar uma ocorrência envolvendo conversa ou usuário. |
| Avaliação bilateral | Médico e paciente podem avaliar a experiência após consulta concluída, com nota de 1 a 5 estrelas. |

Os recursos são demonstrativos e não representam um processo completo de moderação ou atendimento de suporte.

## Diferenciais e referências de experiência

A P1 utiliza padrões conhecidos de interface para tornar a proposta mais compreensível. As referências dizem respeito à experiência de uso; não indicam parceria ou integração com esses produtos.

| Referência da P1 | Padrão utilizado como inspiração | Aplicação no MediSync |
| --- | --- | --- |
| LinkedIn | Perfil profissional estruturado. | Foto, capa, formação, experiência, CRM, especialidades e serviços do médico. |
| WhatsApp | Comunicação familiar e direta. | Conversas, confirmações de leitura, silenciamento e notificações. |
| Uber | Avaliação bilateral da experiência. | Avaliações entre médico e paciente após a consulta. |

O diferencial central é conectar esses recursos ao **mesmo atendimento**, com foco na organização da rotina médica. Não há nesta fase um estudo que comprove superioridade sobre plataformas concorrentes.

## Escopo do MVP e evolução

**MVP** significa produto mínimo viável: a primeira versão delimitada para validar a proposta. Na P1, o MVP foi definido pelo conjunto de funções abaixo.

| Incluído no escopo inicial da P1 | Reservado para evolução |
| --- | --- |
| Perfil profissional do médico. | Banco de dados definitivo. |
| Painel com consultas marcadas. | Autenticação completa por perfil. |
| Chat vinculado à consulta e modos de comunicação. | Fluxo completo da clínica e da recepção. |
| Notificações configuráveis. | Pagamentos e convênios. |
| Telemedicina com salas criadas pelo médico. | Prontuário clínico completo. |
| Feedback, denúncia e avaliação. | Integrações externas de notificação. |
| Tema noturno e acessibilidade básica. | Regras avançadas de fila de espera. |
| Demonstração integrada dos fluxos. | Controles de segurança, auditoria, revisão LGPD e implantação de produção. |

### Evolução registrada após a base apresentada

A versão v0.5 amplia a demonstração médica com gerenciamento de consultas, cadastro de pacientes, registros de atendimento, edição de perfil e navegação de retorno. Também adiciona **persistência em arquivo JSON local**.

A persistência local é diferente do banco de dados definitivo planejado. A documentação não considera PostgreSQL, autenticação real ou prontuário completo como entregas concluídas.

## Tecnologias e arquitetura

| Camada | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Interface | React, TypeScript e Vite. | Telas, navegação, formulários e configurações. |
| API | Node.js e Express. | Regras e operações de consultas, pacientes, registros e comunicação. |
| Eventos em tempo real | Socket.IO. | Mensagens e eventos de atualização. |
| Comunicação audiovisual | WebRTC. | Base para chamadas de voz e vídeo. |
| Persistência atual | Arquivo JSON local. | Armazenamento demonstrativo da versão v0.5. |
| Persistência planejada | PostgreSQL. | Banco de dados definitivo e integridade dos relacionamentos. |

```mermaid
flowchart TD
  U["Médico e paciente"] --> F["Interface React e TypeScript"]
  F --> A["API Node.js e Express"]
  F <--> R["Socket.IO e WebRTC"]
  A --> D["Arquivo JSON local na v0.5"]
  D -. "evolução planejada" .-> P["PostgreSQL"]
```

O diagrama representa os principais componentes e a evolução do armazenamento. O WebRTC utiliza sinalização por eventos e mídia entre participantes; a mídia não é armazenada no arquivo JSON.

Na base descrita pela P1, os dados permaneciam em memória. No repositório v0.5, são gravados em `backend/data/medisync.json`. Esse armazenamento atende à demonstração local de uma instância e não substitui uma solução de banco multiusuário.

Para produção, ainda é necessário implementar autenticação e autorização em todas as rotas e eventos, controles de acesso às consultas, auditoria, proteção e tratamento adequado dos dados. A infraestrutura audiovisual também exige HTTPS e estratégia de conectividade, incluindo TURN quando necessário.

## Modelo de dados

O repositório contém um modelo inicial para as entidades relacionadas ao agendamento:

![Modelo de entidade-relacionamento do MediSync](https://raw.githubusercontent.com/fatecrl-ite004/MediSync/main/MER/MER.jpeg)

[Visualizar o arquivo original do MER](https://github.com/fatecrl-ite004/MediSync/blob/main/MER/MER.jpeg).

| Entidade do diagrama | Papel na modelagem |
| --- | --- |
| Especialidade | Classificação da área de atuação médica. |
| Médico | Dados profissionais e vínculo com a especialidade. |
| Horário | Data, hora e disponibilidade relacionadas ao médico. |
| Paciente | Dados cadastrais do paciente. |
| Atendente | Dados do profissional de atendimento administrativo. |
| Consulta | Ligação entre paciente, médico, horário, atendente e status. |
| Status da consulta | Descrição da situação do agendamento. |
| Histórico da consulta | Registro de mudanças de status, data de alteração e motivo. |

O modelo é um **artefato de planejamento**, não um banco já integrado à API. Ele se concentra no agendamento e ainda precisa evoluir para contemplar os módulos de chat, salas, avaliações e registros clínicos. A implementação completa do papel de atendente também permanece fora da demonstração atual.

## Design, navegação e acessibilidade

A experiência busca facilitar a localização das ações e manter o usuário no contexto do atendimento, tanto no computador quanto no celular.

- **Navegação contextual:** abrir o chat pela agenda permite retornar à agenda; abrir pelo painel permite retornar ao painel.
- **Preferências centralizadas:** a troca entre tema claro e escuro fica nas configurações.
- **Adaptação de layout:** a interface utiliza estilos responsivos; em telas pequenas, a navegação inferior permite acessar os módulos.
- **Apoio à leitura:** estão disponíveis narrador, alto contraste e texto ampliado.
- **Formulários:** a versão v0.5 inclui retorno de erros, estados vazios, foco contido nos formulários modais e aviso antes de descartar alterações.
- **Saída da chamada:** ao deixar a chamada, câmera e microfone são liberados.

A existência desses recursos não representa certificação de acessibilidade ou validação em todos os dispositivos. A continuidade do projeto inclui revisar legibilidade, contraste, teclado, áreas de toque e comportamento em diferentes tamanhos de tela.

## Execução e demonstração

### Preparação

A versão documentada utiliza **Node.js 20 ou superior**, npm e Git. Os comandos abaixo são para PowerShell no Windows.

```powershell
git clone https://github.com/fatecrl-ite004/MediSync.git
cd MediSync
```

Na pasta principal, o arquivo `INICIAR-WINDOWS.bat` facilita a instalação das dependências e a abertura dos dois servidores. Também é possível iniciar manualmente.

### Terminal 1 — backend

```powershell
cd backend
npm.cmd ci
npm.cmd start
```

### Terminal 2 — frontend

Abra outro terminal na pasta principal do projeto e execute:

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

| Serviço | Endereço local |
| --- | --- |
| Interface | http://localhost:5173 |
| API | http://localhost:3000 |

Mantenha os dois terminais abertos. No macOS ou Linux, use `npm` no lugar de `npm.cmd`.

### Roteiro de demonstração da versão v0.5

1. Entre como médica e abra **Consultas**.
2. Cadastre um paciente fictício e agende uma consulta futura.
3. Confira a busca, os filtros e o reagendamento.
4. Inicie o atendimento, registre e salve o resumo e as orientações.
5. Conclua a consulta e confira seu histórico.
6. Abra um chat pela agenda e retorne usando **Voltar**.
7. Edite o perfil e confira o tema em **Configurações**.
8. Para a telemedicina, use uma consulta elegível de João Silva, com a médica em uma janela e João em uma janela anônima.
9. Reinicie o backend para conferir a permanência dos dados salvos.

### Verificações disponíveis

Na pasta `backend`, `npm.cmd test` executa os testes de integração existentes. Na pasta `frontend`, `npm.cmd run build` verifica o TypeScript e gera a compilação.

O repositório registra as verificações da versão anterior em [VALIDACAO.md](https://github.com/fatecrl-ite004/MediSync/blob/main/VALIDACAO.md). Esta wiki descreve os recursos e verificações documentados; não registra uma nova execução desses testes nem uma nova validação audiovisual entre redes.

## Próximas etapas

| Prioridade | Etapa | Resultado esperado |
| --- | --- | --- |
| 1 | Validar a jornada integrada. | Conferir o fluxo médico → consulta → chat → chamada → acompanhamento. |
| 2 | Refinar UX e acessibilidade. | Melhorar organização, leitura e interação em dispositivos móveis e computadores. |
| 3 | Revisar a modelagem. | Consolidar entidades, relacionamentos, estados e histórico, incluindo os módulos adicionais. |
| 4 | Integrar o banco definitivo. | Migrar a persistência demonstrativa para PostgreSQL. |
| 5 | Implementar autenticação e autorização. | Controlar identidades e acesso conforme o papel e a consulta. |
| 6 | Preparar uma implantação segura. | Definir proteção de dados, auditoria e infraestrutura de comunicação. |

As etapas são orientações de evolução, sem datas de conclusão definidas nesta documentação. O roteiro da P1 também previa preparar uma demonstração de 5 a 10 minutos e solicitar à banca validação do escopo e das prioridades do MVP.

## Organização da apresentação da P1

O conteúdo dos dez slides foi convertido para as seguintes partes da wiki:

| Slide da P1 | Conteúdo preservado nesta documentação |
| --- | --- |
| 1 — Apresentação inicial | Nome do projeto, equipe, contexto acadêmico e proposta central. |
| 2 — Público e problema | Público-alvo, fragmentação das informações e objetivo. |
| 3 — Solução proposta | Jornada integrada e consulta como elemento central. |
| 4 — Estado do protótipo | Base funcional, tecnologias e limites da demonstração. |
| 5 — Perfil profissional | CRM, especialidades, serviços e credibilidade da apresentação profissional. |
| 6 — Comunicação e atendimento remoto | Chat, notificações, modos de comunicação e salas de voz ou vídeo. |
| 7 — Diferenciais | Referências de UX e sua aplicação no projeto. |
| 8 — Escopo do MVP | Delimitação da primeira entrega e evolução posterior. |
| 9 — Tecnologias e arquitetura | Interface, API, tempo real e PostgreSQL planejado. |
| 10 — Próximas etapas | Validação, UX, modelagem, persistência e demonstração. |

A divisão sugerida na apresentação distribuía problema e proposta para o primeiro integrante; protótipo, funcionalidades e diferenciais para o segundo; e tecnologias, MVP e próximas etapas para o terceiro. Todos devem conhecer a jornada completa.

## Fontes e manutenção da wiki

### Fontes do projeto

- **Apresentação inicial da P1:** `MediSync_Apresentacao_Premium(1).pptx`, com dez slides. Base para a proposta, o público, os diferenciais e o escopo.
- **[README do projeto](https://github.com/fatecrl-ite004/MediSync/blob/main/README.md):** descrição da versão v0.5 e instruções de execução.
- **[Frontend](https://github.com/fatecrl-ite004/MediSync/blob/main/frontend/package.json)** e **[backend](https://github.com/fatecrl-ite004/MediSync/blob/main/backend/package.json):** tecnologias, versão e comandos disponíveis.
- **[Modelo de dados](https://github.com/fatecrl-ite004/MediSync/blob/main/MER/MER.jpeg):** modelagem inicial disponibilizada no repositório.

### Referências para edição

- [Sobre wikis — GitHub Docs](https://docs.github.com/pt/communities/documenting-your-project-with-wikis/about-wikis).
- [Adicionar ou editar páginas de wiki — GitHub Docs](https://docs.github.com/pt/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
- [Sintaxe básica de Markdown — GitHub Docs](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

### Como manter esta documentação viva

Sempre que houver uma entrega relevante, atualize a versão e a data de revisão, mova para o estado atual apenas o que foi implementado e mantenha as decisões futuras identificadas como planejamento. As mensagens de edição da wiki devem explicar a mudança e preservar o histórico do projeto.

| Data | Revisão |
| --- | --- |
| 23/10/2026 | Conversão da apresentação da P1 para wiki e contextualização com a versão v0.5 do repositório. |


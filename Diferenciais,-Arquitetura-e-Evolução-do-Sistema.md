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
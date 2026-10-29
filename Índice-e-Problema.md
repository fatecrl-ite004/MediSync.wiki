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
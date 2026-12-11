# WhatsApp AI Assistant

Assistente de IA para WhatsApp que atende clientes de uma barbearia por texto e áudio, consulta serviços e horários e agenda ou cancela atendimentos direto no sistema de agendamento do estabelecimento.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)

> **Aviso:** o código-fonte é privado por se tratar de um projeto desenvolvido para um cliente. Este repositório contém apenas documentação técnica.

---

## Problema e resultado

O atendimento da barbearia dependia de respostas manuais no WhatsApp. Mensagens fora do horário comercial ou durante os atendimentos ficavam sem resposta, e parte dos agendamentos se perdia.

A assistente passou a atender **24 horas por dia, 7 dias por semana**, cuidando do ciclo completo: dúvidas, consulta de horários, agendamento e cancelamento. No primeiro trimestre de operação, o cliente registrou **aumento de 30% no faturamento**.

## Funcionalidades

- **Atendimento por texto e áudio:** mensagens de voz são transcritas e tratadas como texto.
- **Consulta de serviços e preços:** catálogo vindo do sistema de agendamento.
- **Consulta de horários disponíveis:** por data, serviço e período do dia (manhã, tarde ou noite).
- **Agendamento e cancelamento:** feitos direto no sistema de agendamento, sem intervenção manual.
- **Informações do estabelecimento:** endereço, estacionamento e acessibilidade.
- **Cadastro de novos clientes:** fluxo guiado no primeiro contato, com sincronização automática de quem já é cliente.
- **Painel administrativo web:** login, conexão do WhatsApp por QR Code e edição das regras de negócio da assistente.
- **Handoff para atendente humano:** a assistente se pausa sozinha quando um atendente assume a conversa.

## Arquitetura

O sistema segue uma arquitetura em camadas inspirada em Clean Architecture:

| Camada | Responsabilidade |
|---|---|
| **Core** | Serviços de domínio: orquestração da conversa, cadastro de clientes e regras de agendamento. |
| **Infra / Providers** | Adapters para serviços externos: modelo de linguagem, transcrição e API de agendamento. |
| **Infra / WhatsApp** | Conexão, sessão persistente e recebimento de eventos de mensagem. |
| **Infra / Web** | Painel administrativo (HTTP + sessão autenticada). |
| **Infra / Database** | Persistência via ORM. |
| **Config** | Validação de variáveis de ambiente e logging. |

O fluxo é **orientado a eventos**: cada mensagem recebida dispara um evento que passa pelo orquestrador. O orquestrador decide, em ordem, se a conversa está com um humano, se o cliente precisa de cadastro ou se a mensagem vai para a IA. A camada de IA não conhece a API de agendamento: ela recebe um executor de ferramentas injetado pelo core.

```mermaid
flowchart LR
    U[Cliente no WhatsApp] -->|texto / áudio| W[Gateway WhatsApp<br/>evento de mensagem]
    W -->|áudio| T[Transcrição<br/>OpenAI]
    T --> O
    W -->|texto| O[Orquestrador]

    O -->|humano assumiu?| P{Pausa ativa}
    O -->|cliente novo?| ON[Onboarding<br/>determinístico]
    O -->|cliente cadastrado| L[LLM com<br/>function calling]

    L <-->|chamadas de ferramenta| S[Serviços de agendamento<br/>validação + regras]
    S --> A[Adapter da API<br/>fila + cache]
    A <--> EXT[(Sistema de<br/>agendamento)]

    O <--> DB[(PostgreSQL<br/>sessão, clientes,<br/>contexto, pausas)]
    ADM[Painel admin] --> DB

    O -->|resposta| W
```

## Decisões técnicas

**Agentic RAG via function calling, sem banco vetorial**
- *Problema:* as informações relevantes (serviços, preços, horários, agenda do cliente) mudam o tempo todo e já vivem no sistema de agendamento.
- *Solução:* o modelo recebe ferramentas tipadas e busca os dados sob demanda, em um loop com limite de iterações. Não há embeddings para manter sincronizados e as respostas sempre usam dados reais.

**Contexto de negócio editável e janela deslizante de mensagens**
- *Problema:* um histórico longo aumenta o custo de tokens, e regras de negócio fixas no código obrigam um novo deploy a cada mudança.
- *Solução:* o dono edita as regras de atendimento pelo painel, e elas são injetadas no contexto a cada conversa. Só as mensagens mais recentes vão para o modelo, e o histórico de conversas inativas é descartado.

**Cache em dois níveis**
- *Problema:* consultar a API externa a cada mensagem é lento e consome a cota de requisições.
- *Solução:* catálogo e dados do estabelecimento ficam em cache por 24 horas; a disponibilidade de horários usa TTL de poucos minutos para não oferecer horários já ocupados. Dados críticos (cadastro e agendamentos do cliente) nunca vêm do cache.

**Controle de rate limit com fila**
- *Problema:* a API de agendamento limita as requisições por segundo, e conversas simultâneas podem estourar esse limite.
- *Solução:* todas as chamadas passam por uma fila com concorrência e intervalo controlados, além de um timeout por requisição para que uma instabilidade externa não trave o atendimento.

**Abstração do catálogo no adapter, escondida da IA**
- *Problema:* as respostas da API externa têm campos inconsistentes e identificadores internos que não devem chegar ao cliente.
- *Solução:* o adapter normaliza as respostas para um formato enxuto. A IA usa os identificadores apenas nas chamadas de ferramenta e nunca os mostra na conversa, o que também reduz tokens.

**Pausa automática quando um humano assume**
- *Problema:* a IA e o atendente respondendo ao mesmo tempo confundem o cliente.
- *Solução:* qualquer mensagem enviada pela própria conta da barbearia pausa a assistente naquela conversa por um período. A pausa expira sozinha ou pode ser encerrada manualmente pelo atendente.

**Tratamento de erros da API com mensagens amigáveis**
- *Problema:* falhas da API externa (profissional sem expediente, cadastro duplicado, indisponibilidade) chegariam ao cliente como erros técnicos.
- *Solução:* os erros são traduzidos em respostas estruturadas que a IA transforma em orientações claras, como sugerir outro horário ou o cancelamento pelo aplicativo.

**Onboarding determinístico antes da IA**
- *Problema:* deixar o cadastro com o modelo de linguagem gera dados inconsistentes e gasta tokens desnecessariamente.
- *Solução:* uma máquina de estados coleta nome e e-mail, valida o formato e cria o cliente na API. Clientes que já existem no sistema de agendamento são sincronizados sem nenhuma pergunta, e a IA só entra depois do cadastro.

**Validação de configuração na inicialização**
- *Problema:* uma variável de ambiente ausente ou inválida só apareceria como erro em tempo de execução, no meio de um atendimento.
- *Solução:* o ambiente é validado com Zod na inicialização, e a aplicação não sobe se a configuração estiver incompleta.

**Experiência de conversa humanizada**
- *Problema:* respostas instantâneas e longas soam artificiais.
- *Solução:* a assistente marca a mensagem como lida, mostra o indicador de "digitando" e espera um tempo proporcional ao tamanho da resposta, com um limite máximo.

## Stack

| Categoria | Tecnologias |
|---|---|
| Linguagem e runtime | TypeScript, Node.js |
| IA | OpenAI (modelos GPT com function calling e transcrição de áudio) |
| Mensageria | Baileys (WhatsApp) |
| Web | Express, express-session |
| Dados | PostgreSQL, Prisma ORM |
| Integração | Axios, p-queue (rate limit), node-cache (cache em memória) |
| Validação | Zod |

## Qualidade e confiabilidade

- **Configuração validada na inicialização:** a aplicação falha rápido, com mensagens claras, se faltar alguma variável.
- **Validação de entradas antes da API externa:** datas, horários, identificadores e telefones são verificados no core antes de qualquer chamada. Datas passadas ou além da janela de agendamento são recusadas.
- **Respostas resilientes:** todas as ferramentas devolvem resultados estruturados (sucesso, vazio ou erro), então uma falha externa nunca derruba a conversa.
- **Reconexão automática:** a sessão do WhatsApp fica persistida no banco e é restabelecida sozinha após quedas de conexão.
- **Separação de responsabilidades:** adapters isolam serviços externos, então trocar o provedor de IA ou de agendamento não afeta a orquestração.

## Autor

**Matheus Brito Sampaio**

- LinkedIn: [linkedin.com/in/matheus-b-sampaio](https://www.linkedin.com/in/matheus-b-sampaio)
- GitHub: [github.com/MBritoS19](https://github.com/MBritoS19)

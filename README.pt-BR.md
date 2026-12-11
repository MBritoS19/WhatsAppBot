# Assistente de IA para agendamento no WhatsApp

[English](README.md) | **Português** | [Español](README.es.md)

Assistente de IA que atende os clientes de uma barbearia no WhatsApp, por texto e áudio, e agenda, lista e cancela horários direto no sistema de agendamento do estabelecimento.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

> **Aviso:** o código-fonte é privado por se tratar de um projeto desenvolvido para um cliente. Este repositório contém apenas documentação técnica. Há demonstração sob solicitação: veja [Autor e contato](#autor-e-contato).

---

## Problema e resultado

O atendimento dependia de respostas manuais no WhatsApp. Mensagens enviadas fora do horário comercial ou durante os atendimentos podiam ficar sem resposta.

A assistente passou a atender **24 horas por dia, 7 dias por semana**, no ciclo completo: dúvidas, consulta de horários, agendamento, listagem e cancelamento. No primeiro trimestre de operação, a solução **contribuiu para um aumento de 30% no faturamento do cliente**.

Está em produção com um cliente piloto desde 2026 e agora está sendo evoluída para um produto multi-cliente (veja o [Roadmap](#roadmap)).

## Funcionalidades

- **Texto e áudio:** mensagens de voz são transcritas e tratadas como texto.
- **Serviços e preços:** catálogo lido do sistema de agendamento.
- **Consulta de horários:** por data, serviço e período do dia (manhã, tarde ou noite).
- **Agendamento, listagem e cancelamento:** feitos direto no sistema de agendamento, sem etapa manual.
- **Troca de nome e informações do estabelecimento:** o cliente pode corrigir o próprio nome; endereço e outros dados vêm do sistema.
- **Cadastro guiado:** clientes novos são cadastrados no primeiro contato; quem já é cliente é reconhecido pelo telefone, sem perguntas.
- **Painel administrativo web:** login, conexão do WhatsApp por QR Code, edição das regras de negócio da assistente e feed de eventos operacionais.
- **Handoff para atendente humano:** a assistente se pausa sozinha quando alguém da equipe responde na conversa.
- **Agrupamento de mensagens:** mensagens seguidas do mesmo cliente recebem uma única resposta.

## Arquitetura

O código segue uma **arquitetura modular por domínio, com fronteiras entre módulos validadas por teste**. Cada pasta cuida de um assunto: `whatsapp/` (conexão, recebimento, agrupamento, handoff, cadastro), `ai/` (prompt, loop de ferramentas, histórico, guardrail), um gateway do sistema de agendamento (cliente HTTP, rate limit, catálogo, horários, agendamentos), `panel/` (painel web), `db/` (conexão SQLite e migrações idempotentes) e `utils/` (funções puras).

As dependências seguem um único sentido: `db/` e `utils/` não importam nada das pastas de domínio, o gateway não conhece o WhatsApp nem a IA, e o painel recebe o estado do WhatsApp por parâmetro. Os arquivos são pequenos: o maior tem cerca de 200 linhas.

| Módulo | Responsabilidade |
|---|---|
| `whatsapp/` | Conexão e reconexão, recebimento, agrupamento, handoff, cadastro |
| `ai/` | Prompt em camadas, loop de ferramentas, janela de histórico, guardrail, transcrição de áudio |
| Gateway de agendamento | Cliente HTTP, fila de rate limit, catálogo, horários, agendamentos, cancelamento |
| `panel/` | Painel renderizado no servidor: autenticação, contas, QR Code, edição do prompt, eventos |
| `db/` | Conexão SQLite e migrações idempotentes |
| `utils/` | Funções puras: telefone, datas e fuso, validação, texto |

```mermaid
flowchart LR
    U["Cliente no WhatsApp"] -->|"texto ou áudio"| G["Gateway do WhatsApp<br/>(descarta eventos antigos)"]
    G -->|"resposta da equipe"| HP["Pausa o bot por 1 h"]
    G --> B["Agrupamento por telefone<br/>(janela de silêncio + teto)"]
    B --> Q["Fila por telefone"]
    Q --> H{"Bot pausado?"}
    H -->|"sim"| X["Sem resposta"]
    H -->|"não"| T["Transcrição de áudio"]
    T --> R{"Cliente cadastrado?"}
    R -->|"não"| ON["Cadastro determinístico"]
    R -->|"sim"| L["LLM com ferramentas<br/>(rodadas limitadas)"]
    L <-->|"chamadas de ferramenta"| V["Validação no servidor<br/>e regras de negócio"]
    V --> A["Cliente da API de agendamento<br/>(fila de rate limit + cache)"]
    A <--> EXT[("Sistema de agendamento")]
    ON --> A
    L --> GR["Guardrail:<br/>ação afirmada vs. executada"]
    ON --> OUT["Resposta com tempo humanizado"]
    GR --> OUT
    OUT --> G
```

## Decisões técnicas

**1. Agentic RAG via function calling, sem banco vetorial**
- *Problema:* serviços, preços, horários e os agendamentos do cliente mudam o tempo todo e já vivem no sistema de agendamento.
- *Solução:* o modelo recebe ferramentas tipadas e busca os dados sob demanda. Não há embeddings para manter sincronizados, e as respostas sempre usam dados reais.

**2. Contexto de negócio editável e janela deslizante**
- *Problema:* um histórico longo aumenta o custo de tokens, e regras de negócio fixas no código exigem um deploy a cada mudança.
- *Solução:* o prompt tem duas camadas: um núcleo fixo no código (regras das ferramentas, segurança), que tem prioridade, e um texto de negócio que o dono edita no painel. Só os últimos 3 turnos do cliente vão para o modelo, e conversas inativas são descartadas após 2 horas.

**3. Cache em dois níveis**
- *Problema:* consultar a API externa a cada mensagem é lento e consome uma cota de requisições cobradas.
- *Solução:* o catálogo fica em cache por 24 horas. A disponibilidade das próximas 48 horas é sempre consultada em tempo real; datas mais distantes usam TTL de 2 horas. Agendamentos, cancelamentos e a agenda do próprio cliente nunca vêm do cache.

**4. Rate limit com fila**
- *Problema:* a API de agendamento limita as requisições por minuto e por hora, e conversas simultâneas podem estourar esse limite.
- *Solução:* toda chamada passa por uma fila (p-queue). O cliente lê os cabeçalhos `X-RateLimit-*` da API, espera a liberação quando a espera é curta e, quando é longa, responde ao cliente com uma mensagem fixa de "instabilidade momentânea" em vez de estourar o limite.

**5. Abstração do catálogo no adapter**
- *Problema:* a API externa devolve campos inconsistentes e identificadores internos que não devem chegar ao cliente.
- *Solução:* o adapter normaliza as respostas para um formato enxuto. A IA usa os identificadores só nas chamadas de ferramenta e nunca os mostra, o que também economiza tokens.

**6. Pausa automática quando um humano assume**
- *Problema:* a IA e um atendente respondendo ao mesmo tempo confundem o cliente.
- *Solução:* qualquer mensagem enviada pela própria conta do estabelecimento pausa a assistente naquela conversa por 1 hora. Uma frase de retomada encerra a pausa antes.

**7. Erros da API classificados e traduzidos**
- *Problema:* falhas externas chegariam ao cliente como erros técnicos, e uma instabilidade não é o mesmo que um dado inválido.
- *Solução:* respostas 5xx e falta de resposta são tratadas como instabilidade; respostas 4xx são recusas de negócio (como e-mail duplicado). As duas viram resultados estruturados que a IA transforma em orientações claras.

**8. Cadastro determinístico antes da IA**
- *Problema:* deixar o cadastro com o modelo gera dados inconsistentes e gasta tokens.
- *Solução:* uma máquina de estados coleta nome e e-mail, valida e cria o cliente na API. O registro local só é gravado depois que a API confirma, então uma chamada com falha não gera cadastro duplicado. A IA só entra depois do cadastro.

**9. Configuração validada na inicialização**
- *Problema:* uma variável de ambiente ausente só apareceria como erro em tempo de execução, no meio de um atendimento.
- *Solução:* o ambiente é validado com Zod na inicialização, e o processo não sobe com configuração incompleta.

**10. Conversa humanizada**
- *Problema:* respostas instantâneas e longas soam artificiais, e comportamento automatizado aumenta o risco de bloqueio do número.
- *Solução:* a assistente marca as mensagens como lidas, mostra "digitando" (ou "gravando" enquanto processa um áudio) e espera um tempo proporcional ao tamanho da resposta, com teto.

**11. Agrupamento e fila por telefone**
- *Problema:* clientes costumam dividir um pedido em várias mensagens, e o processamento em paralelo poderia responder fora de ordem.
- *Solução:* mensagens do mesmo telefone esperam uma janela de silêncio de 12 segundos (estendida enquanto o cliente digita, com teto de 60 segundos) e viram uma única entrada. Uma fila por telefone garante a ordem sem bloquear os outros clientes.

**12. Histórico sempre em JSON válido**
- *Problema:* cortar no meio um resultado de ferramenta longo gerava JSON inválido, e erros antigos faziam a IA repetir "o sistema está fora do ar" nos turnos seguintes.
- *Solução:* os resultados de ferramenta são reduzidos removendo itens inteiros da lista, nunca no meio do texto. Erros antigos são trocados por um marcador neutro de "tentar de novo" antes de serem salvos.

**13. Filtro de eventos antigos**
- *Problema:* depois de uma reconexão, o WhatsApp pode entregar um acúmulo de mensagens antigas.
- *Solução:* mensagens com mais de 10 minutos são ignoradas, para a assistente não responder conversas que já seguiram adiante.

## Confiabilidade da IA: o modelo propõe, o servidor valida

- **IDs conferidos:** ids de serviço e de profissional enviados pelo modelo são validados contra o cache antes de qualquer escrita.
- **Horário precisa estar livre:** o horário pedido precisa estar entre os horários livres do profissional; a duração vem do catálogo, não do modelo.
- **Cancelamento seguro:** só é possível cancelar agendamentos do próprio telefone. Quando um cancelamento remove mais de um serviço, o cliente precisa confirmar antes.
- **Loop de ferramentas limitado:** no máximo 5 chamadas ao modelo por mensagem; a última é feita sem ferramentas e obriga uma resposta em texto.
- **Guardrail:** se uma resposta afirma um agendamento que nenhuma chamada de agendamento bem-sucedida sustenta naquele turno, um alerta é registrado para revisão.
- **Resultados estruturados:** toda ferramenta devolve `{ ok, data, error }` (sucesso, vazio ou erro); ferramenta desconhecida ou com falha também devolve erro, então uma falha nunca quebra a conversa.

## Segurança e privacidade

- **Painel administrativo:** perfis admin e cliente, convites de uso único, hash de senha com scrypt, limite de tentativas de login por IP e por usuário, cookies de sessão `Secure`/`HttpOnly` e ações destrutivas apenas por POST (com tela de confirmação para desconectar o WhatsApp). As páginas são renderizadas no servidor, sem JavaScript no cliente, e todo conteúdo externo passa por escape de HTML.
- **Logs:** sem conteúdo de mensagem nem transcrição, telefone mascarado e filtro que bloqueia material de chave de sessão impresso por dependências. Um teste automatizado varre o código-fonte e falha se houver log de dado pessoal.
- **Sessão do WhatsApp:** persistida no banco, não em arquivos soltos.
- **Transporte e backups:** HTTPS em produção e backups externos criptografados.

## Testes e CI

- **Mais de 890 testes automatizados em 70 suítes** (unitários e de integração), com Jest.
- **Mocks realistas:** as fixtures da API foram montadas a partir de respostas reais, com os dados pessoais mascarados. Conversas de vários turnos rodam contra um mock roteirizado da OpenAI, e testes sensíveis a datas usam relógio falso.
- **Áreas cobertas:**
  - regras de negócio: normalização de telefone, fuso de São Paulo, agendamento e cancelamento, cadastro;
  - IA: janela de histórico, validação de ids, contrato das ferramentas, guardrail;
  - segurança: autorização do painel, escape de HTML, limite de tentativas, cookies, privacidade de logs;
  - infraestrutura: reconexão com backoff, fila e agrupamento, backup, migrações idempotentes, fronteiras entre módulos.
- **Testes de mutação manuais** nos pontos críticos.
- **CI com GitHub Actions:** typecheck e testes em todo push e pull request, mais uma execução diária agendada que pega testes que quebram com a passagem das datas.

## Operação em produção

- **Execução:** PM2 com limite de memória e rotação de logs, em VPS Linux, atrás de Nginx com HTTPS (Let's Encrypt).
- **Proteção do servidor:** firewall e prevenção de intrusão.
- **Deploy:** por tag, com backup do banco antes, build atômico (a versão em execução nunca fica vazia), smoke test real contra a API de agendamento depois e rollback documentado.
- **Backups:** cópia diária do banco com verificação de integridade, mais uma cópia externa criptografada. Uma verificação semanal baixa a cópia e compara o hash, e o procedimento de restauração está documentado.

## Stack

| Categoria | Tecnologias |
|---|---|
| Linguagem e runtime | TypeScript, Node.js |
| IA | OpenAI (modelo GPT com function calling, transcrição de áudio) |
| Mensageria | Baileys (biblioteca não oficial do WhatsApp) |
| Web | Express, express-session |
| Dados | SQLite (modo WAL) |
| Integração | Axios, p-queue (rate limit) |
| Validação | Zod |
| Testes | Jest |
| Operação | PM2, Nginx, Let's Encrypt, GitHub Actions |

## Números do piloto

Valores mensais aproximados do piloto:

- cerca de 800 respostas;
- cerca de 4 milhões de tokens;
- custo de IA em torno de US$ 2 a 3.

Histórico curto e ausência de banco vetorial mantêm o custo baixo.

## Roadmap

Planejado, ainda não entregue:

- **Multi-cliente:** um banco por barbearia, contexto de tenant explícito, painel super-admin e métricas de uso para cobrança.
- **Transporte intercambiável:** o Baileys é uma biblioteca não oficial. O plano isola o transporte do WhatsApp atrás de uma interface de adapter justamente para permitir a troca pela API oficial do WhatsApp.

## Autor e contato

**Matheus Brito Sampaio**

- LinkedIn: [linkedin.com/in/matheus-b-sampaio](https://www.linkedin.com/in/matheus-b-sampaio/)
- GitHub: [github.com/MBritoS19](https://github.com/MBritoS19)
- E-mail: [britosampaio6@gmail.com](mailto:britosampaio6@gmail.com)

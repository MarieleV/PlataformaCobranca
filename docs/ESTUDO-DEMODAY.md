# Guia de estudo: Demo Day (avaliação técnica)

> Material pessoal da Mariele para o Demo Day de 15/12/2026. Organizado pelos **6 critérios** do guia de avaliação ([Avaliacao_Poster_DemoDay.md](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/demoday/Avaliacao_Poster_DemoDay.md)). Para cada critério: o que a banca olha, **onde está a prova no projeto** e as perguntas difíceis com uma resposta curta.
>
> O conteúdo técnico de base (arquitetura, AWS, deploy, glossário) já está no [ESTUDO-PROVA-AUTORIA.md](ESTUDO-PROVA-AUTORIA.md). Este guia **não repete** esse material, só aponta para ele (ex.: "PA §6" = seção 6 daquele guia).

---

## Sumário

0. [Como a nota é calculada](#0-como-a-nota-é-calculada)
1. [Checklist de hoje à noite](#1-checklist-de-hoje-à-noite) ⭐
2. [Pitch: 30 segundos, 2 minutos e 5 minutos](#2-pitch-30-segundos-2-minutos-e-5-minutos) ⭐
3. [Critério 1: Relevância e complexidade](#3-critério-1-relevância-e-complexidade)
4. [Critério 2: Documentação](#4-critério-2-documentação)
5. [Critério 3: Qualidade técnica do código](#5-critério-3-qualidade-técnica-do-código)
6. [Critério 4: Infraestrutura e engenharia](#6-critério-4-infraestrutura-e-engenharia) ⭐
7. [Critério 5: Ética, integridade e autoria (eliminatório)](#7-critério-5-ética-integridade-e-autoria-eliminatório)
8. [Critério 6: Apresentação, demo e pôster](#8-critério-6-apresentação-demo-e-pôster)
9. [Pontos fracos: como responder com honestidade](#9-pontos-fracos-como-responder-com-honestidade) ⭐
10. [Números para saber de cor](#10-números-para-saber-de-cor)
11. [Plano de estudo (ordem e tempo)](#11-plano-de-estudo-ordem-e-tempo)

---

## 0. Como a nota é calculada

- **3 professores (90%)** dão nota de 1 a 5 (Likert) em cada um dos 6 critérios. Nota de cada professor = média dos 6 × 2.
- **Comunidade (10%)**: originalidade e clareza da apresentação.
- **Critério 5 (autoria) é eliminatório**: plágio, falsificação de resultados ou uso indevido de dados reprova direto.
- O que separa o **4 (Avançado)** do **5 (Excelência)**: "maturidade técnica e conceitual, originalidade e **integração plena entre teoria e prática**". Na prática: justificar cada escolha com um motivo concreto do seu problema, não com "é o mais usado".
- **Cobertura de testes não vale nota** (já foi conferida na prova de autoria). Os professores foram orientados a pontuar **o que os testes testam**, não o percentual. Por isso, mostre um teste de regra de negócio, e não o número de cobertura (§5).
- Os professores recebem **antes** os links do repositório e da documentação. Assuma que eles já abriram o README e o RFC.

---

## 1. Checklist de hoje à noite

Em ordem de prioridade. Os itens 1 a 4 são obrigatórios.

1. **O site abre e faz login?** https://cobranca-tcc.duckdns.org, no computador **e no celular com dados móveis** (a rede da faculdade pode bloquear algo). Se não abrir: "Diagnóstico: o site não abre" no `deploy/README.md`.
2. **A produção está rodando a versão da `main`?** Na demo de 30/11 a EC2 estava com uma imagem antiga. Confira por SSH:
   ```bash
   cd ~/cobranca
   docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
   ```
   A tag das imagens `cobranca-api` e `cobranca-web` deve começar com `b9fd4c7` (o merge do PR #56) ou ser `latest`. Se não for: `docker compose pull; docker compose up -d --wait`.
3. **Dados de demonstração bonitos na produção**: lotes importados (um com erros, para mostrar o relatório), devedores em vários status, regras de régua ativas (pelo menos 3: e-mail D+1, SMS D+5, WhatsApp D+15), jobs no Monitoramento e um Dashboard com gráfico preenchido. Envio continua **simulado** (`ENVIO_SIMULADO=true`).
4. **Deixe abas abertas** (mostrar a configuração real vale mais do que explicar):
   - o site, logado como administrador, e uma janela anônima na tela de login;
   - GitHub: README, aba **Actions** (um deploy verde com a aprovação), **Pull requests → Closed** e Settings → Rules (Ruleset da `main`);
   - SonarCloud (Quality Gate verde);
   - `docs/RFC.md` (diagramas C4 e ER) e `carga/README.md` (capturas do k6);
   - no VS Code: `ci.yml`, `deploy/docker-compose.prod.yml`, `front-end/Caddyfile`, `app/services/disparo.py`, `app/services/regua.py`, `tests/test_elegiveis.py`;
   - console da AWS: EC2, RDS e security groups (**cuidado para não mostrar IDs de conta nem segredos**).
5. **Decidir sobre o Grafana em produção** (ver o quadro abaixo).
6. **Pôster**: o QR Code abre o site ou o repositório? Teste com 2 celulares diferentes.
7. Snapshot manual do RDS (RDS → Ações → Tirar snapshot) se for mexer em qualquer coisa na produção hoje.

> [!IMPORTANT]
> **Grafana em produção: decidir hoje.** O critério 4 cita explicitamente "monitoramento e observabilidade (Prometheus, Grafana)". O Prometheus e o Grafana de produção já estão prontos na `develop` (`feature/grafana-producao` e `feature/painel-grafana`), mas **não foram para a `main`** e, portanto, não estão na AWS.
>
> - **Se tiver ~1 h hoje** (recomendado): snapshot do RDS → acrescentar `GRAFANA_ADMIN_PASSWORD` no `~/cobranca/.env` da EC2 (**antes** de aprovar; sem ela o deploy falha, mas os containers antigos continuam no ar) → PR `develop` → `main` → aprovar o deploy → `docker compose ps` + `docker stats --no-stream` → abrir o túnel e conferir o painel. Na banca, você mostra o painel real de produção.
> - **Se não der tempo:** suba o Grafana local (`docker compose -f docker-compose.yml -f docker-compose.monitoring.yml up -d`) ou mostre o código pronto na `develop` e diga: "o painel está pronto e testado, o deploy para a AWS está no próximo PR". Mesmo assim, a API já expõe métricas em `/metrics` e o Monitoramento da tela mostra a saúde dos serviços.
>
> Não faça o deploy na manhã do Demo Day: se algo der errado, não há tempo de corrigir.

---

## 2. Pitch: 30 segundos, 2 minutos e 5 minutos

No formato pôster, as pessoas chegam aos poucos. Tenha 3 versões prontas e decore as frases de abertura.

### 30 segundos (para quem passa)
> "Empresas de cobrança recebem planilhas com milhares de devedores e precisam contatar cada um no momento certo, pelo canal certo, sem repetir mensagem e sem ligar fora do horário. Eu fiz, com a Consulth, uma plataforma que importa essa planilha, valida linha por linha e, sozinha, decide quem recebe mensagem hoje, por e-mail, SMS ou WhatsApp, seguindo uma régua de cobrança. Ela está no ar na AWS, com deploy automatizado. Quer ver funcionando?"

### 2 minutos (problema → solução → prova)
1. **Problema** (20 s): a frase acima.
2. **Solução** (40 s): importação de lote → régua (regra = canal + dias de atraso + horário + mensagem) → disparo automático a cada 5 minutos em dia útil, com reenvio → dashboard.
3. **Prova de que funciona** (40 s): está em produção na AWS; 50.000 devedores importados em menos de 2 minutos; 100 usuários simultâneos com 95% das respostas abaixo de 100 ms; e-mail real enviado pelo SendGrid na demonstração de 30/11.
4. **Engenharia** (20 s): mais de 800 testes automatizados, SonarCloud, CI/CD com GitHub Actions e aprovação manual do deploy, LGPD por projeto.

### 5 minutos (com demo, para a banca)
| Tempo | O quê | Mostrar |
|---|---|---|
| 0:30 | Problema e parceira | Pôster |
| 2:00 | **Demo ao vivo** | Login → Importar lote (arrastar um CSV com erros) → Relatório de validação → Devedores (filtro por canal e busca) → Régua (linha do tempo D+N, editar regra, pré-visualização com as variáveis) → Monitoramento (saúde dos serviços, janela de disparo, jobs) → Dashboard |
| 1:00 | Arquitetura | Diagrama: Caddy → API → RabbitMQ → worker; Redis; RDS (PA §2) |
| 1:00 | Engenharia | Actions com o deploy aprovado, Sonar, k6 |
| 0:30 | Limitações e próximos passos | §9 |

**Durante a demo, sempre fale o porquê**: "a importação não trava a tela porque vai para uma fila e um worker processa em segundo plano"; "a régua só dispara entre 8h e 20h e não dispara em feriado"; "o valor da dívida é criptografado no banco".

---

## 3. Critério 1: Relevância e complexidade

**O que avaliam:** problema real, escopo claro e alcançável, originalidade (não é tutorial).

**Seus argumentos:**
- **Problema real com empresa real**: a Consulth é a parceira, e o fluxo saiu da operação dela (planilhas, canais, horário de contato).
- **Não é CRUD**: tem processamento assíncrono (fila + worker), agendamento (Celery Beat), regras temporais (dias úteis, feriados, janela de horário), reenvio com backoff, idempotência e concorrência (dois workers nunca pegam a mesma mensagem), criptografia de campo e integração com provedor real.
- **Escopo honesto**: tudo o que está no RFC ou foi implementado ou está registrado como desvio/limitação, com motivo (RFC §8).

**Perguntas prováveis:**

**"Isso não é só um disparador de e-mail?"**
> Não. O difícil não é mandar a mensagem, é decidir **quem** recebe, **quando** e **quantas vezes**. A elegibilidade cruza dias de atraso exatos, status do devedor, contato do canal e se ele já recebeu hoje (RN03). O disparo respeita janela de horário, dias úteis e feriados (RN05), reenvia falha temporária até 4 vezes (RN07) e não reenvia bounce (RN08). E tudo isso precisa ser seguro com vários workers rodando ao mesmo tempo.

**"Qual a parte mais complexa?"**
> O ciclo de disparo (`app/services/disparo.py`): trava no Redis para não rodar dois ciclos juntos, um job por regra por dia garantido por restrição única no banco, `SELECT ... FOR UPDATE SKIP LOCKED` para dois workers não pegarem a mesma comunicação, e commit logo após cada envio para não reenviar se o worker cair no meio.

**"O que tem de original?"**
> A régua como conceito central da interface (a linha do tempo D+N da tela da Régua), o envio real ligado por canal (`ENVIO_REAL_CANAIS`) para fazer uma demonstração segura, e o cliente simulado que imita bounce e falha temporária para testar o fluxo inteiro sem gastar com provedor.

**"Quem usaria isso?"**
> Operador (importa lotes e acompanha), gestor (cria as regras da régua e gerencia operadores) e administrador (usuários, auditoria, exclusão LGPD). São os três perfis do RBAC (RN06).

---

## 4. Critério 2: Documentação

**O que avaliam:** motivação, requisitos, modelagem, arquitetura, instruções e **registro de decisões técnicas** ("a ausência de registro indica falta de método").

**Onde está cada coisa:**

| Item pedido | Onde |
|---|---|
| Motivação e requisitos | `docs/RFC.md` (problema, personas, RF/RNF/RN) |
| Modelagem | RFC: diagrama ER, casos de uso, fluxos |
| Arquitetura | RFC: **C4** (contexto, contêineres); README com diagrama Mermaid |
| Instruções | README (como rodar), `back-end/DOC.md`, `front-end/README.md`, `deploy/README.md` (AWS passo a passo) |
| **Registro de decisões** | **RFC §8 "Implementação e desvios"** (cada desvio com motivo), `docs/DEPLOY.md` (região, Caddy, RDS), PRs com descrição, histórico do RFC (v1.0 → v1.1 → v1.2) |
| Testes de desempenho | `carga/README.md` com capturas reais |
| Teste manual | `front-end/ROTEIRO_TESTES.md` |

**Perguntas prováveis:**

**"Onde estão as decisões técnicas registradas?"**
> No RFC, seção 8: para cada coisa que mudou em relação à proposta (Caddy no lugar do Nginx, RDS, SendGrid/Twilio no lugar de SES/SNS, Vitest, sem exportar CSV por LGPD) tem o que foi feito e o motivo. O `DEPLOY.md` registra as decisões de infraestrutura, como a região Ohio e o custo. E cada mudança entrou por PR com descrição.

**"Por que não usou ADR?"**
> Eu concentrei as decisões no próprio RFC, que é versionado junto com o código (v1.0 → v1.2). O conteúdo de um ADR (contexto, decisão, consequência) está na seção 8. Separar em ADRs é uma melhoria de formato, não falta de registro.

**"A documentação bate com o código?"**
> Bate, porque está no mesmo repositório e muda no mesmo PR. O contrato da API é gerado pelo próprio FastAPI (`/openapi.json`), e os tipos do front foram conferidos nele.

> [!WARNING]
> O Portfolio Directions marca como **obrigatório** "documentação em wiki junto ao repositório". A sua está em Markdown **dentro** do repositório (pasta `docs/` e READMEs), não na aba Wiki do GitHub. Se perguntarem: "a documentação está versionada junto com o código, no próprio repositório, e muda no mesmo PR que o código; isso evita que a wiki fique desatualizada". Se tiver 15 minutos hoje, uma saída rápida é criar a Wiki do GitHub com uma página inicial que aponta para o RFC, o DEPLOY e os READMEs.

---

## 5. Critério 3: Qualidade técnica do código

**O que avaliam:** camadas e responsabilidades, boas práticas (linter, nomes, tratamento de erro), **testes que exercitam regra de negócio** e histórico de commits contínuo.

**Estrutura em camadas** (saiba apontar no VS Code):

| Camada | Back-end | Front-end |
|---|---|---|
| Entrada / rota | `app/api/*.py` (rotas, `role_required`) | `pages/*.tsx` |
| Contrato | `app/schemas/*.py` (Pydantic) | `lib/tipos.ts` |
| Regra de negócio | `app/services/` (`regua.py`, `disparo.py`, `dashboard.py`) | `lib/` (`regua.ts`, `lotes.ts`, `janela.ts`) |
| Dados | `app/models/domain.py` + `alembic/versions/` | `lib/api.ts` (`apiFetch`) |
| Integrações | `app/clients/` (SendGrid, Twilio, simulado; padrão **Strategy**) | n/a |
| Tarefas assíncronas | `app/worker/` (Celery) | `hooks/useApi.ts` (polling) |

**Teste de regra de negócio para mostrar** (é o que a banca quer ver): `back-end/tests/test_elegiveis.py`. Os nomes contam a regra:
- `test_so_quem_tem_exatamente_o_prazo_da_regra`
- `test_quem_ja_recebeu_hoje_no_canal_sai_da_lista` (RN03)
- `test_tentativa_sem_sucesso_nao_conta_e_permite_reenvio`
- `test_envio_em_outro_canal_nao_bloqueia`
- `test_envio_de_ontem_nao_bloqueia_hoje`

Outros bons exemplos: `test_disparo.py` (reenvio, bounce, janela, feriado), `test_processar_lote.py` (validação de CPF/CNPJ, linha com vários erros), `test_migracoes.py` (as migrações sobem e descem).

**Boas práticas para citar:** ESLint sem avisos e TypeScript estrito no front; SonarCloud com Quality Gate (os PRs #53 a #56 resolveram issues de manutenibilidade, como complexidade cognitiva); Conventional Commits; erros de validação devolvidos em português (422) e tratados em `ApiError` no front.

**Histórico:** ~330 commits, 56 PRs, git-flow (`feature/*` → `develop` → PR → `main`), mensagens no padrão `feat:`, `fix:`, `docs:`, `refactor:`, `test:`.

**Perguntas prováveis:**

**"Seus testes testam regra de negócio ou só cobrem linha?"**
> Testam regra. Por exemplo, em `test_elegiveis.py` cada teste é uma regra: só entra quem tem exatamente o atraso da regra, quem já recebeu hoje no canal sai da lista, mas uma tentativa que falhou não conta. Se alguém mudar a regra RN03, esses testes quebram. Os testes rodam contra um PostgreSQL de verdade, não contra mock do banco.

**"Se a regra mudar, qual teste falha?"**
> Se eu mudar a elegibilidade de "exatamente N dias" para "N dias ou mais", falha o `test_so_quem_tem_exatamente_o_prazo_da_regra`. Se eu tirar a checagem de "já recebeu hoje", falha o `test_quem_ja_recebeu_hoje_no_canal_sai_da_lista`. *(Se pedirem para mostrar ao vivo: em `app/services/regua.py`, troque `Devedor.data_vencimento == dia - timedelta(days=regra.dias_atraso)` por `<=` e rode `pytest tests/test_elegiveis.py` no venv. Depois desfaça com `git checkout -- app/services/regua.py`.)*

**"Qual foi o bug mais difícil?"**
> Um impasse que o teste de carga revelou: com 100 usuários, requisições ficavam 30 s paradas e caíam com `QueuePool limit ... timeout 30`. A causa: as rotas são síncronas, então o FastAPI roda a dependência `get_current_user` numa thread e a rota em outra, as duas do mesmo threadpool (40 threads por processo), enquanto o pool do banco tem 10 conexões. O `get_current_user` lia o usuário e **mantinha a conexão presa** até a rota terminar. Sob carga, as 40 threads esperavam conexão e as 10 conexões esperavam thread, até o timeout de 30 s. A correção (`app/api/deps.py`, fim do `get_current_user`) foi devolver a conexão ao pool antes da rota rodar: `db.expunge(usuario)` (mantém os dados já lidos) e `db.rollback()`. O comentário no código explica isso.

**"Por que padrão Strategy nos provedores?"**
> Todos os clientes (SendGrid, Twilio, simulado) implementam a mesma interface (`app/clients/base.py`). O disparo não sabe qual está usando. Por isso troco envio real por simulado por configuração, sem `if` espalhado, e testo o fluxo inteiro sem enviar nada.

---

## 6. Critério 4: Infraestrutura e engenharia

Esse é o critério em que o projeto é mais forte. Base: PA §6 (AWS) e PA §7 (CI/CD). Leia de novo hoje.

**Checklist do critério × sua evidência:**

| A banca procura | Você tem |
|---|---|
| Versionamento (branches, issues) | git-flow, `main` protegida por Ruleset (exige PR + 4 checks), Dependabot |
| CI/CD | GitHub Actions: 4 jobs de qualidade + Deploy com aprovação manual (ambiente `producao`) |
| Monitoramento | `/health` (Postgres/Redis/RabbitMQ), `/metrics` (Prometheus), tela de Monitoramento, Grafana (local; produção na `develop`, ver §1) |
| Segurança | HTTPS (Let's Encrypt), JWT em cookie httpOnly, bcrypt, RBAC, Fernet, bloqueio de login, segredos fora do Git, security groups |
| DevOps | Docker + Compose, imagens no GHCR com tag do commit, rollback por tag, EC2 + RDS documentados passo a passo |

**Perguntas difíceis (além das de PA §11):**

**"O Portfolio Directions proíbe deploy via SSH. Seu deploy usa SSH?"**
> O deploy é feito **pelo pipeline**, não por mim. O que o Directions proíbe é o deploy manual por SSH ou FTP, copiando arquivo na mão. No meu caso, o merge na `main` dispara o GitHub Actions: ele constrói as imagens, publica no GHCR e usa SSH só como **transporte** para mandar o servidor fazer `docker compose pull` e `up`. A chave fica no segredo do ambiente, o `known_hosts` é fixado (contra servidor falso), e cada deploy exige minha aprovação e fica registrado no Actions. Como evolução, daria para trocar por AWS SSM ou um agente na EC2 que puxa a imagem, sem porta 22 aberta.

**"Por que a porta 22 está aberta para 0.0.0.0/0?"**
> Porque o runner do GitHub Actions não tem IP fixo. A mitigação é: só chave (sem senha), `known_hosts` fixado e chave guardada só no segredo do ambiente. Em produção real eu restringiria com SSM Session Manager e fecharia a 22.

**"Como você monitora a produção?"**
> Três níveis. O Docker faz healthcheck de cada contêiner e reinicia se cair. A API tem `/health`, que testa Postgres, Redis e RabbitMQ, e o próprio deploy só termina verde se o `/health` responder. E tem `/metrics` no formato Prometheus (requisições, latência, comunicações por status), que o Grafana mostra num painel pronto. O Grafana não fica na internet: só abre por túnel SSH.

**"Por que não usou Terraform (infraestrutura como código)?"**
> Criei a infraestrutura pelo console e documentei cada passo no `deploy/README.md`, com o script `preparar-ec2.sh` para o servidor. Para um ambiente só, foi o caminho mais rápido. Terraform é o próximo passo se eu precisar recriar o ambiente em São Paulo para a Consulth.

**"O que acontece se o SendGrid cair?"**
> O envio dá falha temporária, a comunicação fica pendente e é reenviada em 30 minutos, até 4 tentativas (RN07). Se cair fora da janela, vai para a próxima janela válida. Nada se perde, porque a comunicação está gravada no banco antes do envio.

**"Como rodaria o pipeline manualmente, e não a cada merge?"** *(pergunta 20 do guia da prova de autoria)*
> Acrescentaria `workflow_dispatch:` no bloco `on:` do `ci.yml` (botão "Run workflow" no Actions). Para o deploy deixar de ser automático, tiraria o `push` da `main` do gatilho do job de Deploy e deixaria só o `workflow_dispatch`. Hoje já existe um controle manual: o ambiente `producao` exige minha aprovação.

**"E se um teste falhar no pipeline?"**
> O job fica vermelho, o Ruleset bloqueia o merge do PR na `main` e o Deploy nem começa, porque depende dos quatro jobs (`needs`). O mesmo vale se o Quality Gate do SonarCloud reprovar.

---

## 7. Critério 5: Ética, integridade e autoria (eliminatório)

**Três pontos para ter na ponta da língua:**

1. **Autoria e uso de IA.** O guia da disciplina permite assistente de IA desde que você domine o resultado. Se perguntarem, responda com tranquilidade:
   > "Usei o Claude Code como assistente durante o desenvolvimento, para revisar código, discutir alternativas e acelerar partes repetitivas. As decisões de arquitetura, o escopo, os requisitos com a Consulth, os testes e o deploy foram meus, e eu respondo por cada linha. Passei pela prova de autoria explicando o código."
2. **LGPD** (a norma "Core" do `normas.md`). Medidas por projeto:
   - valor da dívida **criptografado na aplicação** (Fernet) além da criptografia do disco e do RDS;
   - TLS até o banco; RDS sem acesso público;
   - **exclusão completa do devedor** (art. 18) só pelo administrador;
   - **auditoria** de ações com usuário e IP;
   - **sem exportar CSV** de devedores (arquivo solto com dado pessoal);
   - CPF e conteúdo de mensagem fora dos logs;
   - minimização: o dashboard não agrega valores em R$;
   - **só dados fictícios** no TCC; a demo real usou apenas e-mails de quem aceitou receber.
3. **Resultados não falsificados.** Os números de desempenho são de execuções reais com capturas em `docs/imagens/carga/`, e o relatório registra também o teste de estresse que **não** passou (P95 de 976 ms e 1,6% de falhas), como limite da máquina. Isso mostra honestidade.

**"Seus dados estão nos EUA (Ohio). Isso fere a LGPD?"**
> Para o TCC, não, porque os dados são fictícios. Para uso real, a LGPD permite transferência internacional com salvaguardas (art. 33), mas o melhor seria recriar em São Paulo (`sa-east-1`). O código não depende da região. Escolhi Ohio por custo, com créditos limitados.

**Licenças** (também citadas no `normas.md`): todas as dependências são de código aberto com licenças permissivas (FastAPI, React, PostgreSQL, Caddy etc.). O repositório não tem um arquivo `LICENSE` próprio; se perguntarem, "o código é da parceria com a Consulth, a licença seria definida com ela".

**Acessibilidade (WCAG, também "Core")**: a interface usa rótulos e atributos `aria-`/`role` (~200 no front), contraste alto (preto/branco/slate), estado nunca indicado só por cor (há texto no selo) e, nos gráficos, sucesso em grafite e falha em vermelho, por causa do daltonismo (verde × vermelho). Modais fecham com Esc.

---

## 8. Critério 6: Apresentação, demo e pôster

- **Demonstração em produção** é exigida ("sistema acessível e operante em ambiente produtivo"; AWS é aceito; Vercel/Netlify/Render não). Use o site real, não o local.
- **Plano B** se a internet falhar: rodar local (`docker compose up -d` no back-end + `npm run dev`) com o notebook já preparado, e as capturas do README (`docs/imagens/`) abertas.
- **Pôster**: autoexplicativo, QR Code funcionando, identidade visual coerente com o sistema (preto/branco/slate, IBM Plex Sans).
- **Domínio técnico** = "justificar arquitetura, linguagem, bibliotecas e métricas". Para cada tecnologia, tenha **uma frase de porquê** (PA §3.1 e §9).

**Justificativas em uma frase:**

| Tecnologia | Por quê |
|---|---|
| Python + FastAPI | Validação automática com Pydantic, documentação OpenAPI gerada, assíncrono, e o ecossistema Python para planilhas (pandas/openpyxl) |
| PostgreSQL | Relacional (devedor → comunicações → jobs → regras), restrições únicas que garantem regra de negócio, `FOR UPDATE SKIP LOCKED` |
| RabbitMQ + Celery | Tarefa demorada fora da requisição; o worker cai e a tarefa não se perde (`acks_late`) |
| Redis | Dado temporário com expiração: tokens revogados, trava do ciclo, contador de login |
| React + TypeScript + Vite | Tipagem evita erro de contrato com a API; Vite compila rápido |
| Caddy | HTTPS automático com renovação, proxy reverso em ~40 linhas |
| AWS EC2 + RDS | Controle da arquitetura (o Directions veta Vercel/Netlify) e banco gerenciado com backup e criptografia |
| k6 | Teste de carga em código, versionado e repetível |

---

## 9. Pontos fracos: como responder com honestidade

Saber as limitações e o motivo de cada uma conta a favor. Nunca negue: diga o motivo e o próximo passo.

| Se perguntarem... | Resposta |
|---|---|
| "SMS e WhatsApp funcionam de verdade?" | "Estão implementados com a Twilio e testados com cliente simulado. Não configurei a conta: o WhatsApp de produção exige templates aprovados pela Meta, e o SMS custa por mensagem. O e-mail real funciona, e fiz a demonstração com envio real em 30/11." |
| "Como sabe que a mensagem foi entregue?" | "Hoje, 'enviado' = aceito pelo provedor. O status `entregue` já existe no modelo, reservado para os webhooks dos provedores, que são trabalho futuro." |
| "E se a EC2 cair?" | "Instância única e banco Single-AZ: o sistema fica fora até recuperar. Os contêineres voltam sozinhos se a máquina reiniciar. Para produção real: Multi-AZ, Auto Scaling e balanceador." |
| "Tem CSP?" | "Não. Os cabeçalhos HSTS e o cookie httpOnly estão aplicados; a CSP está registrada como pendência no RFC §8.3, porque precisa testar o Recharts e as fontes." |
| "E a retenção de 90 dias da auditoria?" | "Prevista no RFC e não implementada; seria uma tarefa diária do Celery Beat apagando registros antigos." |
| "O bundle do front tem 700 kB." | "É o Recharts. A melhoria é code-splitting por página com `React.lazy`." |
| "Por que o domínio é DuckDNS?" | "Domínio gratuito, suficiente para o certificado do Let's Encrypt. Em produção real, domínio próprio." |
| "Teve incidente em produção?" | "Sim: o site ficou fora na tarde de 17/11, e na demo de 30/11 descobri que a EC2 estava com uma imagem antiga. Diagnostiquei pelos logs e pelo `docker compose ps`, resolvi com `docker compose pull`, e documentei o diagnóstico no `deploy/README.md`." |
| "Usou Kanban, issues?" | Responda conforme o que você realmente usou (GitHub Projects, Trello, quadro das orientações). Os PRs descrevem cada entrega. |

> [!CAUTION]
> **Pendente de segurança:** trocar a chave do SendGrid (o final dela apareceu num print). Se tiver 10 minutos hoje: gere uma chave nova no SendGrid, troque no `~/cobranca/.env`, `docker compose up -d`, teste com `app.testar_provedores email` e apague a antiga. Se perguntarem sobre segredos, você pode citar isso como exemplo de rotação de chave.

---

## 10. Números para saber de cor

| Número | O que é |
|---|---|
| **800+** testes no back-end, ~**97%** de cobertura | pytest, PostgreSQL real; mínimo do CI: 80% |
| **71** testes no front, ~**91%** | Vitest + Testing Library; mínimo do CI: 80% |
| **P95 75 a 99 ms**, 0% de falhas | 100 usuários (RNF01/RNF02, meta < 300 ms) |
| **P95 225 ms** | com ~55.000 devedores na base |
| **115,7 s** para 50.000 linhas | ~25.900 registros/min (RNF03, meta > 10.000/min) |
| **4 + 1** jobs no CI/CD | testes + Sonar, migrações, build Docker, front; Deploy |
| **6** contêineres em produção | Caddy, API, worker, beat, Redis, RabbitMQ (+ Prometheus e Grafana se fizer o deploy) |
| **5** migrações (0001 a 0005) | Alembic |
| **5 min** | intervalo do ciclo de disparo (seg a sex, 8h às 19h55) |
| **4** tentativas, **30 min** entre elas | reenvio (RN07) |
| **15 min / 7 dias** | access token / refresh token |
| **5** falhas de login | bloqueio temporário (HTTP 429) |
| **3** perfis | administrador, gestor, operador |
| ~**330** commits, **56** PRs | histórico |
| **US$ 16/mês** | orçamento com alertas; créditos até 05/2027 |

---

## 11. Plano de estudo (ordem e tempo)

| Bloco | Tempo | O quê |
|---|---|---|
| 1 | 1 h | §1 deste guia: checklist da produção e dados da demo. **Faça antes de estudar**, porque descobrir um problema amanhã é pior. |
| 2 | 30 min | Treinar o pitch de 30 s e de 2 min **em voz alta**, 3 vezes cada (§2). |
| 3 | 45 min | Ensaiar a demo de 5 minutos no site real, cronometrando. Falar o "porquê" em cada tela. |
| 4 | 1 h | Reler PA §2, §6 e §7 (arquitetura, AWS, deploy) e explicar o caminho de uma requisição desenhando no papel, sem olhar. |
| 5 | 45 min | §9 (pontos fracos) e §6 (perguntas difíceis de infra). São as que mais derrubam. |
| 6 | 30 min | Abrir no VS Code `disparo.py`, `regua.py` e `test_elegiveis.py` e explicar cada um em voz alta. |
| 7 | 15 min | §10 (números). Revisar de manhã de novo. |

**Na hora:**
- Se não souber, diga o que sabe e **onde está no código** ("isso fica no `ci.yml`, no job de deploy..."). Mostrar o arquivo real responde melhor que explicação.
- Não mostre `.env` nem segredos. Se precisar: `sed -E 's/=.+/=***/' .env`.
- Comece pelo problema, não pela tecnologia. A comunidade (10%) avalia **clareza e originalidade**.
- Leve carregador, adaptador HDMI e o celular com o site aberto.

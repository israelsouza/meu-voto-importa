# Meu Voto Importa: planejamento do MVP

> Plataforma que traduz projetos de lei em linguagem simples, mostra argumentos a favor e contra com base em dados oficiais e deixa o cidadão votar. *(Pós-MVP: comparar a opinião do cidadão com o voto real dos parlamentares.)*

---

## 1. Problema

O e-Cidadania do Senado já permite votar em proposições, mas:

- o login falha com frequência;
- a descrição do projeto é escrita em juridiquês;
- o clique leva direto ao PDF da proposta;
- não há uma explicação neutra do **impacto** nem dos **argumentos de cada lado**.

O resultado é que o cidadão comum não entende o que está sendo votado e não acompanha como seus representantes votam.

## 2. Decisão de escopo: começar pelo federal

A ordem é **federal → estadual → municipal**.

O motivo é que o nível federal tem as melhores fontes de dados abertos:

| Nível | Fonte | Situação |
|---|---|---|
| Câmara dos Deputados | API REST de Dados Abertos (`dadosabertos.camara.leg.br/api/v2`) | JSON, documentada, com proposições, tramitação, votações e votos nominais por deputado |
| Senado Federal | Dados Abertos do Senado (`legis.senado.leg.br/dadosabertos`) | XML/JSON, com matérias, votações e votos por senador |
| Assembleias estaduais | Cada uma tem seu portal | Formatos diferentes; algumas sem API, o que exigiria scraping |
| Câmaras municipais | Portais próprios, muitas vezes só PDF | Pouca padronização, a parte mais difícil |

Começar pelo federal permite validar o produto com dados confiáveis. Estados e municípios entram depois, por meio de **adaptadores** (ver arquitetura), começando pelos que tiverem API.

## 3. MVP (fase 1, federal)

### Dentro do escopo
1. **Feed "em votação agora"**: proposições com votação prevista ou em tramitação ativa na Câmara e no Senado.
2. **Página da proposição**:
   - resumo em linguagem simples (3 a 5 linhas);
   - "o que muda na prática" (quem é afetado e como);
   - argumentos **a favor** e **contra**, cada um com fonte oficial (justificativa do autor, pareceres de comissão, notas técnicas das consultorias da Câmara e do Senado, IBGE, TCU etc.);
   - link para o texto original e para a tramitação.
3. **Voto do cidadão**: a favor, contra ou neutro, um por conta e proposição.
4. **Resultado**: votos da plataforma comparados com o resultado oficial da votação (aprovado ou rejeitado).
5. **Proteção contra bots e fraude** (seção 6).

### Fora do MVP
- **Comparação com parlamentares** (voto nominal e "meus representantes"): primeiro extra depois do MVP.
- Estados e municípios.
- Comentários e fórum, que exigem moderação.
- App mobile (o site será responsivo e PWA).
- Notificações por e-mail ou push (fase 2).

## 4. Arquitetura e stack

```
[APIs Câmara/Senado] → [Coletores (GitHub Actions, cron)] → [Normalizador] → PostgreSQL
                                                         ↓
                                             [Pipeline IA: resumo + argumentos]
                                                         ↓
                                             [Revisão/flag] → publicado
[Next.js (front)] ⇄ [API (NestJS)] ⇄ PostgreSQL
           ↑
   Cloudflare (WAF, Turnstile, rate limit, CDN)
```

| Camada | Tecnologia | Motivo |
|---|---|---|
| Front | Next.js + TypeScript + Tailwind | SSR e SEO para que as páginas de proposição sejam indexadas e compartilháveis |
| API | NestJS (Node + TS) | Estrutura modular, validação e testes |
| Banco | PostgreSQL + Prisma | Dados relacionais (proposição, votação, parlamentar, voto) |
| Coleta | Scripts agendados no GitHub Actions (Redis + BullMQ só na expansão) | Jobs de coleta com retry, respeitando o rate limit das APIs públicas |
| IA | Claude API | Resumos e extração de argumentos **com citação da fonte** |
| Gráficos | Recharts ou ECharts | Resultados, comparativos e alinhamento com parlamentares |
| Segurança | Cloudflare (WAF, Turnstile, rate limiting) | Proteção contra bots e ataques |
| Auth | E-mail com link mágico ou OAuth (Google) | Login simples, sem senha para esquecer |
| Infra | Ver seção 4.1 | Custo zero ou quase zero no início |
| Observabilidade | Logs estruturados (Pino) + **Axiom** (logs) + Sentry (erros, opcional) | Axiom tem retenção maior no plano gratuito (confirmar os limites atuais no site) |
| CI/CD | GitHub Actions | Lint, testes e deploy |

> Repositório: **monorepo** (decidido).

### 4.1 Infra (proposta em discussão)

O problema de colocar tudo na Vercel é que ela roda funções **serverless**: atende bem requisições HTTP curtas, mas não mantém processos rodando (workers do BullMQ) e, no plano gratuito, o cron roda só uma vez por dia. Por isso a coleta sai da Vercel.

| Peça | Onde | Observação |
|---|---|---|
| Front (Next.js) | Vercel | Plano Hobby, adequado a projeto pessoal e não comercial |
| API (NestJS) | Vercel, como outro projeto do monorepo | NestJS roda como função serverless; requisições curtas cabem bem |
| Banco e Auth | **Supabase** (decidido) | Postgres + Auth pronto (seção 6). Para não pausar por inatividade no plano gratuito, o próprio coletor agendado já escreve no banco com frequência, o que funciona como "keep-alive". Na Vercel, usar a **URL do pooler** (Supavisor) para que as funções serverless não esgotem as conexões |
| Coletores (Câmara/Senado) | **GitHub Actions agendado** (cron a cada X horas) | Gratuito; roda o script de coleta e grava no banco. Dispensa Redis e BullMQ no MVP |
| Cache | Ver abaixo | Em camadas, do mais barato ao mais caro |
| Pipeline de IA | Mesmo job do GitHub Actions, depois da coleta | Gera os resumos das proposições novas |

**Cache em camadas:**
1. **CDN + ISR do Next.js** (MVP): feed e páginas de proposição são iguais para todos e mudam poucas vezes por dia. Ficam em cache na borda e são regeradas quando o coletor traz novidade (revalidação sob demanda). Resolve a maior parte das leituras sem tocar no banco.
2. **Contagem de votos** (MVP): uma tabela ou view materializada com os totais por proposição, atualizada a cada voto ou em intervalos curtos, em vez de rodar `COUNT(*)` a cada acesso.
3. **Redis (Upstash)** (só se precisar): rate limit por conta, contadores em tempo real com muito tráfego, dados quentes. Entra quando as métricas mostrarem o banco sob pressão.

**Simplificação:** Redis e BullMQ saem do MVP e voltam só se a coleta crescer (estados e municípios). Se um dia precisar de processo contínuo, a alternativa é uma VPS pequena com Docker, ou a AWS que você já usa.

### Padrão de adaptadores (prepara a expansão)
Cada fonte implementa a mesma interface, por exemplo `FonteLegislativa { listarProposicoes(), obterVotacoes(), obterVotos() }`. A fase 1 terá `CamaraAdapter` e `SenadoAdapter`. Adicionar a ALESP ou uma câmara municipal depois será **criar um novo adaptador**, sem mexer no resto do sistema. Isso também rende um bom ponto para entrevistas.

## 5. Modelo de dados (inicial)

- `Casa` (Câmara, Senado; depois assembleias e câmaras municipais)
- `Parlamentar` (casa, partido, UF)
- `Proposicao` (casa, tipo/número/ano, ementa original, status, link)
- `ResumoIA` (proposição, resumo, impacto, versão do modelo, status de revisão)
- `Argumento` (proposição, lado, texto, **fonte_url**)
- `Votacao` (proposição, data, resultado oficial)
- `VotoParlamentar` (votação, parlamentar, voto)
- `Usuario` (dados mínimos)
- `VotoCidadao` (usuário, proposição, voto, data)

## 6. Login e proteção contra bots

Expectativa realista: sem login gov.br não dá para garantir "um CPF, um voto". O resultado é uma **enquete qualificada**, não um plebiscito, e isso precisa estar claro na interface.

### Duas coisas diferentes
- **Login (quem é você):** Google OAuth e/ou link mágico por e-mail. **Não existe senha** nem cadastro com formulário. O "cadastro" acontece no primeiro login.
- **Proteções (é uma pessoa real? é suspeito?):** camadas em volta do login e do voto. Não substituem o login.

O "e-mail verificado" vem de graça nos dois casos: o Google já entrega o e-mail verificado, e no link mágico a pessoa só entra se abrir o link no próprio e-mail.

### Onde cada proteção entra

| Momento | O que acontece | Proteções |
|---|---|---|
| **Navegar (sem login)** | Lê o feed, os resumos e os resultados | Cloudflare WAF, rate limit por IP, cache na CDN |
| **Entrar com Google** | OAuth → cria a conta no primeiro acesso | O Google já faz a verificação anti-bot; coleta-se o hash do fingerprint do dispositivo |
| **Entrar com link mágico** | Digita o e-mail → recebe o link → clica | **Turnstile** no formulário do e-mail; bloqueio de e-mail descartável; rate limit de envio por IP e e-mail; hash do fingerprint |
| **Votar** | Escolhe a favor, contra ou neutro e confirma o consentimento LGPD | Sessão obrigatória; Turnstile invisível; um voto por conta e proposição (restrição no banco); rate limit por conta |
| **Depois (job)** | Analisa os votos | Pontuação de confiança e detecção de anomalias |

### Pontuação de confiança (simples no MVP)
Pontos para conta Google, idade da conta e fingerprint não compartilhado com outras contas. Perde pontos quem tem muitas contas no mesmo dispositivo ou vota em rajada. O resultado pode mostrar "todos os votos" e "contas com alta confiança". Nada é bloqueado só pelo fingerprint: ele é um **sinal**, não uma prova.

### Detecção de anomalias
Pico de votos numa proposição em poucos minutos, ou vindo de muitas contas novas, coloca esses votos em quarentena para análise.

### Implementação sugerida
- **Supabase Auth** (decidido): já tem Google OAuth, link mágico e integração nativa com Turnstile.
- Fingerprint: FingerprintJS open source, guardando **só o hash** (também é dado pessoal, então precisa constar na política de privacidade).

## 7. LGPD: atenção especial

**Opinião política é dado pessoal sensível** (LGPD, art. 5º, II), e o voto vinculado a um usuário se enquadra nisso. Por isso:

- consentimento específico e destacado ao votar (art. 11, I);
- coletar o mínimo: não pedir CPF, endereço ou nome completo no MVP;
- **nunca expor votos individuais**, só agregados;
- avaliar a pseudonimização do vínculo entre usuário e voto (guardar um hash, por exemplo);
- permitir excluir a conta e os votos;
- ter política de privacidade clara.

Isso também vale como diferencial no currículo ("privacy by design").

## 8. IA com responsabilidade (neutralidade)

O maior risco do produto é parecer tendencioso. Regras:

- o prompt exige **neutralidade** e o mesmo número de argumentos para cada lado;
- **todo argumento precisa de fonte** (URL oficial); argumento sem fonte é descartado;
- o texto original fica sempre a um clique;
- selo "resumo gerado por IA, revisado em DD/MM" e botão "reportar erro";
- versionar os resumos (modelo e prompt usados) para auditoria;
- no início, revisar manualmente antes de publicar (fluxo rascunho → publicado).

## 9. Roadmap

| Fase | Entrega |
|---|---|
| **0. Fundação** | Repositório, Docker, CI, coletor da Câmara salvando no Postgres |
| **1. Leitura** | Feed + página da proposição + resumo IA (sem login) |
| **2. Participação** | Login, voto do cidadão, Cloudflare e anti-bot, LGPD |
| **3. Senado** | Adaptador do Senado + gráficos de resultado |
| **4. Polimento** | SEO, PWA, observabilidade, testes E2E, deploy público |
| **4.5 Extra pós-MVP** | Votos nominais, "meus representantes", alinhamento cidadão × parlamentar |
| **5. Expansão** | Primeiro adaptador estadual (assembleia com API) |
| **6. Municipal** | Câmara municipal (provavelmente com scraping ou OCR de PDFs) |

## 10. Como apresentar no currículo

> **Meu Voto Importa**: plataforma cívica que coleta dados abertos da Câmara e do Senado, usa IA para traduzir projetos de lei em linguagem simples, com argumentos sempre baseados em fontes oficiais, e permite ao cidadão votar e comparar sua posição com o resultado oficial. Arquitetura com adaptadores para expansão a estados e municípios, ingestão agendada de dados, proteção contra bots (Cloudflare Turnstile/WAF, fingerprint, detecção de anomalias) e tratamento de dados sensíveis conforme a LGPD.
> *Next.js · NestJS · PostgreSQL · Claude API · Cloudflare · Docker · GitHub Actions*

Quando houver números, acrescentar métricas como "X proposições processadas automaticamente" ou "tempo de leitura reduzido de ~20 min (PDF) para ~1 min".

## 11. Decisões em aberto

- [ ] Nome final e domínio.
- [ ] Auth: link mágico, Google OAuth ou os dois? 
- [x] Monorepo.
- [x] Infra: Vercel (front e API) + Supabase (banco e auth) + GitHub Actions (coleta).
- [ ] Revisão manual dos resumos: até quando? 
- [ ] Qual assembleia estadual será a primeira na fase 5 (verificar quais têm API)?

a maioria das perguntas nao sao impeditivas para iniciarmos o desenvolvimento, depois respondo as demais. acredito apenas que o ponto crucial é analisarmos o auth e como ficaria cada cenario
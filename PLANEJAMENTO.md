# Meu Voto Importa: planejamento do MVP

> Plataforma que traduz projetos de lei em linguagem simples, mostra argumentos a favor e contra com base em dados oficiais e deixa o cidadão votar e comparar sua opinião com o voto real dos parlamentares.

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
4. **Resultado**: votos da plataforma comparados com o resultado oficial e com o voto nominal de cada parlamentar.
5. **"Meus representantes"**: o usuário escolhe sua UF e vê como os deputados e senadores do estado votaram e quanto o voto deles coincide com o seu.
6. **Proteção contra bots e fraude** (seção 6).

### Fora do MVP
- Estados e municípios.
- Comentários e fórum, que exigem moderação.
- App mobile (o site será responsivo e PWA).
- Notificações por e-mail ou push (fase 2).

## 4. Arquitetura e stack

```
[APIs Câmara/Senado] → [Coletores (jobs agendados)] → [Fila] → [Normalizador] → PostgreSQL
                                                         ↓
                                             [Pipeline IA: resumo + argumentos]
                                                         ↓
                                             [Revisão/flag] → publicado
[Next.js (front)] ⇄ [API (NestJS)] ⇄ PostgreSQL / Redis
           ↑
   Cloudflare (WAF, Turnstile, rate limit, CDN)
```

| Camada | Tecnologia | Motivo |
|---|---|---|
| Front | Next.js + TypeScript + Tailwind | SSR e SEO para que as páginas de proposição sejam indexadas e compartilháveis |
| API | NestJS (Node + TS) | Estrutura modular, validação e testes |
| Banco | PostgreSQL + Prisma | Dados relacionais (proposição, votação, parlamentar, voto) |
| Cache e fila | Redis + BullMQ | Jobs de coleta, retry e rate limit das APIs públicas |
| IA | Claude API | Resumos e extração de argumentos **com citação da fonte** |
| Gráficos | Recharts ou ECharts | Resultados, comparativos e alinhamento com parlamentares |
| Segurança | Cloudflare (WAF, Turnstile, rate limiting) | Proteção contra bots e ataques |
| Auth | E-mail com link mágico ou OAuth (Google) | Login simples, sem senha para esquecer |
| Infra | Docker; front na Vercel ou Cloudflare Pages; API e banco em Railway, Render ou Fly.io | Custo baixo no início |
| Observabilidade | Logs estruturados (Winston/Pino) + Better Stack ou Sentry | Você já usou no projeto da Karla |
| CI/CD | GitHub Actions | Lint, testes e deploy |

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

## 6. Proteção contra bots e fraude

Expectativa realista: sem login gov.br não dá para garantir "um CPF, um voto". O resultado é uma **enquete qualificada**, não um plebiscito. Isso precisa estar claro na interface. O objetivo é tornar a fraude cara:

1. **Cloudflare Turnstile** no cadastro e no voto, sem captcha chato.
2. **WAF e rate limiting** por IP e por conta.
3. **Fingerprint do dispositivo** no cadastro, como sinal de risco (várias contas no mesmo dispositivo) e não como bloqueio absoluto.
4. **E-mail verificado** obrigatório para votar e bloqueio de domínios de e-mail descartável.
5. **Pontuação de confiança** da conta: idade da conta, verificação, padrão de uso. O resultado exibido pode separar "todos os votos" de "contas verificadas".
6. **Detecção de anomalias**: picos de votos em poucos minutos geram alerta e quarentena.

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
| **3. Comparação** | Senado, votos nominais, "meus representantes", gráficos |
| **4. Polimento** | SEO, PWA, observabilidade, testes E2E, deploy público |
| **5. Expansão** | Primeiro adaptador estadual (assembleia com API) |
| **6. Municipal** | Câmara municipal (provavelmente com scraping ou OCR de PDFs) |

## 10. Como apresentar no currículo

> **Meu Voto Importa**: plataforma cívica que coleta dados abertos da Câmara e do Senado, usa IA para traduzir projetos de lei em linguagem simples, com argumentos sempre baseados em fontes oficiais, e permite ao cidadão votar e comparar sua posição com a dos parlamentares. Arquitetura com adaptadores para expansão a estados e municípios, filas para ingestão de dados, proteção contra bots (Cloudflare Turnstile/WAF, fingerprint, detecção de anomalias) e tratamento de dados sensíveis conforme a LGPD.
> *Next.js · NestJS · PostgreSQL · Redis/BullMQ · Claude API · Cloudflare · Docker · GitHub Actions*

Quando houver números, acrescentar métricas como "X proposições processadas automaticamente" ou "tempo de leitura reduzido de ~20 min (PDF) para ~1 min".

## 11. Decisões em aberto

- [ ] Nome final e domínio.
- [ ] Auth: link mágico, Google OAuth ou os dois?
- [ ] Monorepo (Turborepo) ou repositórios separados para front e API?
- [ ] Revisão manual dos resumos: até quando?
- [ ] Qual assembleia estadual será a primeira na fase 5 (verificar quais têm API)?

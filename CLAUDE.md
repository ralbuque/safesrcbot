# CLAUDE.md: contexto do projeto (bot multi-contas do X)

> Este arquivo é a memória do projeto para qualquer instância do Claude (ou pessoa) que for mexer aqui.
> **Mantenha-o atualizado**: ao mudar comportamento, configuração ou decisões, atualize a seção correspondente
> e acrescente uma linha no "Registro de decisões" no fim.

## ⚠️ Estado atual (29/12/2026): em migração para o loop do ANCAPSI

O dono decidiu **reconstruir este projeto do zero dentro do loop do ANCAPSI** (`~/Git/ancapsi`, outro projeto dele, também feito pelo Claude). Este repositório passa a ser **referência**: as premissas, as regras editoriais, os dados e as lições aprendidas daqui devem ser levados para lá. O código pode ser reaproveitado no que fizer sentido, mas não é obrigatório manter a arquitetura.

**Para a instância do Claude que vai fazer a migração no ANCAPSI: leia esta seção inteira primeiro.** O resto do arquivo descreve como o sistema atual funciona.

### Por que migrar (palavras do dono, resumidas)

1. **O tempo do dono é muito caro.** Ele viaja muito e opera quase tudo pelo celular.
2. **Editar o post antes de aprovar é a maior dor.** Hoje o rascunho chega como issue do GitHub; editar o texto dentro do bloco `~~~text` e adicionar a label `aprovado` funciona, mas é trabalhoso no celular e até no computador. Ele edita "muitas vezes", não de vez em quando.
3. **O agendamento do GitHub Actions não é confiável.** Execuções agendadas atrasam 30–60 min ou simplesmente não rodam. Já foi mitigado (cron a cada 20 min + horário pendente com tolerância de 4 h), mas a sensação continua sendo de "às vezes roda, às vezes não".
4. **Ele quer um processo mais automatizado** e aceita gastar mais para isso. O custo baixo do GitHub Actions deixou de ser o critério principal.

### O que o novo sistema precisa resolver

- **Revisão rápida no celular:** ver o rascunho, ajustar uma palavra e aprovar em poucos toques, sem editar markdown nem mexer em labels. Idealmente com sugestão de reescrita por instrução curta ("mais curto", "mais irônico", "troque o fim").
- **Agendamento confiável** no loop do ANCAPSI, com aviso quando algo não rodar.
- **Menos edição necessária:** aprender com as edições do dono (comparar rascunho × texto aprovado e realimentar o prompt de cada conta). Hoje o `historico.json` guarda só o texto final; o rascunho original se perde na edição. Vale guardar os dois no sistema novo.

### Premissas que continuam valendo (não mudar sem discutir com o dono)

- **4 contas, todas em português do Brasil** (detalhes na tabela de "Objetivo", abaixo). O id interno nem sempre é o @: `safesrc` publica como **@ralbuque**.
- **Contas políticas com revisão humana.** @ancapsu, @palacioassombra e @mundoemrevo foram combinadas em 26/10/2026 com aprovação humana post a post, porque conteúdo político persuasivo publicado por IA sem revisão traz risco de desinformação e de suspensão das contas pelas regras de manipulação de plataforma do X. O objetivo da migração é tornar a revisão **mais rápida**, não eliminá-la. Se o dono quiser remover a revisão dessas contas, discuta os riscos com ele antes de implementar. Só a @ralbuque publica sozinha.
- **Fato sempre ancorado em fonte lida na pesquisa** (`fonte_url`), mesmo quando o post sai sem link; a fonte aparece para o revisor. Viés e opinião são permitidos e desejados; fato, número ou citação inventados, não. Sem acusação de crime não estabelecido, sem alegação de fraude eleitoral sem prova oficial, sem linguagem que desumanize grupos, sem incitação à violência (regras completas em `contas/<id>/prompt.md`).
- **Nada de engajamento automatizado:** sem respostas automáticas, sem seguir contas, sem curtidas por automação, inclusive por navegador. A API do X bloqueia respostas automatizadas a quem não mencionou a conta (fev/2026), removeu follow/like dos planos self-serve (abr/2026) e o X suspende contas com IA respondendo como humano (mai/2026). Sugerir posts para o dono comentar manualmente é permitido.
- **As contas não se citam nem se repostam** entre si (evita parecer rede coordenada).
- **Charges da @palacioassombra sempre em estilo cartum, nunca foto, com o carimbo "Charge gerada por IA".** Sem vítimas, violência ou humilhação de grupos; o alvo é o poder.
- **@mundoemrevo usa a grafia ucraniana** das cidades (Kyiv, Kharkiv, Odesa, Zaporizhzhia, Dnipro, Lviv, Mykolaiv, Chernihiv), por posicionamento. Hoje é só regra de prompt; no sistema novo vale também forçar por troca automática no texto (Kiev → Kyiv etc.), porque o modelo às vezes escorrega.
- **Trava de identidade antes de publicar:** conferir via `GET /2/users/me` que o token é da conta esperada. Já evitou posts na conta errada durante a configuração.
- **Credenciais nunca passam pelo chat.** O dono cadastra as chaves direto no lugar onde ficam guardadas.

### O que levar daqui

| Item | Onde está | Observação |
|---|---|---|
| Linha editorial de cada conta | `contas/<id>/prompt.md` | Fonte da verdade do tom e das regras. Ajustada várias vezes com o dono (ex.: humor da @palacioassombra, Kyiv na @mundoemrevo). |
| Regras fixas acrescentadas a todo prompt | `bot/gerador.py: regras_do_sistema` | Limite de 280, sem @, sem URL, fonte obrigatória, idade mínima (palacio), charge. |
| Configuração de cada conta | `contas/<id>/config.json` | Horários, categorias, janelas de repetição, consultas de sinais do X, charge. |
| Histórico de posts | `contas/<id>/historico.json` | **Importar** para evitar repetir fontes e temas logo após a migração (dedupe por URL normalizada, CVE em 7 dias e `tema_chave` por janela). Em 29/12/2026: safesrc 117 publicados, ancapsu 108, mundoemrevo 90, palacioassombra 62. |
| Charges já geradas | `contas/palacioassombra/charges/` | 72 imagens JPEG. Opcional. |
| Código reaproveitável | `bot/contagem.py` (contagem de caracteres do X), `bot/validador.py`, `bot/historico.py`, `bot/sinais_x.py`, `bot/charge.py`, `bot/publicador.py` (identidade + upload de mídia v2), `scripts/autorizar_conta.py` (tokens por PIN) | Testes em `tests/test_bot.py`. |

### Fatos de infraestrutura (para não redescobrir)

- **Um único app do X para as 4 contas** (o app pertence à conta @ancapsu). API Key/Secret e Bearer Token são do app; cada conta tem o seu par Access Token/Secret, gerado com o app em *Read and write*. Para contas que não são donas do app, os tokens saem pelo fluxo PIN (`scripts/autorizar_conta.py`), autorizando com o navegador logado na conta certa. Token de um app não funciona com as chaves de outro app (isso causou falhas na configuração inicial).
- **X API pay-per-use (out/2026):** post sem link ~US$ 0,015, com link ~US$ 0,20, leitura ~US$ 0,005 por post, tendências ~US$ 0,01 por requisição, `users/me` ~US$ 0,01.
- **Upload de imagem:** API v2 em três etapas (`/2/media/upload/initialize`, `/{id}/append`, `/{id}/finalize`) com OAuth 1.0a.
- **Sinais do X:** tendências do Brasil (WOEID 23424768) + busca recente com consultas por conta; usados só para saber o que está em alta, nunca como fonte de fato.
- **Modelos:** texto com `claude-sonnet-5-5` + ferramenta `web_search`; charges com OpenAI `gpt-image-2`.
- **Secrets atuais no GitHub** (só os nomes): repositório `ANTHROPIC_API_KEY`, `X_API_KEY`, `X_API_SECRET`, `X_BEARER_TOKEN`, `OPENAI_API_KEY`; Environments `safesrc`, `ancapsu`, `palacioassombra`, `mundoemrevo` com `X_ACCESS_TOKEN` e `X_ACCESS_TOKEN_SECRET`. Os tokens continuam válidos e podem ser recadastrados no ANCAPSI pelo dono; não apague o app do X nem revogue tokens antes da migração terminar.

### Como desligar este sistema

1. Em *Actions*, desative o workflow **Gerar post** (`postar.yml`): abra o workflow, menu **"..."** → **Disable workflow**. Isso para a geração de rascunhos e as publicações automáticas da @ralbuque.
2. Aprove ou feche as issues de rascunho que ainda estiverem abertas.
3. Desative também **Publicar rascunho aprovado** (`aprovar.yml`) e, se quiser, **Testes**.
4. Só depois que o ANCAPSI estiver publicando: remova os secrets do GitHub e arquive o repositório (*Settings → Archive this repository*), que vira somente leitura e continua servindo de referência.

## Objetivo

Bot que mantém ativas 4 contas do X do Ricardo. **Atenção:** o id interno de cada conta (pasta, Environment) nem sempre é igual ao @ no X; o @ real fica em `usuario_x` no `config.json`. Todos os posts são em português do Brasil. Até a migração, roda 100% no **GitHub Actions** porque o dono viaja muito.

| Conta (pasta) | @ no X | Assunto | Posts/dia | Link no post | Revisão |
|---|---|---|---|---|---|
| `safesrc` | @ralbuque | Segurança no desenvolvimento de software (AppSec, DevSecOps, supply chain) | 4 | sim (fonte) | **automática** desde 27/10/2026 (`modo: automatico`) |
| `ancapsu` | @ancapsu | Política brasileira contemporânea, perspectiva de direita/bolsonarista | 4 | não | **obrigatória** |
| `palacioassombra` | @palacioassombra | História política do Brasil (eventos com 10+ anos), humor, perspectiva de direita. **Post com charge gerada por IA.** | 2 | não | **obrigatória** |
| `mundoemrevo` | @mundoemrevo | Guerras/conflitos (prioridade Ucrânia; Israel, Irã...), pró-Ucrânia e pró-Israel | 4 | não | **obrigatória** |

## Limites (não mudar sem discutir com o dono)

- **Contas políticas (`revisao_obrigatoria: true`) nunca publicam sozinhas.** O código ignora `automatico` para elas (`Conta.modo_efetivo`). Cada post é aprovado por um humano, porque conteúdo político persuasivo automatizado sem revisão traz risco de desinformação e de suspensão das contas pelas regras de manipulação de plataforma do X. Isso foi combinado com o dono em 26/10/2026.
- **Todo fato precisa de fonte confirmada na pesquisa** (`fonte_url`), mesmo quando o post sai sem link. A fonte aparece na issue para o revisor conferir. Opinião e viés são permitidos; fato inventado, citação inventada e acusação sem base não são. As regras completas estão em `contas/<id>/prompt.md`.
- **Sem respostas automáticas, sem seguir contas, sem curtidas automatizadas.** A API do X bloqueia respostas automatizadas a quem não mencionou a conta (fev/2026) e removeu follow/like dos planos self-serve (abr/2026). O X suspende contas com IA respondendo como humano (mai/2026). Também não usar automação de navegador para burlar isso.
- **As contas não se citam nem se repostam automaticamente** (evita parecer rede coordenada).
- Posts originais apenas, sem @menções e sem URLs no texto além do link da fonte (quando `link_no_post`).

## Como funciona

```
cron a cada 20 min (:07, :27, :47 UTC) ─► postar.yml
   job planejar: python3 -m bot planejar ► contas com horário PENDENTE: o último horário de
                 "horarios" (Brasília) já passou há no máximo 4 h e ainda não foi atendido
                 (historico.json → "ultima_execucao")
   job gerar (matriz, 1 job por conta, environment = id da conta):
       sinais_x.coletar  ► tendências do Brasil + busca recente (Bearer token; só se sinais_x.ativo)
       gerador.gerar     ► Claude + web_search; ferramenta registrar_post
                           ► verificar(): validador, categoria, ano_evento (palacio), duplicidade
                           (erro ► devolvido ao modelo para corrigir, até 10 rodadas)
       charge (se config "charge.ativo") ► OpenAI Images (gpt-image-2) ► carimbo "Charge gerada por IA"
                           ► contas/<id>/charges/<id_do_post>.jpg (falha na charge não derruba o post)
       modo revisao    ► issue "[@conta] ..." com labels rascunho + conta:<id> (charge embutida na issue)
       modo automatico ► publica direto (só contas sem revisão obrigatória)
       modo simulacao  ► só imprime
       commit de contas/<id>/historico.json + charges ANTES de criar a issue (com retry de rebase/push)

label "aprovado" na issue ─► aprovar.yml
   job ler:      python3 -m bot ler-issue ► conta (dos metadados da issue; issues antigas = safesrc)
   job publicar: environment = conta; lê o bloco ~~~text (pode ter sido editado), envia a charge
                 (upload v2 em 3 etapas; label "sem-charge" publica só o texto), publica,
                 comenta o link, fecha a issue, commita o histórico
   job avisar-falha: comenta na issue e remove a label "aprovado" se algo falhar
```

**Trava de segurança:** antes de publicar, `publicador.publicar` chama `GET /2/users/me` e confere se o token é da conta esperada (`usuario_x`). Se um Environment estiver sem secrets e cair no secret do repositório, o post é bloqueado em vez de sair na conta errada.

**Agendamento do GitHub não é pontual:** execuções agendadas atrasam (vimos 30–60 min) e algumas são puladas. Por isso o planejador não compara com a hora exata. Ele gera para cada horário pendente, uma única vez, com até 4 h de atraso (`bot/conta.py: horario_pendente`, `TOLERANCIA_ATRASO`). `ultima_execucao` é gravado em `contas/<id>/historico.json` quando a geração termina (com post ou com `pular`; não em `simulacao`). Execuções agendadas (`AGENDADO=true`) conferem de novo antes de gerar, para não duplicar quando duas ficam na fila.

## Estrutura

| Caminho | O quê |
|---|---|
| `contas/<id>/config.json` | Comportamento da conta: `usuario_x`, `horarios` (horas cheias, Brasília), `modo`, `revisao_obrigatoria`, `link_no_post`, `categorias`, `idade_minima_anos`, `janela_tema_dias`, `modelo` (opcional), `sinais_x`, `charge` (`ativo`, `modelo`, `tamanho`, `qualidade`, `carimbo`) |
| `contas/<id>/charges/` | Charges geradas (JPEG), versionadas para aparecerem na issue. |
| `contas/<id>/prompt.md` | **Linha editorial** da conta. É o principal ponto de ajuste de conteúdo e tom. |
| `contas/<id>/historico.json` | Posts já feitos, gerado pelo bot. Não editar à mão sem necessidade. |
| `bot/conta.py` | Carrega e valida configs; `modo_efetivo`; `contas_do_horario`. |
| `bot/gerador.py` | Loop com a API do Claude; `regras_do_sistema` (regras fixas acrescentadas a todo prompt); `verificar`. |
| `bot/sinais_x.py` | Tendências (WOEID 23424768 = Brasil) e busca recente no X. Falhas aqui não derrubam a geração. |
| `bot/validador.py` | Regras determinísticas do texto (280 caracteres, link vale 23, sem URL, sem @, ≤2 hashtags, fonte https). |
| `bot/historico.py` | Evita repetir fonte (URL normalizada), CVE (7 dias) e `tema_chave` (janela por conta). |
| `bot/issue.py` | Formato da issue (metadados em base64 num comentário HTML + texto em bloco `~~~text`). |
| `bot/charge.py` | Charge por IA: estilo fixo de cartum (nunca foto) + proibições, chamada à API de imagens da OpenAI, carimbo "Charge gerada por IA". |
| `bot/publicador.py` | Publicação via tweepy (OAuth 1.0a) + trava de identidade (antes de qualquer upload) + upload de imagem na API v2 (`/2/media/upload/initialize|append|finalize`). |
| `bot/__main__.py` | CLI: `planejar`, `gerar --conta`, `ler-issue`, `publicar-rascunho --conta`. |
| `scripts/autorizar_conta.py` | Gera os tokens de uma conta pelo fluxo PIN (rodar localmente). |
| `.github/workflows/` | `postar.yml`, `aprovar.yml`, `testes.yml`. |
| `tests/test_bot.py` | Testes unitários (sem rede; clientes falsos). |

## Configuração no GitHub

**Secrets do repositório** (Settings → Secrets and variables → Actions):

| Nome | Uso |
|---|---|
| `ANTHROPIC_API_KEY` | API do Claude |
| `X_API_KEY`, `X_API_SECRET` | Consumer key/secret do app do X (um app para todas as contas) |
| `X_BEARER_TOKEN` | Bearer token do app (leitura de tendências e busca) |
| `OPENAI_API_KEY` | API de imagens da OpenAI (charges). Pode exigir "Organization Verification" na OpenAI para modelos GPT Image. |

**Environments** (Settings → Environments), um por conta, com **o mesmo nome da pasta** (`safesrc`, `ancapsu`, `palacioassombra`, `mundoemrevo`). Cada um tem os secrets:

| Nome | Uso |
|---|---|
| `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET` | Token **da conta** (gerado com o app em *Read and write*). Para contas que não são donas do app, use `scripts/autorizar_conta.py`. |

Não deixe `X_ACCESS_TOKEN` no nível do repositório: cada conta tem o seu no Environment.

**Variables** (opcional): `ANTHROPIC_MODEL` (padrão `claude-sonnet-5-5`; `modelo` no config da conta tem prioridade menor que esta variável) e `OPENAI_IMAGE_MODEL` (sobrepõe `charge.modelo`).

## Como adicionar uma conta nova

1. Crie `contas/<id>/config.json` e `contas/<id>/prompt.md`, copiando de uma conta parecida. O `<id>` só pode ter letras minúsculas, números e `_`.
2. Crie o Environment `<id>` no GitHub com `X_ACCESS_TOKEN` e `X_ACCESS_TOKEN_SECRET` (use `scripts/autorizar_conta.py`).
3. Teste: Actions → Gerar post → Run workflow com conta `<id>` e modo `simulacao`.
4. Atualize a tabela do topo deste arquivo e o "Registro de decisões".

## Comandos úteis

```bash
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q

# Local, sem publicar (precisa de ANTHROPIC_API_KEY; X_BEARER_TOKEN é opcional):
MODO=simulacao python -m bot gerar --conta ancapsu
# PowerShell: $env:MODO="simulacao"; python -m bot gerar --conta ancapsu
```

## Convenções

- Código, comentários, mensagens e documentação em **português**.
- Python 3.12, sem framework; dependências fixadas em `requirements*.txt`. O job `planejar` roda com o `python3` do runner, **sem** dependências: `bot/__main__.py` e o que ele importa no topo não podem importar bibliotecas externas (use import tardio).
- Actions de terceiros **fixadas por SHA** de commit (com a tag em comentário). Runners fixados em `ubuntu-24.04`.
- Dados vindos de issues/eventos chegam aos scripts via `env:`, **nunca** interpolados com `${{ }}` dentro de `run:` (evita injeção de comando). IDs de conta são validados por regex e pela existência da pasta.
- Todo comportamento novo vem com teste em `tests/`.
- Ajuste de conteúdo/tom: editar `contas/<id>/prompt.md`, não o código.
- Charges: o estilo "cartum, nunca foto" e as proibições ficam fixos em `bot/charge.py` (não dependem do modelo); o carimbo "Charge gerada por IA" é sempre aplicado. Não remover: é o que deixa claro que a imagem não é foto real.

## Custos estimados (out/2026, preços pay-per-use)

| Item | Estimativa/mês |
|---|---|
| Claude (Sonnet 5.5 + até 6 buscas web por execução, 14 execuções/dia) | US$ 35–70 |
| X leituras (tendências US$ 0,01/req + busca US$ 0,005/post; ~10 execuções/dia com sinais) | até ~US$ 57 (há deduplicação em 24 h) |
| X posts (safesrc com link US$ 0,20; demais sem link US$ 0,015) + `users/me` US$ 0,01 por publicação | ~US$ 33 |
| Charges (gpt-image-2, qualidade média, ~US$ 0,05 cada, 2/dia) | ~US$ 3 |
| GitHub Actions | grátis (repositório público) |

Para reduzir: diminuir `sinais_x.max_posts`, desativar sinais numa conta (`"ativo": false`) ou reduzir `horarios`.

## Roadmap / ideias

- [ ] Avaliar custo real após ~1 semana e ajustar `max_posts`/`horarios`.
- [ ] Resumo diário de engajamento: sugerir posts para o dono comentar e contas para seguir. **Somente sugestão; a ação é manual.**
- [ ] Métricas dos posts publicados (impressões/curtidas) realimentando o prompt.
- [ ] Threads ocasionais.

## Registro de decisões

- 2026-09-30: Projeto criado para @safesrc. Opção "GitHub Actions + API do Claude + API do X". Começa em `MODO=revisao` (aprovação por issue). Engajamento automatizado descartado por causa das regras do X.
- 2026-10-26: Multi-contas, com @ancapsu, @palacioassombra e @mundoemrevo. Contas políticas com revisão humana obrigatória, fatos ancorados em fonte (post sem link) e viés assumido como opinião. Leitura de tendências/posts do X (Bearer token). Um Environment por conta + trava de identidade antes de publicar. Histórico movido para `contas/<id>/historico.json`. Horários (Brasília): safesrc 8/12/17/21, ancapsu 7/11/16/20, palacioassombra 10/19, mundoemrevo 6/10/14/18.
- 2026-10-26: A conta `safesrc` publica no X como **@ralbuque** (`usuario_x: ralbuque`); o id interno continua `safesrc` para não mexer em Environment, histórico e labels.
- 2026-10-27: Geração agendada ligada para as 4 contas. `safesrc` (@ralbuque) passou para `modo: automatico`; as contas políticas seguem com revisão obrigatória.
- 2026-10-28: Agendamento passou a tolerar atrasos. Execuções agendadas do GitHub chegavam com 30–60 min de atraso, ou nem rodavam, e o planejador antigo (hora exata) não gerava nada. Agora o cron roda a cada 20 min e gera para cada horário pendente (até 4 h de atraso), uma vez só.
- 2026-11-01: @palacioassombra passa a publicar com charge gerada por IA (OpenAI gpt-image-2, escolha do dono). Estilo sempre de cartum e carimbo "Charge gerada por IA" para não parecer foto. Charge aparece na issue para revisão; label `sem-charge` publica só o texto; falha na geração não impede o post. Corrigido também `gerador.verificar` para usar a hora da execução na checagem de duplicidade.
- 2026-12-24: @mundoemrevo passa a usar a grafia ucraniana das cidades (Kyiv, Kharkiv, Odesa, Zaporizhzhia...), escolha do dono; antes os posts misturavam Kiev e Kyiv. A regra fica em `contas/mundoemrevo/prompt.md`. Posts antigos e `historico.json` não foram alterados.
- 2026-12-29: Dono decide reconstruir o projeto dentro do loop do ANCAPSI (`~/Git/ancapsi`), por três motivos: editar rascunhos nas issues é trabalhoso no celular, o agendamento do GitHub Actions não é confiável e ele prefere pagar mais por um processo mais automatizado. Este repositório vira referência; seção "Estado atual" no topo descreve premissas, o que levar e como desligar.

# 🗄️ Histórico, fontes e manutenção

[← Início](../README.md) · [Catálogo](catalogo.md) · [Novidades 2026](novidades-2026.md)

## Método e limites

Revisão em **22/10/2026**, com atualização incremental em **23/10/2026** (UTC), data local de São Paulo. Timestamps da API estão em UTC e podem aparecer como 23/10/2026. **Atualização de 11/11/2026:** ATT&CK v20.1, ATLAS 2026.10, versões de ferramentas e cinco entradas novas (E130–E134); só os itens tocados tiveram `reviewed_on` alterado.

1. Consultar portais oficiais MITRE, ATT&CK, CTID e fontes dos mantenedores.
2. Confirmar identidade e finalidade antes de classificar como MITRE, CTID ou externo.
3. **Conferir versões na fonte quando possível:** contagens do ATT&CK no bundle STIX, changelogs de D3FEND e ATLAS, tags Git e versões no PyPI. Essas entradas trazem `verification: "Verificado na fonte…"` no JSON.
4. Para o resto, usar pesquisa web e marcar o campo `status` como `n/v` quando não houver confirmação.
5. Separar referências históricas e registrar migrações declaradas pelo mantenedor.
6. Selecionar P1/P2 por utilidade ao fluxo de CTI, modelagem, detecção, defesa e resposta.

**Ferramentas de terceiros não foram instaladas nem avaliadas.** Os scripts deste repositório foram executados contra dados reais (ATT&CK 20.0, CAPEC 3.9, SigmaHQ e Atomic Red Team em 22/10/2026); o `d3fend_xwalk.py` foi testado apenas com dados sintéticos, porque o site do D3FEND não estava acessível do ambiente de teste.

Sinais e seus limites:

| Campo | Significa | Não significa |
|---|---|---|
| `archived=false` | o GitHub não marcou como arquivado | manutenção ativa |
| `pushed_at` | último push no repositório | último release ou mudança substantiva |
| `version` com "(tag)" | existe uma tag Git com esse nome | release estável |
| `license_api: NOASSERTION` | a API não reconheceu a licença | domínio público |
| `status: n/v` | não verificado nesta revisão | inativo |

## Repositórios arquivados

| Repositório | Estado | Orientação |
|---|---|---|
| [attack-control-framework-mappings](https://github.com/center-for-threat-informed-defense/attack-control-framework-mappings) | Arquivado | Mapeamentos NIST migraram para o Mappings Explorer. |
| [security-stack-mappings](https://github.com/center-for-threat-informed-defense/security-stack-mappings) | Arquivado | Mapeamentos de stacks migraram para o Mappings Explorer. |
| [attack_to_cve](https://github.com/center-for-threat-informed-defense/attack_to_cve) | Arquivado | Mapeamentos CVE migraram para o Mappings Explorer. |
| [caldera_pathfinder](https://github.com/center-for-threat-informed-defense/caldera_pathfinder) | Arquivado | Plugin histórico; não instalar como componente atual sem revisão. |
| [attack_to_veris](https://github.com/center-for-threat-informed-defense/attack_to_veris) | Arquivado | Mapeamentos VERIS migraram para o Mappings Explorer. |
| [m3tid](https://github.com/center-for-threat-informed-defense/m3tid) | Arquivado | Use o INFORM; não assuma equivalência de scores. |
| [attack-workbench-collection-manager](https://github.com/center-for-threat-informed-defense/attack-workbench-collection-manager) | Arquivado | Consulte a arquitetura atual do Workbench. |
| [pyattck](https://github.com/swimlane/pyattck) | Arquivado (17/03/2026) | Último release 7.1.2 em 2023. Use mitreattack-python ou attackcti. |
| [mitre-attack/attack-scripts](https://github.com/mitre-attack/attack-scripts) | Arquivado (dez/2023) | Use mitreattack-python. |
| [mitre-attack/evals_caldera](https://github.com/mitre-attack/evals_caldera) | Arquivado (set/2023) | Plugin da rodada 1 das Evaluations; histórico. |
| [mitre-attack/joystick](https://github.com/mitre-attack/joystick) | Arquivado (set/2023) | Use evals.mitre.org. |
| [mitre-attack/attack-datasources](https://github.com/mitre-attack/attack-datasources) | Arquivado (set/2023) | Modelo de Data Sources substituído na v18. |
| [mitre-attack/attack-datasources-stix-beta](https://github.com/mitre-attack/attack-datasources-stix-beta) | Arquivado (set/2023) | Idem; só para estudo histórico. |
| [mitre-attack/tram](https://github.com/mitre-attack/tram) | Arquivado (out/2021) | Versão antiga; a atual está no CTID. |
| [mitre-attack/attack-evals](https://github.com/mitre-attack/attack-evals) | Arquivado (abr/2021) | Site antigo; use evals.mitre.org. |
| [mitre-attack/attack-archives](https://github.com/mitre-attack/attack-archives) | Arquivado (jul/2020) | Use Version History do site. |

## Projetos, objetos e arquivos depreciados

| Item | O que aconteceu | Use no lugar |
|---|---|---|
| MITRE Shield | aposentado em 18/10/2021 | Engage |
| PRE-ATT&CK | absorvido na v8 (out/2020) | táticas TA0043 Reconnaissance e TA0042 Resource Development |
| ATT&CK Data Sources (objeto) | removidos na v18 (out/2025) | Data Components ligados a Analytics e Detection Strategies |
| Defense Evasion (nome) | dividida na v19 (28/04/2026) | TA0005 Stealth + TA0112 Defense Impairment |
| T1562 Impair Defenses e subtécnicas | revogadas na v19 | T1685, T1686, T1688–T1690 ([tabela](novidades-2026.md#-as-17-técnicas-que-saíram-entre-v181-e-v200)) |
| `dist/ATLAS.yaml` | depreciado | `dist/v6/ATLAS-<versão>.yaml` |
| CALDERA em `mitre/caldera` | doado à ASF | Apache Caldera, `apache/caldera` |

## Atenção adicional

- **RE&CT:** não arquivado, mas sem push desde 31/05/2022. Útil como taxonomia; revise antes de automatizar resposta.
- **Atomic Threat Coverage:** sem atualização desde 2022.
- **CAR:** sem atualização relevante desde mai/2025; as Detection Strategies do ATT&CK ocupam esse papel.
- **Security Datasets:** último push em 20/03/2024; avalie representatividade.
- **Cloud Analytics:** último push em 25/04/2023; adapte aos esquemas atuais.
- **attack-arsenal** (2021) e **caret** (2020): parados e mantidos no catálogo como referência. Sobre o arquivamento do attack-arsenal as consultas divergem: a checagem de 23/10/2026 (campo `mitre_attack_archived` do JSON) o lista como *Public archive*, a listagem da organização lida em 22/10/2026 não. Confirme na página do repositório.
- **Atividade na org mitre-attack (out/2026):** workbench-frontend e rest-api (22/10), website e navigator (20/10), taxii-server e deployment (16/10), mitreattack-python e attack-stix-data (13/10). Menos ativos: attack-data-model (25/06/2026), car (16/05/2025), bzar (26/06/2024).
- **Organização mitre-attack em 11/11/2026:** 21 repositórios, nenhum novo desde a revisão anterior. Atividade recente: attack-data-model, workbench-rest-api e workbench-frontend (09/11), website, mitreattack-python e attack-stix-data (05/11), navigator (04/11). O attack-arsenal aparece sem a marca *Public archive* na listagem da organização lida nesta data.
- **ATT&CK v20.1 (05/11/2026):** correção de dados; diff de técnicas vazio contra a v20.0 nos três domínios (medido com `attack_diff.py`).
- **ATLAS Agent:** dados embutidos da v2026.7, anteriores às renomeações da 2026.10.
- **atlas-navigator-data:** o README declara o projeto depreciado; STIX e camadas saem do atlas-data.
- **Engage:** tag v1.0 e pouca atividade; o método segue válido.
- **Mappings Editor:** beta público.
- **DeTT&CT:** 2.2.0 suporta o modelo da v18; suporte a v19/v20 não declarado.
- **D3FEND 1.6.0:** issue #709 relata mapeamentos para técnicas revogadas na v19.
- **CAPEC 3.9:** 15 mapeamentos para técnicas revogadas na v20 (medido nesta revisão).

## Fontes de descoberta e conferência

- [MITRE — Threat-Informed Defense](https://www.mitre.org/focus-areas/cybersecurity/threat-informed-defense)
- [MITRE — Capabilities & Resources](https://www.mitre.org/focus-areas/cybersecurity/capabilities-resources)
- [CTID — Our Work](https://ctid.mitre.org/projects/)
- [ATT&CK — Updates](https://attack.mitre.org/resources/updates/) · [Data & Tools](https://attack.mitre.org/resources/attack-data-and-tools/)
- [attack-stix-data — index.json](https://github.com/mitre-attack/attack-stix-data)
- [D3FEND — CHANGELOG](https://github.com/d3fend/d3fend-ontology/blob/master/CHANGELOG.md) · [FAQ](https://d3fend.mitre.org/faq/)
- [ATLAS Data — CHANGELOG](https://github.com/mitre-atlas/atlas-data)
- [SAF — portal](https://saf.mitre.org/)
- [OASIS CTI — STIX/TAXII](https://oasis-open.github.io/cti-documentation/faq.html)
- [FIRST — padrões](https://www.first.org/standards/)
- [NIST — SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)

## Rotina de atualização

| O quê | Como | Quando |
|---|---|---|
| Validação da fonte | workflow `validate`: `python3 -m atlas check`, testes e build de fumaça; reprova PR que edite derivados | a cada push e PR |
| Derivados e site | workflow `publish`: `python3 -m atlas build`, commit dos derivados e GitHub Pages | a cada merge na `main` |
| Sinais de manutenção e versão do ATT&CK | workflow `monitor` (`scripts/monitor.py`): relatório e issue `monitor` aberta, atualizada ou fechada | semanal (segunda) e manual |
| Novidades do ecossistema | tarefa agendada com o prompt de [rotina-diaria.md](rotina-diaria.md): um PR por execução, nada quando não há novidade | diária |
| Conteúdo | revisar redirecionamentos, releases, licenças e novos projetos CTID | a cada release do ATT&CK (abril e outubro) |

`python3 -m atlas set` carimba `reviewed_on` só na entrada alterada; a data global do catálogo é a maior entre as entradas. Preserve entradas históricas com motivo e alternativa.

## Proveniência e licenças

Curadoria independente com resumos e scripts próprios. Os arquivos em `crosswalks/` e `layers/` são **derivados** de dados da MITRE (ATT&CK, CAPEC), do SigmaHQ e do Atomic Red Team, gerados pelos scripts deste repositório; os termos de uso das fontes continuam valendo. Links não transferem direitos. Marcas MITRE, ATT&CK, D3FEND, ATLAS e demais pertencem aos respectivos titulares.

## Registro de revisões incrementais

Revisão mais recente em arquivo próprio: [29/12/2026](novas-referencias-2026-12-29.md), com o Caldera 5.4.0-rc4 e versões de sete ferramentas.

Revisões diárias feitas em branches que não chegaram a ser mescladas e foram consolidadas em 11/11/2026. Cada bloco descreve o que se sabia **naquela data**; o estado atual está no catálogo.

### Inventário da organização mitre-attack — 03/11/2026

Conferido na [lista de repositórios](https://github.com/orgs/mitre-attack/repositories) e em [attack.mitre.org/resources/updates](https://attack.mitre.org/resources/updates/): **21 repositórios, nenhum novo desde a revisão de 22/10/2026**. ATT&CK continua em **v20** (13/10/2026) e `mitreattack-python` em **6.3.1** (PyPI). Datas abaixo vêm da listagem pública (sem hora) e **não** substituem os `pushed_at` do catálogo; rode `check_repos.py` com token para atualizá-los.

| Repositório | Último push (listagem) | No catálogo |
|---|---|---|
| attack-navigator | 01/11/2026 | E024 (catálogo: 20/10) |
| attack-website | 30/10/2026 | E075 |
| attack-workbench-frontend | 25/10/2026 | E025 |
| attack-workbench-rest-api | 22/10/2026 | E073 |
| attack-workbench-taxii-server · -deployment | 16/10/2026 | E030 · E074 |
| mitreattack-python · attack-stix-data | 13/10/2026 | E028 · E026 |
| attack-data-model | 25/06/2026 | E029 |
| car | 16/05/2025 | E011 (site; repositório sem entrada própria) |
| bzar · attack-arsenal · caret | 2024 · 2021 · 2020 | E012 · E108 · E109 |
| attack-scripts, evals_caldera, joystick, attack-datasources, attack-datasources-stix-beta, tram, attack-evals, attack-archives | arquivados (2020–2023) | só `attack-scripts` citado acima; os demais sem entrada, por serem históricos |

Novidade de conteúdo na v20: campanhas sobre ataques a utilidades de água dos EUA e uma intrusão assistida por IA contra infraestrutura do governo mexicano; técnicas de IA em Enterprise e de execução/C2 em ICS; retorno da técnica Mobile *Deliver Malicious Application via Other Means*; totais de 971 Software, 182 Groups e 61 Campaigns. Contagens não conferidas contra o bundle STIX nesta rodada.

### Revisão incremental — 04/11/2026

Varredura de `attack.mitre.org` e das organizações `mitre-attack` e `center-for-threat-informed-defense`. Nenhuma ferramenta ou framework novo: ATT&CK v20.0 segue como versão atual e todos os repositórios das duas organizações já estão no catálogo. Atualizados apenas **Workbench v4.18.0** e **Workbench REST API v4.26.0** (pré-releases de 03/11/2026). Navigator (v5.3.2) e mitreattack-python (6.3.1) sem mudança.

### Revisão incremental — 06/11/2026

- **ATT&CK v20.1** publicado em 05/11/2026 (tag `v20.1` em `attack-stix-data`, junto com a retag de v20.0 na mesma data). Conteúdo detalhado não verificado: consulte o changelog em attack.mitre.org/resources/updates/. Contagens e tabelas deste repositório seguem baseadas na v20.0.
- **Nenhum repositório novo** nas organizações `mitre-attack` e `center-for-threat-informed-defense`: todos os 21 + 15 listados já estão no catálogo.
- **Atividade recente:** attack-website, mitreattack-python e attack-stix-data (05/11); attack-navigator e workbench-rest-api (04/11); workbench-frontend (03/11); CTID: fight-fraud-framework, technique-inference-engine, attack-sync e mappings-editor (05/11); attack-flow e top-attack-techniques (27/10).
- Navigator permanece em v5.3.2 (último release listado); versão do mitreattack-python não reverificada (PyPI inacessível).

### Atualização incremental — 08/11/2026

Conferência em attack.mitre.org, `attack-stix-data/index.json` e PyPI (a API do GitHub não estava acessível; a listagem de `github.com/orgs/mitre-attack/repositories` não pôde ser lida, então **novos repositórios da organização não foram verificados**).

| Item | Antes | Agora |
|---|---|---|
| ATT&CK (Enterprise, Mobile, ICS) | v20.0 · 13/10/2026 | **v20.1 · 05/11/2026** (correções de dados; v20.0 segue como versão maior) |
| attack-stix-data | v20.0 | v20.1 (bundles de 05/11/2026) |
| mitreattack-python | 6.3.1 | 6.3.2 e **6.4.0** (PyPI, 05/11/2026) |
| Contagem v20 (site) | — | Enterprise: 15 táticas, 227 técnicas, 479 subtécnicas, 703 Detection Strategies, 1770 Analytics |

### Atualização — 09/11/2026

Quatro ferramentas da organização `mitre` (Caldera MCP, Caldera for OT, Hipcheck, Grid Watch): [novas referências de 09/11/2026](novas-referencias-2026-11-09.md). Viraram as entradas E130–E133, revistas em 11/11.

### Atualização — 11/11/2026

ATT&CK v20.1, ATLAS 2026.10, versões de ferramentas e cinco entradas novas (E130–E134): [novas referências de 11/11/2026](novas-referencias-2026-11-11.md).

### Refatoração — 11/11/2026

Arquitetura refeita para acabar com as branches órfãs e com o CI vermelho por derivado desatualizado:
fonte fragmentada em `data/entries/` (um arquivo por entrada), pacote `atlas/` com CLI e testes,
derivados gerados só na `main` pelo workflow `publish`, identidade visual em `design/tokens.json`
e contrato para agentes em [CLAUDE.md](../CLAUDE.md). O agregado `data/ecosystem.json` continua no
mesmo caminho e no schema 2.0, agora gerado. Detalhes nos commits `fase-0` a `fase-5`.

### Revisão incremental — 12/11/2026

Varredura de `attack.mitre.org` e das organizações `mitre-attack` (21 repositórios) e `center-for-threat-informed-defense`. Nenhuma ferramenta ou framework novo; ATT&CK segue em v20.1 (tag de 05/11/2026). Única mudança: **Workbench REST API v4.26.1** (tag de 11/11/2026, atualização da dependência attack-data-model 4.12.0). Sem tag nova em Workbench frontend (v4.18.0), Navigator (v5.3.2), ATT&CK Data Model (v5.0.0-beta.3), TAXII Server (v2.0.1), attack-website (website-v4.4.1) e mitreattack-python (6.4.0 no PyPI). A segunda página da listagem do CTID (1 de 31 repositórios) não foi lida.

### Atualização — 13/11/2026

[FiGHT](https://fight.mitre.org/) (E007) saiu de "não verificado": conferido em 13/11/2026 no site publicado e no
histórico Git de `mitre/FiGHT`. Versão **3.1.0**, de 14/11/2025, com 15 táticas, 86 técnicas e 97 subtécnicas.
Fica como `baixa-atividade` porque não há release de conteúdo desde então; o commit de 10/11/2026 só republica o site.
O README passou a apontar para o FiGHT na camada Adversário e ganhou a trilha "5G e telecom".

### Revisões incrementais — 14 a 17/11/2026 (consolidadas)

Quatro revisões diárias (14, 15, 16 e 17/11) foram abertas em PRs separados sobre as mesmas entradas e unificadas em 17/11/2026. Os valores abaixo foram reconferidos nessa data (`git ls-remote` e registro npm) e valem no lugar dos de cada revisão.

Nenhum repositório novo na organização `mitre-attack`; ATT&CK segue em **v20.1** (05/11/2026) e `mitreattack-python` em **6.4.0**. Sem mudança em Navigator `v5.3.2`, TAXII Server `v2.0.1` e site `website-v4.4.1`.

| Item | Antes | Agora |
|---|---|---|
| Workbench (frontend, E025) | v4.18.0 · v4.18.1-beta.1 em desenvolvimento | **v4.19.0** (tag de 16/11/2026); as betas v4.18.1-beta.1 e v4.19.0-beta.1 ficaram para trás |
| Workbench REST API (E073) | v4.26.1 | sem mudança; v4.27.0-alpha.1 segue como pré-versão |
| ATT&CK Data Model (E029) | v5.0.0-beta.3 | **v4.12.0** (11/11/2026) no npm com dist-tag `next`; `latest` ainda é 4.10.1 e a linha 5.x segue em `5.0.0-beta.3` (09/12/2025) |
| ATT&CK Advisory Council (E135) | — | **nova entrada**: conselho consultivo anunciado em 25/02/2026, sem autoridade de governança; página no menu Resources do attack.mitre.org |

Divergências entre as revisões e como ficaram: a de 15/11 tratava a 4.12.0 do Data Model como estável, mas o npm a publica como `next`; a E135 foi proposta nas camadas `maturidade` e `formacao` e ficou em `formacao`, com os mesmos domínios das outras páginas institucionais do ATT&CK (E111 a E113).

### Revisão incremental — 18/11/2026

Varredura de `attack.mitre.org` (menu Resources e página ATT&CK Data & Tools) e da organização `mitre-attack` (20 repositórios na busca, 9 deles arquivados). Nenhuma ferramenta, framework ou repositório novo; ATT&CK segue em **v20.1** (05/11/2026). Sem tag nova em Navigator `v5.3.2`, Workbench `v4.19.0`, REST API `v4.26.1`, TAXII Server `v2.0.1` e `attack-stix-data` `v20.1`. `mitreattack-python` segue em **6.4.0** no PyPI. No npm, o ATT&CK Data Model segue com `latest` 4.10.1 e `next` 4.12.0.

Correção: o **ATT&CK Website (E075)** está na versão **v5.2.1**, de 05/11/2026, segundo o `CHANGELOG.md` e o rodapé do site. A versão `website-v4.4.1` que constava no catálogo é só a última tag Git: as versões 5.x (v5.0.0 a v5.2.1, de 06/08 a 05/11/2026) nunca foram marcadas com tag.

### Atualização — 21/11/2026

Cinco entradas novas (E136–E140), 10 entradas tiradas de "não verificado" e versões conferidas por tag Git em 21/11/2026: [novas referências de 21/11/2026](novas-referencias-2026-11-21.md). O bloco substitui as revisões diárias de 18, 19, 20 e 21/11, que estavam em PRs separados (ATT&CK Website v5.2.1, mitreattack-python 6.4.1, ATT&CK em Excel, Workbench REST API v4.27.0-alpha.2 e Workbench v4.20.0-alpha.1). Nenhum repositório novo na organização `mitre-attack`; ATT&CK segue em **v20.1**.

### Unificação — 22/11/2026

A atualização de 21/11 foi mesclada com a `main` (que já tinha recebido as revisões de 18/11 e 21/11) e com as revisões diárias de 19, 20 e 22/11, que repetiam mitreattack-python 6.4.1, Workbench REST API v4.27.0-alpha.2 e ATT&CK em Excel. Entraram também os sinais do monitor de 16/11/2026 (issue #9): `archived`, `license_api`, `pushed_at` e `latest_release` em 74 entradas, sem alterar `reviewed_on`. O **ATLAS Navigator (E104)** passou de `ativo` para `baixa-atividade`: não recebe push desde 24/06/2024.

### Revisão incremental — 25/11/2026

Varredura de `attack.mitre.org` (página inicial, menu Resources, ATT&CK Data & Tools e `CHANGELOG.md` do site) e da organização `mitre-attack` (20 repositórios na busca, mais `caret`). Nenhuma ferramenta, framework ou repositório novo, e nenhuma tag nova: Navigator `v5.3.2`, Workbench `v4.19.0` (`v4.20.0-alpha.1`), REST API `v4.26.1` (`v4.27.0-alpha.2`), TAXII Server `v2.0.1`, `attack-stix-data` `v20.1`, `mitreattack-python` `v6.4.1` e ATT&CK Data Model `v4.12.0` (`v5.0.0-beta.3`). ATT&CK segue em **v20.1** e o site em **v5.2.1** (05/11/2026).

Lacuna preenchida: **ATT&CK Benefactors Program (E141)**. A página fica no menu Resources e descreve o programa de doações que financia o ATT&CK. Não é ferramenta; entrou ao lado das outras páginas institucionais (E110, E113 e E135).

### Revisão incremental — 04/12/2026

Varredura de `attack.mitre.org` e da [organização mitre-attack](https://github.com/orgs/mitre-attack/repositories): **21 repositórios, nenhum novo**, e nenhuma tag nova (`git ls-remote`) em Navigator (v5.3.2), Workbench (v4.19.0 · v4.20.0-alpha.1), REST API (v4.26.1 · v4.27.0-alpha.2), TAXII server (v2.0.1), attack-stix-data (v20.1) e attack-data-model (v4.12.0 · v5.0.0-beta.3). mitreattack-python segue em 6.4.1 (PyPI) e o npm mantém `latest` em 4.10.1. O push de 03/12/2026 no Navigator é só de dependências. ATT&CK segue em **v20.1** e o site em **v5.2.1**.

Única mudança: a entrada **E112** passou a apontar os 8 cursos da página [Training](https://attack.mitre.org/resources/learn-more-about-attack/training/) e os 4 guias *Get Started* por papel (inteligência, detecção, emulação, avaliação). Os materiais são de 2018–2019 e o curso de CTI usa ATT&CK v8; confira IDs na versão atual.

### Revisão incremental — 06/12/2026

Varredura de `attack.mitre.org` e da [organização `mitre-attack`](https://github.com/orgs/mitre-attack/repositories): **21 repositórios, nenhum novo**; ATT&CK segue em **v20.1** (05/11/2026). Sem tag nova em Navigator `v5.3.2` (push em 05/12/2026 sem release), Workbench `v4.19.0`, REST API `v4.26.1`, TAXII Server `v2.0.1`, `attack-stix-data` `v20.1` e ATT&CK Data Model (`latest` 4.10.1, `next` 4.12.0 no npm). `mitreattack-python` segue em **6.4.1** no PyPI e o site em **v5.2.1**.

Única novidade: **ATLAS 2026.11** (tag `v2026.11` de `mitre-atlas/atlas-data`, 27/11/2026, formato v6.2.0), refletida em ATLAS (E004) e ATLAS Data (E079).

| Item | Antes | Agora |
|---|---|---|
| ATLAS (E004) e ATLAS Data (E079) | v2026.10 · 28/10/2026 | **v2026.11 · 27/11/2026**: 137 técnicas (+8), 98 subtécnicas (+6), 85 estudos de caso (+8), 50 entidades, 39 softwares |

Mudanças que afetam quem mapeia por ID: técnicas de hardware e aceleradores (AML.T0150 a T0153 e AML.T0017.004), Poison AI Model (AML.T0147) e Embed Malicious Code in AI Artifacts (AML.T0148) separadas de AML.T0018, que passou a se chamar Manipulate AI Model Artifact; AML.T0067 virou LLM Response Components Manipulation. No formato v6.2.0 a plataforma Enterprise passou a se chamar Cyber e surgiram a plataforma Hardware e o tipo de estudo de caso Research.

### Revisão incremental — 09/12/2026

Varredura de `attack.mitre.org` (menu Resources, ATT&CK Data & Tools e `CHANGELOG.md` do site) e das organizações `mitre-attack` (20 repositórios na busca, mais `caret`), `mitre-atlas` e `center-for-threat-informed-defense`: **nenhum repositório novo** nelas e nenhuma tag nova (`git ls-remote`) em Navigator `v5.3.2`, Workbench `v4.19.0` (`v4.20.0-alpha.1`), REST API `v4.26.1` (`v4.27.0-alpha.2`), TAXII Server `v2.0.1`, `attack-stix-data` `v20.1`, ATT&CK Data Model (`v5.0.0-beta.3`; npm `latest` 4.10.1, `next` 4.12.0) e ATLAS Data `v2026.11`. `mitreattack-python` segue em **6.4.1** no PyPI; ATT&CK em **v20.1** e o site em **v5.2.1**.

Única novidade, na organização `mitre`: o **Caldera for OT (E131)** passou de 6 para **10 plugins** em 19/11/2026. Os novos são IEC 104 (com binários em `mitre/iec104-payloads`), S7comm, OPC-UA e M-Bus, todos `v1.0.0`, doados pela Palo Alto Networks e **não mantidos pela MITRE**: habilidades e dependências ficam congeladas como entregues. Os repositórios `cisco-ios-xe-*-stig-baseline` (perfis InSpec do SAF) e `ESCAN` (gêmeo digital de espectro), criados no mesmo período, não entraram por não serem ferramentas de defesa informada por ameaças.

### Revisão incremental — 22/12/2026

Varredura de `attack.mitre.org`, `ctid.mitre.org` e das organizações `mitre-attack` (21 repositórios, nenhum novo), `center-for-threat-informed-defense` e `mitre` (só os 30 repositórios de atividade mais recente). ATT&CK segue em **v20.1** e o site em **v5.2.1**.

| Item | Antes | Agora |
|---|---|---|
| ISO/IEC 27001 Control Mappings (E142) | — | **Novo**, publicado pelo CTID em 17/12/2026: 44 dos 93 controles do Anexo A no escopo e 830 mapeamentos, sobre o ATT&CK **v19.1** |
| HDF Libraries (E143) | — | **Incluído**: esquemas, conversores e CLI do formato HDF, da equipe do SAF; `v3.9.0` |
| Caldera for OT (E131) | 6 plugins | **10 plugins** desde 19/11/2026 (IEC 104, S7comm, OPC-UA e M-Bus, doados pela Palo Alto Networks); 9 deles atualizados para o ATT&CK for ICS v20 em 13/12/2026 (M-Bus não mudou) |
| Workbench TAXII Server (E030) | v2.0.1 | **v2.0.2** (tag, commit de 11/12/2026) |
| Workbench (E025) | v4.19.0 · v4.20.0-alpha.1 | v4.19.0 estável · **v4.20.0-beta.1** (commit de 14/12/2026) |

Fontes: [projeto ISO/IEC 27001](https://ctid.mitre.org/projects/iso-27001-mappings/), [anúncio](https://ctid.mitre.org/blog/2026/12/17/iso-27001-mappings/), [dados](https://ctid.mitre.org/mappings/external/iso/), [hdf-libs](https://github.com/mitre/hdf-libs) e [caldera-ot](https://github.com/mitre/caldera-ot).

### Revisão incremental — 23/12/2026

Varredura de `attack.mitre.org`, `ctid.mitre.org`, `cwe.mitre.org`, `emb3d.mitre.org`, `d3fend.mitre.org` e das organizações `mitre-attack`, `center-for-threat-informed-defense`, `mitre-atlas` e `mitre` (nesta, os repositórios de atividade mais recente). Nenhum repositório novo na `mitre-attack`; ATT&CK segue em **v20.1**, o site em **v5.2.1** e nenhuma tag mudou desde 22/12/2026.

| Item | Antes | Agora |
|---|---|---|
| CWE (E009) | 4.20 · 30/04/2026 | **5.1** · 16/12/2026, com o Top 25 de 2026; a 5.0 saiu em 28/10/2026 com o Schema 8.0 |
| D3FEND (E002) | 1.6.0 · 31/08/2026 | **1.7.0** · 21/12/2026 (tag Git): ATT&CK v20.0, CWE 5.0 e OCSF 1.10 |
| EMB3D (E005) | v2.0.2 · 01/06/2026 | **v2.1** · 07/12/2026: mapeamento ao Anexo I do Cyber Resilience Act |
| Fight Fraud Framework (E045) | lançado em 09/04/2026 | **153 técnicas** (eram 123); v2.0 com mitigações prevista para o fim de janeiro de 2027 |
| MITRE ACT (E144) | — | **Incluído**: processo de avaliação por risco e capacidade; templates ainda não publicados |

Ações para quem consome os dados:

- **CWE 5.x quebra parsers:** `Category` virou `Grouping` e o namespace XML passou a `http://cwe.mitre.org/cwe-8`. CWE-377, CWE-391 e CWE-613 foram descontinuadas; regras e relatórios que as citam precisam de revisão. `scripts/capec_xwalk.py` não lê o XML do CWE e não é afetado.
- **D3FEND 1.7.0 ainda não está no site:** a API informa 1.6.0 e o arquivo de mapeamentos da 1.7.0 dá 404. `scripts/d3fend_xwalk.py` segue na 1.6.0 até a publicação.

Fontes: [notícias do CWE em 2026](https://cwe.mitre.org/news/archives/news2026.html), [CHANGELOG do D3FEND](https://github.com/d3fend/d3fend-ontology/blob/1.7.0/CHANGELOG.md), [EMB3D](https://emb3d.mitre.org/), [F3, balanço do ano](https://ctid.mitre.org/blog/2026/12/21/f3-year-in-review/) e [MITRE ACT](https://act.mitre.org/).

### Revisão incremental — 25/12/2026

Varredura de `attack.mitre.org`, `ctid.mitre.org` e das organizações `mitre-attack`, `center-for-threat-informed-defense`, `mitre-atlas`, `d3fend` e `mitre` (nesta, só os repositórios mais recentes). **Nenhuma ferramenta ou framework novo**; três fontes de dados centrais publicaram versão em 23/12/2026.

| Item | Antes | Agora |
|---|---|---|
| ATT&CK (E001, E026, E027, E111, E115, E116, E117, E136) | v20.1 · 05/11/2026 | **v20.2** · 23/12/2026 |
| mitreattack-python (E028) | 6.4.1 | **6.5.0** · 23/12/2026 (PyPI), com suporte à v20.2 |
| ATT&CK Website (E075) | v5.2.1 | **v5.2.2** · 22/12/2026 (CHANGELOG) |
| ATLAS (E004) e ATLAS Data (E079) | 2026.11 | **2026.12** · 23/12/2026: 17 táticas (+1), 141 técnicas (+4), 99 subtécnicas (+1) e 41 softwares (+2) |

O que muda para quem consome os dados:

- **ATT&CK v20.2 só acrescenta CTI.** Entraram ARTEX (S9069, framework ofensivo com agentes de IA), VAPOR PANDA (G1060), a campanha contra sistemas de refrigeração na França (C0067, Enterprise e ICS) e a intrusão no Hugging Face por agentes de IA (C0068). Nenhuma técnica, mitigação, Detection Strategy ou Analytic mudou em relação à v20.1.
- **CyberAv3ngers (G1027)** passou a constar também em Enterprise, e 17 relações do grupo com técnicas saíram do bundle ICS. Refaça camadas e relatórios que o usam.
- **ATLAS 2026.12 muda táticas.** Defense Evasion (AML.TA0007) agora se chama Stealth e surgiu Defense Impairment (AML.TA0016), para onde foram AML.T0054, T0076, T0081 e T0094. Prompt Injection: Triggered virou AI Agent Activation (AML.T0157).
- **Scripts:** o padrão de `scripts/attack_dump.py`, `capec_xwalk.py`, `d3fend_xwalk.py` e `fetch_all.sh` ainda é a v20.1. Como as técnicas não mudaram, isso só afeta consultas a grupos, software e campanhas; informe a versão 20.2 nesses casos.

D3FEND: o site continua servindo a 1.6.0 e o arquivo de mapeamentos (JSON) da 1.7.0 ainda dá 404.

Fontes: [notas da v20.2](https://attack.mitre.org/resources/updates/), [attack-stix-data](https://github.com/mitre-attack/attack-stix-data), [mitreattack-python no PyPI](https://pypi.org/project/mitreattack-python/6.5.0/) e [CHANGELOG do ATLAS](https://github.com/mitre-atlas/atlas-data/blob/main/CHANGELOG.md).

### Revisão incremental — 27/12/2026

Varredura de `attack.mitre.org`, `ctid.mitre.org` e das organizações `mitre-attack` (21 repositórios, nenhum novo), `center-for-threat-informed-defense`, `mitre-atlas` e `mitre` (nesta, só os 30 repositórios mais recentes de 609). ATT&CK segue em **v20.2** e ATLAS em **2026.12**.

| Item | Antes | Agora |
|---|---|---|
| SAFBox (E145) | — | **Incluído**: máquina virtual com Heimdall, Vulcan, SAF CLI e CINC Auditor. Repositório iniciado em 10/10/2026; ainda sem imagem pronta |
| MITRE SAF Skills (E146) | — | **Incluído**: 12 skills para agentes de código, uma delas para escrever controles InSpec |
| TIR (E147) | — | **Incluído**: aplicação web que reúne resultados STIG, SRG e SCTM por sistema; `v0.10.4` |
| pySigma e sigma-cli (E089) | 2.1.0 · 4.0.0 | **2.5.0** (15/12/2026) · **4.2.0** (13/12/2026) |

Para acompanhar, ainda sem publicação:

- **Top ATT&CK Techniques (E036):** a branch `am-calculator-update` recebeu em 24/12/2026 dados novos, metodologia revisada e uma lista de dez técnicas de ameaça interna. A versão publicada continua a v2.0.0.
- **D3FEND (E002):** o site ainda serve a 1.6.0; o arquivo de mapeamentos (JSON) da 1.7.0 dá 404.

Fontes: [SAFBox](https://github.com/mitre/safbox), [MITRE SAF Skills](https://github.com/mitre/mitre-saf-skills), [TIR](https://github.com/mitre/tir), [pySigma](https://pypi.org/project/pySigma/) e [sigma-cli](https://pypi.org/project/sigma-cli/) no PyPI e [Top ATT&CK Techniques](https://github.com/center-for-threat-informed-defense/top-attack-techniques).

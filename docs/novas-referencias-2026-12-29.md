# Revisão incremental — 29/12/2026

[← Início](../README.md) · [Catálogo](catalogo.md) · [Histórico](historico-e-manutencao.md)

Varredura de `attack.mitre.org`, `ctid.mitre.org` e das organizações `mitre-attack` (21 repositórios, nenhum novo), `center-for-threat-informed-defense` e `mitre` (nesta, só os 30 repositórios mais recentes de 609). **Nenhuma ferramenta ou framework novo.** ATT&CK segue em v20.2.

| Item | Antes | Agora |
|---|---|---|
| Apache Caldera (E013) | 5.3.0 | 5.3.0 estável · **5.4.0-rc4** em teste (28/12/2026) |
| OpenCTI (E059) | 7.261119.0 | **7.261224.0** |
| Splunk Security Content (E062) | v6.11.0 | **v6.13.0** |
| Stratus Red Team (E090) | v2.38.1 | **v2.39.0** |
| Hayabusa (E101) | v4.4.0 | **v4.6.1** |
| Chainsaw (E102) | v2.18.0 | **v2.18.3** |
| OpenAEV (E119) | 3.261118.0 | **3.261221.0** |
| Threatest (E120) | v1.5.0 | **v1.5.1** |

## Caldera 5.4.0: o que preparar

A rc4 é candidata, não versão final. Nada foi instalado nem executado; os pontos abaixo vêm do README e dos commits da tag.

- **Requisitos:** Python 3.11 ou superior e Node.js 22.12 ou superior para gerar a interface.
- **Plugins:** passam a usar `/api/v2`. Um commit mantém a leitura por `POST /api/rest` para plugins anteriores à 5.4.0. Teste plugins próprios antes de atualizar.

Fontes: [apache/caldera](https://github.com/apache/caldera), [releases do Caldera](https://github.com/mitre/caldera/releases) e as tags Git de cada projeto.

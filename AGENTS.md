# Atualizações

Feed semanal de leituras. O site é público e a extensão abre o feed em uma nova aba.

## Onde está cada coisa

| Preciso de | Abro |
| --- | --- |
| Rever fontes e critérios | `config/sources.yml`, `config/filters.yml` e `config/criteria.md` |
| Entender a coleta e a curadoria | `scripts/collect.mjs` e `prompts/weekly-curation.md` |
| Conferir edições e apresentação | `data/weekly/`, `config/site.yml`, `site/template.mjs` e `site/styles.css` |
| Conferir a extensão | `extension/`, `docs/privacidade.md` e `docs/publicar-extensao.md` |

## Vale sempre

Mantenha credenciais e dados privados fora do repositório. Preserve o histórico das edições. A rotina de `.github/workflows/weekly-curation.yml` está programada para segunda-feira às 14h UTC. Ela coleta, faz a curadoria e orienta o agente a registrar apenas as edições e `data/candidates/seen-index.json`.

## Armadilhas

`npm run collect` acessa fontes externas e grava dados. `npm run build` recria `dist/`. `npm run package:extension` gera ícones e um ZIP em `store/`. A publicação no GitHub Pages tem gatilhos próprios em `.github/workflows/deploy-pages.yml`.

O navegador guarda o endereço da pasta `extension/` quando ela é carregada sem pacote. Se o repositório mudar de lugar, a nova aba dá erro até a extensão ser removida e carregada de novo.

## Como conferir

Valide o JSON pelo contrato do passo 10 da curadoria. Para uma mudança no site, rode `npm run build` e confira a edição atual e o arquivo de semanas. Para revisar apenas a sintaxe, use `node --check site/template.mjs`.

# Estreias de Cinema — Portugal

Página web estática, em português de Portugal, que apresenta as estreias de cinema da semana em Portugal. Os dados são separados da apresentação e carregados dinamicamente a partir de `dados.json` via `fetch`, sem qualquer filme escrito diretamente no HTML.

## Estrutura do projeto

```text
estreias-cinema/
├── index.html   # Interface escura, cartazes em CSS puro, pesquisa, filtros e modal de detalhes
├── dados.json   # Lista estruturada das estreias, pontuações, fontes e data de atualização
└── README.md    # Documentação do projeto
```

## Funcionalidades (Fase 1)

- Design escuro e responsivo (computador, tablet e telemóvel).
- Cartazes gerados integralmente em CSS puro (sem imagens externas nem bibliotecas externas).
- Leitura dinâmica dos filmes a partir de `./dados.json` com `fetch`.
- Pesquisa instantânea por título em português ou título original (insensível a acentos e maiúsculas).
- Filtro por género com suporte para filmes de múltiplos géneros.
- Janela de detalhes (`<dialog>`) com sinopse, realização, distribuidor, classificação etária, duração, estreia e fonte da pontuação.
- Indicação explícita de `"sem dados"` sempre que uma informação não esteja confirmada.

## Estrutura de `dados.json`

O ficheiro `dados.json` contém os campos de topo `atualizadoEm` (data e hora em ISO 8601), `semana`, `pais`, `fontes` e `filmes`. Cada entrada em `filmes` inclui:

| Campo | Descrição |
| --- | --- |
| `titulo` | Título em português |
| `original` | Título original |
| `generos` | Lista de géneros |
| `duracao` | Duração (ex.: `"150 min"`) ou `"sem dados"` |
| `pontuacao` | Pontuação pública (ex.: `"78%"`, `"3,8/5"`, `"95/100"`) ou `"sem dados"` |
| `pontuacaoFonte` | Origem da pontuação pública ou `"sem dados"` |
| `classificacao` | Classificação etária em Portugal (ex.: `"M/12"`) ou `"sem dados"` |
| `estreia` | Data de estreia confirmada em Portugal |
| `realizador` | Nome do(s) realizador(es) |
| `distribuidor` | Distribuidora em Portugal ou `"sem dados"` |
| `sinopse` | Sinopse breve baseada em fontes públicas |

## Como testar localmente

Como a página utiliza `fetch("./dados.json")`, deve ser servida por HTTP em vez de aberta diretamente como `file://`:

```bash
python3 -m http.server 8000
```

Depois abre `http://localhost:8000` no navegador.

## Publicação

Alojada no GitHub Pages a partir da branch `main` (`/`):

- Repositório: `https://github.com/depinapinto/estreias-cinema`
- Página publicada: `https://depinapinto.github.io/estreias-cinema/`

## Fase 2 (planeada)

- Automatização da atualização semanal de `dados.json` (por exemplo via GitHub Actions) a partir de fontes portuguesas fiáveis e verificação automática da validade do JSON.

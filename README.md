# ME315 — Sistema de Credenciamento Docente (PPGE)

Projeto final da disciplina ME315. Aplicação em **Python + Streamlit + SQLite** que lê o currículo Lattes de um docente (HTML da página pública ou XML exportado por ele), cruza os artigos com o SJR (Scimago) de 2022–2025 e calcula se ele atende às regras de credenciamento.

**Entrega:** 3 de dezembro de 2026

> ### Para a correção
>
> | | |
> |---|---|
> | **App publicado** | **[https://me315-credenciamento-bbxizopjjfkxurbyqmkvc7.streamlit.app/](https://me315-credenciamento-bbxizopjjfkxurbyqmkvc7.streamlit.app/)** |
> | **Senha do site** | **`1234`**: o app abre numa tela de senha e nada é calculado antes dela |
> | **Banco SQLite** | **[`scimago_etl/scimago.db`](scimago_etl/scimago.db)**: SJR 2022–2025, 31.449 periódicos, versionado no repositório |
> | **Esquema do banco** | [`scimago_etl/scimago_etl/schema.sql`](scimago_etl/scimago_etl/schema.sql): 10 tabelas e 2 views |
> | **Para testar** | [`lattes_rank/tests/fixtures/artigos_completos.html`](lattes_rank/tests/fixtures/artigos_completos.html) ou o `.xml` da mesma pasta |

## Senha de acesso

O site é protegido por senha. Ao abrir o app aparece só a tela **"Senha do departamento"**;
o upload do Lattes e o cálculo só aparecem depois da senha certa.

- **Senha: `1234`**, também no [app publicado](https://me315-credenciamento-bbxizopjjfkxurbyqmkvc7.streamlit.app/).
- A senha vem dos *Secrets* do Streamlit (chave `senha`). Sem *Secrets* configurados, vale
  `1234`. Para trocar no Streamlit Cloud: *Settings → Secrets* → `senha = "nova-senha"`.
  Localmente, o mesmo vai em `.streamlit/secrets.toml`, que está no `.gitignore` e nunca é
  versionado.
- A comparação usa `hmac.compare_digest` (tempo constante) e o acesso liberado fica só na
  sessão do navegador (`st.session_state`): ao fechar a aba, a senha é pedida de novo.
- Código: `exigir_senha()` em [app.py](app.py). Testes: senha errada mostra erro e não libera;
  sem senha, só a tela de senha aparece; `1234` libera o cálculo ([tests/test_app.py](tests/test_app.py)).

## Banco de dados SQLite

Todo o SJR (Scimago) de 2022–2025 está num banco **SQLite**,
[`scimago_etl/scimago.db`](scimago_etl/scimago.db) (≈ 54 MB). Ele é versionado no
repositório para o app funcionar no Streamlit Cloud sem nenhuma carga extra.

**Como é gerado (etapa 1, [`scimago_etl/`](scimago_etl/README.md)):** os 108 CSVs do Scimago
(27 áreas × 4 anos) são lidos, limpos e deduplicados; o percentil de cada periódico em cada
categoria e ano é calculado e tudo é gravado no SQLite. A carga recria o banco do zero, então
pode ser repetida sem duplicar dados. As decisões de cálculo estão em
[`scimago_etl/DECISOES.md`](scimago_etl/DECISOES.md).

```bash
cd scimago_etl
python -m scimago_etl --pasta "caminho/para/csvs_scimago" --banco scimago.db
```

**Tabelas** (esquema completo em [`schema.sql`](scimago_etl/scimago_etl/schema.sql)):

| Tabela / view | Conteúdo | Linhas |
|---|---|---:|
| `periodico` | Cadastro: um registro por periódico (Sourceid do Scimago) | 31.449 |
| `periodico_issn` | ISSN sem hífen → periódico; é a chave para cruzar com o Lattes | 52.537 |
| `metrica_anual` | SJR, quartil, H-index, documentos e citações por periódico e ano | 122.442 |
| `periodico_categoria_ano` | Posição, nº de periódicos e **percentil** por categoria e ano | 300.883 |
| `categoria`, `area` | 310 categorias e 27 áreas do Scimago | — |
| `periodico_area_ano` | Posição do periódico em cada área e ano | — |
| `qualidade_categoria_ano` | Confiabilidade do percentil (empates, concordância com o quartil Scimago) | — |
| `arquivo_fonte`, `metadado_carga` | Rastreio da carga: arquivos lidos e parâmetros usados | 108 / — |
| view `v_melhor_percentil` | Melhor categoria de cada periódico em cada ano | — |
| view `v_issn_ano` | ISSN + ano → SJR, quartil e melhor percentil | — |

**Como o app usa o banco:** o app abre o banco **somente para leitura** (`mode=ro`, classe
`Banco` em [`lattes_rank/lattes_rank/banco.py`](lattes_rank/lattes_rank/banco.py)), uma vez por
processo (`st.cache_resource`). Para cada artigo do Lattes, ele acha o periódico pelo ISSN em
`periodico_issn` e busca na view `v_melhor_percentil` o maior percentil de 2022–2025. Esse valor
é a nota do artigo. Nada do que o usuário envia é gravado no banco.

**Consulta de exemplo** (pelo terminal, com `sqlite3`):

```bash
sqlite3 -header -column scimago_etl/scimago.db \
  "SELECT ano, titulo, sjr, melhor_percentil, categoria_melhor_percentil
   FROM v_issn_ano WHERE issn = '01621459' ORDER BY ano;"
```

```
ano   titulo                                           sjr    melhor_percentil  categoria_melhor_percentil
2022  Journal of the American Statistical Association  3.397  97.63             Statistics and Probability
2023  Journal of the American Statistical Association  3.922  98.85             Statistics and Probability
2024  Journal of the American Statistical Association  4.103  98.58             Statistics and Probability
2025  Journal of the American Statistical Association  3.79   99.66             Statistics and Probability
```

Nesse caso, um artigo na JASA vale 0,9966 (maior percentil de 2022–2025, de 0–100 para 0–1).

## Equipe

| Nome | RA | Usuário GitHub |
|------|----|----------------|
| Jhuan Marcos Nunes Solis Silva | 266349 | @jhuansolis |
| Bento Rabello Botega | 186461 | @bentobotega |
| Rafael Nóbrega Costa| 296730 | @RNobCst |
| Leonardo Mikhael Lera dos Santos | 266209 | @l266209 |

## Como rodar

```bash
git clone https://github.com/Jhuansolis/me315-credenciamento.git
cd me315-credenciamento
python -m venv .venv
```

Ative o ambiente virtual:

- Linux/macOS: `source .venv/bin/activate`
- Windows (PowerShell): `.venv\Scripts\activate`
  (se der erro de política de execução: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`)

```bash
pip install -r requirements.txt
streamlit run app.py              # senha: 1234
```

O app também está publicado em https://me315-credenciamento-bbxizopjjfkxurbyqmkvc7.streamlit.app/ (senha `1234`).

Testes:

```bash
python -m pytest tests                  # raiz: motor de regras, integração e app
cd lattes_rank && python -m pytest      # etapa 2: parser e banco
```

## Estrutura

```
app.py                interface Streamlit (senha, upload do Lattes em HTML/XML/ZIP, Artigo Y, seleção e nota)
src/
  regras.py           motor de regras: nota (Artigo X), janela de artigos (Artigo Y), pré-seleção
  integracao.py       liga o Lattes (HTML ou XML) e o banco SQLite ao motor de regras
scimago_etl/          etapa 1: CSVs do SJR -> banco SQLite
  scimago.db          o banco SQLite (versionado)
  scimago_etl/schema.sql  tabelas e views do banco
lattes_rank/          etapa 2: Lattes (HTML ou XML) -> artigos com percentil SJR
tests/                testes com pytest
docs/                 documentação do motor de regras
```

## Regras do credenciamento

Resumo; o detalhe e as decisões estão em [docs/motor-de-regras.md](docs/motor-de-regras.md).

- **Artigo X (nota):** cada artigo vale o maior percentil SJR do seu periódico em 2022–2025
  (0 a 1). Contam até 4 artigos distintos; só soma quem tem percentil ≥ 0,25. Apto se a nota
  for ≥ 1,25. O sistema pré-seleciona os 4 melhores e o usuário pode trocar.
- **Artigo Y (ampliação da janela de artigos):** o ano inicial recua conforme o declarado:
  +24 meses por licença parental, +24 meses (uma única vez) para PcD, e + os meses de licença
  médica. Somam-se os meses e arredonda-se para cima em anos. A nota do periódico não muda.
- Artigos duplicados no Lattes contam uma vez. Nenhum dado do usuário é gravado.
- Com o XML, as licenças e o PcD registrados no Lattes aparecem como lembrete no Artigo Y; os
  campos continuam sendo preenchidos pelo docente.

### Estrutura do motor de regras (`src/regras.py`)

Funções puras, sem Streamlit nem SQLite, testadas em `tests/test_regras.py`. Para mudar uma
regra, basta trocar um valor de `ParametrosRegras` ou uma função pequena.

| Elemento | Papel |
|---|---|
| `ParametrosRegras` | Todos os números das regras (24 meses por licença parental, 24 meses de PcD, arredondamento, máx. 4 artigos, corte 0,25, nota mínima 1,25) |
| `calcular_nota` | Nota do Artigo X e contribuição de cada artigo; diz se o docente é apto |
| `preselecionar` | Os 4 melhores artigos (percentil, depois ano mais recente) |
| `remover_duplicatas` | Mesmo DOI, ou mesmo título normalizado e ano, conta uma vez |
| `DeclaracaoArtigoY` | Licenças parentais, PcD e meses de licença médica declarados |
| `janela_de_artigos` | Janela ampliada pelo Artigo Y, com a memória de cálculo mostrada no app |

O fluxo é: `app.py` (interface) → `src/integracao.py` (lê o Lattes e consulta o banco SCImago)
→ `src/regras.py` (janela, pré-seleção e nota).

## Deploy no Streamlit Cloud

1. Fazer o merge das branches na `main` (o banco `scimago_etl/scimago.db` precisa estar na `main`).
2. Em share.streamlit.io, entrar com o GitHub do dono do repositório, clicar em *Create app*,
   escolher o repositório `Jhuansolis/me315-credenciamento`, a branch `main` e o arquivo `app.py`.
3. Em *Advanced settings*, escolher Python 3.12. A senha do app é `1234`; para trocar, ver
   [Senha de acesso](#senha-de-acesso).
4. Abrir o link gerado, enviar o HTML da fixture (`lattes_rank/tests/fixtures/artigos_completos.html`)
   e conferir a nota. O XML da fixture (`artigos_completos.xml`, cabeçalho fictício) deve dar a mesma
   nota e mostrar o lembrete de licença no painel do Artigo Y.

## Etapa 2 — ranking de periódicos a partir do Lattes (`lattes_rank/`)

Lê o HTML **público** do currículo (Ctrl+S na página `lattes.cnpq.br/<ID>`, depois de resolver o captcha) e
devolve os 4 periódicos de maior percentil SJR (máximo de 2022–2025), usando o banco da etapa 1 só para leitura:

```bash
cd lattes_rank
python -m lattes_rank CURRICULO.html --db ../scimago_etl/scimago.db [--top 4] [--json saida.json]
python -m pytest -q
```

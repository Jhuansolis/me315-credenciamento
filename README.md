# ME315 — Sistema de Credenciamento Docente (PPGE)

Projeto final da disciplina ME315. Aplicação em **Python + Streamlit + SQLite** que lê o currículo Lattes de um docente (HTML da página pública ou XML exportado por ele), cruza os artigos com o SJR (Scimago) de 2022–2025 e calcula se ele atende às regras de credenciamento.

**Entrega:** 3 de dezembro de 2026

## Equipe

| Nome | Usuário GitHub | Módulo principal |
|------|----------------|------------------|
| Jhuan | @jhuansolis | 
| _____ | @_____ | 
| _____ | @_____ | 
| _____ | @_____ | 

> Primeira tarefa de cada um: abrir um PR preenchendo sua linha nesta tabela.

## Como rodar

```bash
git clone https://github.com/<usuario>/me315-credenciamento.git
cd me315-credenciamento
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Testes:

```bash
python -m pytest tests                  # raiz: motor de regras, integração e app
cd lattes_rank && python -m pytest      # etapa 2: parser e banco
```

## Estrutura

```
app.py                interface Streamlit (upload do Lattes em HTML/XML/ZIP, Artigo Y, seleção e nota)
src/
  regras.py           motor de regras: nota (Artigo X), janela de artigos (Artigo Y), pré-seleção
  integracao.py       liga o Lattes (HTML ou XML) e o banco SCImago ao motor de regras
sql/schema.sql        definição das tabelas
scimago_etl/          etapa 1: CSVs do SJR -> banco SQLite (scimago.db é versionado)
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
3. Em *Advanced settings*, escolher Python 3.12. O app pede uma senha antes do cálculo: sem
   configuração ela é `1234`; para trocar, coloque `senha = "..."` em *Secrets*.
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

Regras, decisões pendentes e proposta de tabelas futuras estão em [lattes_rank/README.md](lattes_rank/README.md).

## Fluxo de trabalho

Leia o [CONTRIBUTING.md](CONTRIBUTING.md) antes de começar. Resumo: ninguém faz commit direto na `main`; toda mudança entra por Pull Request revisado por outra pessoa.

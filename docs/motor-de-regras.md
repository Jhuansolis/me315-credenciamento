# Motor de regras (Artigos X e Y)

O motor de regras fica em `src/regras.py`. São funções puras: recebem dados simples e devolvem
dados simples, sem importar `streamlit`, `sqlite3` nem `lattes_rank`. Assim ele é testado
isoladamente (`tests/test_regras.py`) e cada regra pode mudar trocando um parâmetro ou uma
função pequena.

O sistema simula o case da disciplina, não um sistema real: o Artigo Y é autodeclarado (nada é
comprovado) e nenhum dado do usuário é gravado.

## 1. Regras de negócio

### Artigo X — nota

- Cada artigo vale o **maior percentil SJR do periódico** em que saiu, em todas as categorias e
  nos anos **2022–2025**. Esse valor não muda quando a janela de artigos é ampliada pelo Artigo Y.
- No banco o percentil está em escala 0–100 (decisão D1 da etapa 1, `scimago_etl/DECISOES.md`);
  a fórmula do case usa 0–1. O motor trabalha em 0–1 e a conversão é feita na integração.
- Contam **artigos distintos**, não periódicos distintos: quatro artigos na mesma revista podem
  entrar os quatro.
- **Duplicatas** (o mesmo artigo cadastrado duas vezes no Lattes) contam uma vez. A chave é o
  DOI normalizado (minúsculas, sem `https://doi.org/` ou `doi:`); sem DOI, o título normalizado
  (minúsculas, sem acentos nem pontuação) mais o ano. Fica a primeira ocorrência; as demais
  aparecem em "não entraram" com o motivo "duplicado".
- Nota = `Σ p_i · I(p_i ≥ 0,25)` sobre **até 4** artigos escolhidos. **Apto se nota ≥ 1,25.**
- O sistema pré-seleciona os 4 artigos de maior percentil (desempate: ano mais recente, depois a
  ordem no currículo) e o usuário pode trocar a seleção.

### Artigo Y — ampliação da janela de artigos

A janela base de artigos é 2022–2025. A ampliação recua só o **ano inicial**; o ano final
continua 2025.

| Situação declarada | Ampliação | Observação |
|---|---|---|
| Licença parental | +24 meses por licença | Cada licença soma |
| PcD (docente, cônjuge ou dependente) | +24 meses, uma única vez | Docente e familiar não se somam |
| Licença médica | + duração total, em meses | Soma de todas as licenças |

- Os benefícios se acumulam, sem teto.
- Somam-se todos os meses e só no fim converte-se em anos, arredondando para cima:
  `anos_extras = ceil(total_meses / 12)` e `ano_inicial = 2022 − anos_extras`.
  Exemplo: 1 licença parental + 5 meses de licença médica = 29 meses → 3 anos → janela 2019–2025.
- O texto do case diz "PcD … até cinco anos"; adotamos +2 anos (janela total de 6 anos).
- O arredondamento é configurável (`"cima"`, `"baixo"` ou `"proximo"`), caso a regra da licença
  médica mude.

## 2. Estrutura do código

| Elemento | Papel |
|---|---|
| `ParametrosRegras` | Todos os números das regras num só objeto imutável: `meses_por_licenca_parental=24`, `meses_pcd=24`, `pcd_conta_uma_vez=True`, `arredondamento="cima"`, `max_artigos=4`, `corte_individual=0.25`, `nota_minima=1.25`. `PARAMETROS_PADRAO` é a instância usada pelo app. |
| `ArtigoPontuavel` | Artigo já pontuado: id (posição no currículo), título, periódico, ano, percentil 0–1, DOI e marca de empate no SJR. |
| `calcular_nota(escolhidos)` | Devolve `ResultadoNota`: contribuição de cada artigo (0 se abaixo do corte), total e `apto`. Recusa mais de `max_artigos`. |
| `preselecionar(artigos)` | Ids dos melhores artigos, com os desempates acima. |
| `remover_duplicatas(artigos)` | Devolve `(mantidos, duplicados)`. |
| `DeclaracaoArtigoY` | O que o docente declara: nº de licenças parentais, PcD do docente, PcD de familiar e meses de licença médica. |
| `meses_de_ampliacao` / `anos_de_ampliacao` | Soma os meses e converte em anos conforme o arredondamento. |
| `janela_de_artigos(ano_min, ano_max, declaracao)` | Devolve `JanelaArtigos` com a janela ampliada e a memória de cálculo (linhas legíveis mostradas no app). |

Comparações com o corte e com a nota mínima usam tolerância de `1e-9`, por causa do ruído de
ponto flutuante na divisão por 100.

## 3. Integração e app

- `src/integracao.py` liga o motor às etapas anteriores: lê o arquivo do Lattes (HTML, XML ou
  ZIP, via `lattes_rank.entrada`), abre o banco SCImago em modo somente leitura, classifica os
  artigos com a janela vinda de `janela_de_artigos` e converte os pontuados em `ArtigoPontuavel`
  (percentil / 100). Os demais (fora da janela, periódico não localizado, sem percentil,
  duplicado) voltam com o motivo, para o usuário entender por que ficaram de fora.
- Com o XML, as licenças e o PcD registrados no Lattes aparecem como lembrete no painel do
  Artigo Y; os campos continuam sendo preenchidos pelo docente.
- `app.py` só cuida da interface: upload, painel do Artigo Y com a memória de cálculo, seleção
  de até 4 artigos (pré-selecionados), resultado com a contribuição de cada um e a lista de
  artigos que não entraram. Mudar o Artigo Y recalcula a janela e refaz a pré-seleção.

## 4. Fora do escopo

Login individual, perfis distintos para docente e comissão, histórico de avaliações, fila de
pedidos, comprovação de licenças e casamento de periódicos por nome.

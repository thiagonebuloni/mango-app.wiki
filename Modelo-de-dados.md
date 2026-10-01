**Para quem é:** quem vai mexer em persistência, migração, backup ou nos
agregados de período. A visão geral do código está em [[Arquitetura]].

# Modelo de dados

Tudo vive em um **SQLite local** (`mango.db`, via `sqflite`), acessado por um
singleton: `DBHelper.instance`. O `init()` é chamado em `main()`, antes do
primeiro frame; usar o `db` sem ele lança `StateError`.

## Tabelas

**`expenses`** — os lançamentos.

| Coluna | Tipo | Nota |
| --- | --- | --- |
| `id` | INTEGER PK AUTOINCREMENT | |
| `valor` | INTEGER | sempre em **centavos** |
| `data_hora` | INTEGER | `millisecondsSinceEpoch` |
| `categoria` | TEXT | `name` do enum `Category` |
| `forma` | TEXT | `name` do enum `PaymentMethod` |
| `descricao`, `estabelecimento` | TEXT | |
| `origem` | TEXT | `manual` ou `ocr` |
| `tipo` | TEXT | `despesa` ou `receita` (`DEFAULT 'despesa'`) |
| `foto` | TEXT | caminho da cópia da foto do cupom |
| `raw` | TEXT | texto bruto do OCR |

**`merchants`** — a memória de categorização: `merchant` (TEXT, PK) → `categoria`.
A chave é o estabelecimento **normalizado** (`ReceiptParser.normalizeMerchant`:
minúsculas, sem acentos, sem pontuação, sem CNPJ e **sem o sufixo de parcela**),
então `LOJA 1/10` e `LOJA 2/10` compartilham a mesma linha.

**`profile`** — linha única (`CHECK (id = 1)`): `nome`, `avatar`,
`cor` (ARGB), `tema_claro`, `avatar_img`, `avatar_ax`, `avatar_ay`,
`avatar_zoom`.

**`seguranca`** — linha única, e **não entra em exportação nenhuma**:
`pin_hash`, `pin_salt`, `pin_iter`, `pin_len`, `biometria`,
`tentativas_falhas`, `bloqueado_ate`.

## Convenções de persistência

- **Dinheiro em centavos inteiros** e **data em epoch millis**: nada de ponto
  flutuante (erro de arredondamento) e nada dependente de locale.
- **Enums gravados por `name`**, com leitura tolerante (`CategoryX.fromName`,
  `PaymentMethodX.fromName`, `EntryKindX.fromName`) — um valor desconhecido cai
  em um padrão em vez de quebrar a leitura de um backup.
- **Uma linha só** para `profile` e `seguranca`: são configurações do aparelho,
  não coleções.
- **Leituras ordenadas** do mais recente para o mais antigo (`data_hora DESC`).

## Migrações

`onCreate` cria as quatro tabelas. `onUpgrade` aplica o que falta, de forma
**idempotente**: antes de cada `ALTER TABLE` ele consulta `PRAGMA table_info` e
só adiciona a coluna se ela não existir. Isso protege contra reexecução e contra
um banco que já passou por parte do caminho.

Histórico (a lista canônica é o `onUpgrade`, e a versão em vigor é a constante
`DBHelper._dbVersion`):

| Versão | Mudança |
| --- | --- |
| v1 | `expenses` + `merchants` |
| v2 | `profile` |
| v3 | coluna `tipo` em `expenses` (despesa/receita) |
| v4 | coluna `tema_claro` em `profile` |
| v5 | `avatar_img`, `avatar_ax`, `avatar_ay`, `avatar_zoom` em `profile` |
| v6 | tema padrão passa a escuro em bancos novos (`tema_claro DEFAULT 0`) |
| v7 | tabela `seguranca` (bloqueio com PIN + biometria), nasce vazia |
| v8 | `tentativas_falhas` e `bloqueado_ate` em `seguranca` (trava por tentativas) |

**Regra que não se quebra:** migração nunca apaga lançamento. Bancos antigos
ganham a coluna nova com um padrão sensato (perfis sem `avatar_img` seguem no
emoticon; sem `tema_claro`, caem no tema atual; um banco sem bloqueio segue
liberado).

### Adicionando uma migração

1. Suba `_dbVersion` em `DBHelper`.
2. Acrescente o bloco `if (oldVersion < N)` no `onUpgrade`, conferindo antes
   com `PRAGMA table_info` (padrão já usado por v4, v5 e v8).
3. Atualize o `onCreate` também, se for tabela nova — ele precisa descrever o
   estado final, não o histórico.
4. Registre a mudança no `CHANGELOG.md` sob a versão que a introduz.

## Duplicatas: `chaveUnica`

`Expense.chaveUnica` é a identidade usada na importação de backup: **tipo,
valor, data/hora, categoria, forma, descrição, estabelecimento e origem**.

Os dois campos de texto entram prefixados pelo próprio comprimento
(`tamanho:valor`), o que torna a codificação **injetiva**: um `|` dentro da
descrição não consegue colidir com o separador. Sem isso, `"a" + "b|c"` e
`"a|b" + "c"` gerariam a mesma chave.

No `mergeAll` o comportamento é deliberadamente conservador: nada é apagado,
duplicatas (do arquivo ou já cadastradas) são ignoradas e os lançamentos que só
existem no aparelho são preservados.

## Períodos e agregados

`Periods` normaliza as bordas de período — e a **semana começa na segunda-feira**,
padrão brasileiro:

- `startOfDay`, `startOfWeek`, `startOfMonth`.
- `PeriodRange(start, end)` com `end` **inclusivo** (o `endExclusive` soma um dia
  para as comparações).

Os totais não são guardados: são sempre calculados a partir da lista de
lançamentos (`totalOf`, `totalReceitas`, `saldoOf`, `summarize`, `sumByDay`,
`sumByCategory`, `sumByPayment`). É uma escolha de simplicidade — o volume de um
app pessoal cabe em memória, e assim não existe agregado que fique fora de
sincronia com os lançamentos.

## Backup: `CsvBackup`

O CSV é a única forma de exportação, e o formato foi escolhido para abrir direto
no Excel/LibreOffice:

- separador `;` e campos de texto entre aspas, com escape `""`;
- cabeçalho
  `tipo;valor;data_hora;categoria;forma;descricao;estabelecimento;origem`;
- data em **ISO-8601** e valor em **centavos**, para não depender de locale;
- linhas começando com `#` são comentários: `# MANGO_BACKUP v2`, o aviso
  `# AVISO;...` e `# PERFIL;nome=...;avatar=...;cor=...;tema=...`;
- limites de import: `CsvBackup.maxBytes` e um teto de linhas, para um arquivo
  escolhido por engano (ou um vídeo renomeado para `.csv`) não derrubar o app
  por memória.

O que **não** entra no arquivo: a foto do avatar, o caminho da foto do cupom e o
texto bruto do OCR (`raw`) — e a tabela `seguranca`, cuja ausência é intencional
(veja [[Backup-e-privacidade]]).

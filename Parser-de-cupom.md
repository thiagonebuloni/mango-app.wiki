**Para quem é:** quem for mexer na leitura do cupom, corrigir um caso que o app
errou ou entender por que ele preencheu algo estranho. Para o uso no dia a dia,
veja [[Guia-de-uso]].

# Parser de cupom

`lib/services/receipt_parser.dart` — **sem nenhuma dependência de Flutter**, só
Dart puro. É o que permite testá-lo direto, sem widget nem banco.

Entrada: o texto cru devolvido pelo OCR. Saída: `ReceiptDraft`
(`estabelecimento`, `dataHora`, `totalCentavos`, `pagamento`, `itens`,
`textoOcr`). Nada disso é gravado sozinho: o formulário abre pré-preenchido para
conferência — o parser é heurístico, e a conferência humana faz parte do desenho.

## O que o cupom brasileiro entrega

Cupons SAT CF-e / NFC-e e cupons comuns são padronizados o bastante para que
regras simples resolvam a maioria dos casos. Toda comparação de palavra-chave
passa por `_fold`: minúsculas e **sem acentos** (`á→a`, `ç→c`…), para
`"CRÉDITO"`, `"credito"` e uma leitura sem acento caírem na mesma regra.

### Estabelecimento (`_merchant`, `_cleanMerchant`)

1. Procura a linha do **CNPJ** e olha as **duas linhas anteriores** — o nome
   costuma vir logo acima.
2. Sem nome reconhecível: usa `CNPJ <número>` como identificação.
3. Sem CNPJ: tenta as **três primeiras** linhas "curtas e capitulares".

Uma linha só é aceita como nome se tiver entre 3 e 40 caracteres e **não**
parecer endereço nem código fiscal (descarta quem casa com
`cnpj|cpf|ie|av\.|rua|r\.` ou que contenha valor monetário).

### Data e hora (`_dateTimeFrom`, `_dateInLine`, `_buildDate`)

O cupom traz **várias** datas (validade da promoção, vencimento de parcela,
fabricação…), então cada data candidata recebe uma pontuação e ganha a melhor:

- **+2** se a linha tem palavra típica da venda — `data`, `emiss`, `exped`,
  `venda`, `cupom`, `sat`, `nfce`, `nfe`, `autentic`, `movimento`, `caixa`,
  `pedido`, `hora`;
- **−2** se tem palavra de data que **não** é a do gasto — `valid`, `venc`,
  `fabric`, `promoc`, `sorteio`;
- **+1** se a data veio com hora (data de validade raramente tem).

Empate: a **primeira** data válida. A hora é buscada **na mesma linha** e, se não
achar, **na linha seguinte** — é assim que vários cupons SAT imprimem.

`_buildDate` valida de verdade: mês 1–12, dia 1–31, existência real da data
(31/02 é descartado), **ano de 2 dígitos** vira `20xx` e o ano precisa estar
entre 2000 e 2100. Sem isso, um OCR que troca dígitos ("32/13/2026") faria o
`DateTime` normalizar tudo em silêncio e gravar a data errada.

### Total (`_total`)

Procura marcadores fortes — `valor a pagar`, `valor total`, `total a pagar`,
`total pago`, `valor a cobrar` — **excluindo** linhas que citam "total" mas não
são o total a pagar (`troco`, `itens`, `subtotal`…).

Fallback: o **maior valor monetário** do texto. É útil na maioria dos cupons e é
também o ponto mais frágil do parser: em um cupom com desconto grande ou linha de
valor atípica, o maior número pode não ser o que você pagou. **Confira sempre o
campo Valor.**

### Forma de pagamento (`_paymentMethod`)

A ordem das regras importa:

1. `pix`
2. `credito` (**antes** de débito: "CRÉDITO A VISTA" é cartão, não dinheiro)
3. `debito`
4. `dinheiro`
5. `À VISTA` (com ou sem acento) → **dinheiro**
6. `cartao` → crédito

E, por cima de tudo: **se o cupom é parcelado, a forma é forçada para
crédito**, mesmo que a palavra não apareça legível.

### Parcelas (`parcelas`, `_parcelaInLine`, `_parcelaValida`)

Três formatos são reconhecidos: `2/10`, `2 de 10` e `EM 10X` / `10X` /
`10 vezes`. Quando há mais de um palpite na página, vale o de **maior total**.

Duas armadilhas tratadas explicitamente:

- **`_pareceData`** — `20/03` é data, não parcela "20/03": a linha é descartada
  quando o que vem depois do `x/y` continua sendo uma data, ou quando a própria
  linha tem uma data sem contexto de parcelamento (`parc`/`prest`).
- **`_temContextoParcela`** — exige palavra-chave de parcelamento **na mesma
  linha ou nas vizinhas**, porque o OCR às vezes quebra "PARCELA" e "2/10" em
  duas linhas.

`maxParcelas = 60` trava leitura errada do OCR (uma "parcela 2/9999" não vira
9.999 lançamentos).

O sufixo canônico é montado por `withParcelaSuffix` → `LOJA XYZ 2/10`, e as três
funções de sufixo têm papéis diferentes:

| Função | Uso |
| --- | --- |
| `parseParcelaSuffix` | ler `x/y` do fim do estabelecimento ao salvar |
| `stripParcelaSuffix` | nome base, para a memória de categoria e as cópias |
| `withParcelaSuffix` | escrever o sufixo (não duplica se já houver) |

Quem **divide o valor e cria as cópias mensais** é `expandirParcelas`, em
`lib/state/providers.dart` — o parser só identifica ([[Modelo-de-dados]]).

### Itens (`_items`)

Usado apenas como apoio na tela. Uma linha vira item se tiver ≥ 8 caracteres,
uma **unidade** (`un`, `kg`, `cx`, `lt`, `pc`, `fd`, `sc`) e ao menos um valor
monetário — o que naturalmente exclui as linhas de total/troco/CNPJ/tributos.

## Valores monetários (`moneyToCentavos`)

Converte `1.234,56` em **centavos** (123456). O OCR às vezes devolve um valor
malformado com dígitos demais, fora do alcance de `int`: em vez de lançar
`FormatException` e derrubar o parse inteiro, **trava no teto do app**
(`maxCentavos`, R$ 1 trilhão) — o mesmo limite que o campo de valor manual usa.
Um valor absurdo no formulário é visível e corrigível; uma exceção no meio do
parse perderia o cupom inteiro.

## Categoria não é aqui

A categoria sai do `Categorizer` (`lib/services/categorizer.dart`), em duas
camadas:

1. **memória por estabelecimento** — se você já categorizou aquele
   estabelecimento, repete (é assim que o app "aprende" com as correções);
2. **regras por palavra-chave** — um dicionário local (mercado, transporte,
   saúde, lazer, moradia, alimentação), avaliado **do mais específico para o mais
   genérico**; o que não casa vira `outros`.

`guessByKeywords` é síncrona e pura, então as regras são testadas sem banco.
`Categorizer.fallback` é o ponto de extensão para um resolvedor externo
([[Arquitetura]]).

## Como estender

1. Reproduza o caso em um teste primeiro. Um cupom novo é uma **string** em
   `test/parser_test.dart` — o grupo `ReceiptParser` já tem vários, e
   `test/audit_probe_test.dart` cobre texto adversarial.
2. Ajuste a regra **no ponto certo**: nome em `_merchant`/`_cleanMerchant`, data
   em `_dateHints`/`_dateExclusions`, total nos marcadores de `_total`,
   pagamento em `_paymentMethod`, parcela em `_parcela*`, categoria no
   dicionário de `guessByKeywords`.
3. Prefira **ampliar as listas de palavras-chave** a escrever um caso especial:
   essas listas são o "modelo" deste parser.
4. Rode `flutter test` — e lembre que mexer no `Categorizer` também afeta o
   grupo `Categorizer` de `test/parser_test.dart`.

## Limites conhecidos (de propósito)

- O fallback do total escolhe o **maior** valor: conferir o campo Valor é parte
  do fluxo, não uma falha a "consertar" com mais heurística.
- O nome do estabelecimento é heurístico por posição (linhas acima do CNPJ);
  cupons com layout muito diferente podem cair no fallback `CNPJ …`.
- Não há IA nem rede envolvida. `lib/services/ai_fallback.dart` existe como
  ponto de extensão desligado.




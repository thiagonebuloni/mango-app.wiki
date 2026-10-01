**Para quem é:** quem for adicionar uma frase, traduzir uma tela nova ou
entender por que uma string "só em português" não compila.

# Internacionalização

O app fala **pt-BR** e **en-US**. O idioma vem do **aparelho** — inglês (qualquer
`en_*`) abre em en-US, todo o resto abre em pt-BR. Não existe troca manual dentro
do app.

## O contrato: `AppStrings`

`lib/l10n/app_strings.dart` declara uma classe abstrata com **todas** as frases
do app, mais os tipos auxiliares (`DatePatterns`, `FilePatterns` de moeda/data e
os agrupadores de texto). As traduções são `part` do mesmo arquivo:

| Arquivo | Papel |
| --- | --- |
| `app_strings.dart` | o contrato: `abstract class AppStrings` + `DatePatterns` |
| `app_strings_pt.dart` | `class PtBrStrings` — pt-BR |
| `app_strings_en.dart` | `class EnUsStrings` — en-US |
| `app_locale.dart` | resolve o locale do sistema e expõe `context.strings` |
| `l10n_format.dart` | moeda e datas por locale (`intl`) |

**A propriedade central: a paridade é garantida pelo compilador.** Como as duas
classes implementam a mesma abstração, uma frase nova que ficar só em português
**não compila** — o erro aparece imediatamente, não em produção na tela do
usuário. Não existe passo de "sincronizar traduções": implementar as duas é a
única forma de o projeto compilar.

Nos bastidores, `AppStrings.of(locale)` escolhe a classe; as telas nunca decidem
o idioma, só leem `context.strings`.

## Resolução do locale

`lib/l10n/app_locale.dart`:

- `supportedAppLocales` — a lista de locales suportados, passada ao `MaterialApp`;
- `resolveAppLocale(locale)` — a regra: `en*` → `en_US`, o resto (inclusive
  `null`) → `pt_BR`;
- `intlLocaleName(locale)` — o nome que o `intl` entende (`en_US` / `pt_BR`);
- a extensão `context.strings`.

Em `lib/main.dart`, o idioma é resolvido **antes do primeiro frame** (para o
`Intl.defaultLocale` e o `initializeDateFormatting` já estarem certos) e o
`MaterialApp` reavalia pelo `localeResolutionCallback` — assim o app acompanha uma
troca de idioma do sistema **com o app aberto**.

O `MaterialApp` também registra os delegates do `flutter_localizations`
(`GlobalMaterialLocalizations` e companhia), o que traduz os widgets do próprio
Material: botões do seletor de data, "Cancelar"/"OK", rótulos de acessibilidade.

> **`localeTest`:** o ambiente do `flutter_test` resolve sempre para `en_US`, e
> esse valor não chega ao `localeResolutionCallback`. Por isso `MangoApp` aceita
> `localeTest` — é assim que um teste de widget espera frases em pt-BR. Em
> produção o parâmetro é `null` e vale o aparelho.

## Formatação por locale

`lib/l10n/l10n_format.dart` cuida do que **não** é frase:

- **`formatMoney(centavos, locale)`** — `NumberFormat.currency` com o símbolo do
  locale (`R$` / `$`) e 2 casas. Os valores continuam guardados em centavos
  inteiros; a moeda é só apresentação.
- **`formatDate(data, pick, locale)`** — usa `DatePatterns` do contrato, então
  cada idioma define seus padrões:

| Campo | pt-BR | en-US |
| --- | --- | --- |
| `dayMonth` / `dayMonthYear` | `dd/MM` · `dd/MM/yyyy` | `MM/dd` · `MM/dd/yyyy` |
| `dayMonthYearTime` | `dd/MM/yyyy  HH:mm` | `MM/dd/yyyy  HH:mm` |
| `monthYear` / `monthName` | `MMMM yyyy` · `MMMM` | idem (nome do mês é traduzido pelo `intl`) |
| `shortDay` / `shortDayMonth` | `dd` · `dd/MM` | `dd` · `MM/dd` |
| `weekdayDayMonth` | `EEE, dd/MM` | `EEE, MM/dd` |

**Categorias e formas de pagamento** não são traduzidas por `switch` nas telas: o
banco guarda o `name` do enum (`mercado`, `credito`…), e o contrato expõe
`categoriaLabel(name)`, `pagamentoLabel(name)` e `tipoLabel(name)`. Assim a chave
no banco fica estável e independente de idioma, e a tela mostra o texto certo
(`Groceries`, `Credit`, `Expense`).

## Como adicionar uma frase

1. Declare na classe abstrata em `app_strings.dart`:
   ```dart
   String get minhaFrase;
   String minhaFraseComParam(String valor);
   ```
2. Implemente **nos dois** arquivos (`_pt` e `_en`). O compilador cobra.
3. Use na tela: `context.strings.minhaFrase`.
4. Se for texto exibido a partir de um enum do banco, prefira uma função de
   rótulo (como `categoriaLabel`) em vez de traduzir a tela por conta própria.

Frases com número usam as funções com parâmetro
(`pinDigitos(int n)`, `importacaoOk(int novos, int dups, String ignoradas)`) em
vez de concatenar na tela.

## Como adicionar um idioma

1. Crie `lib/l10n/app_strings_xx.dart` como `part` de `app_strings.dart` e
   implemente **todas** as frases do contrato.
2. Registre a classe em `AppStrings.of` (`lib/l10n/app_strings.dart`).
3. Acrescente o `Locale` em `supportedAppLocales` e ajuste
   `intlLocaleName` (`lib/l10n/app_locale.dart`).
4. Ajuste `resolveAppLocale` — hoje a regra é "inglês ou pt-BR"; um terceiro
   idioma precisa de uma decisão explícita de mapeamento.
5. Adicione o `initializeDateFormatting` correspondente em `main()`.
6. Cubra no `test/l10n_test.dart`: resolução, escolha da classe, e que as frases
   de fato diferem (o teste compara en-US com pt-BR frase a frase, pegando o caso
   de uma tradução que ficou igual por descuido).

## Testes

- `test/l10n_test.dart` — resolução do locale, `AppStrings.of`, formatação por
  locale e a `LockScreen` renderizada traduzida.
- `test/widget_test.dart` — a maioria dos testes de UI espera frases em pt-BR
  (por isso o `localeTest`).

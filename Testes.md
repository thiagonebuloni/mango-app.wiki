**Para quem é:** quem for rodar, entender ou acrescentar testes.

# Testes

```bash
flutter test              # a suíte inteira
flutter test test/parser_test.dart          # um arquivo
flutter test --plain-name 'parcelas'        # um caso pelo nome
flutter analyze           # precisa terminar em "No issues found!"
```

O CI roda exatamente `flutter analyze` + `flutter test` ([[CI-e-release]]).
Localmente os testes rodam na Dart VM, **sem Android SDK**.

## Estratégia

A regra que organiza a suíte: **o que pode ser função pura, é testado como função
pura.** `ReceiptParser`, `Categorizer`, `seguranca.dart`, `parseMoneyInput`,
`expandirParcelas`, `addMonths`, `CsvBackup` e o log de falhas não dependem de
widget nem de plugin — então têm testes rápidos e determinísticos, sem
`pumpWidget` e sem emulador. Os testes de widget ficam para **fluxo** (abrir
tela, tocar, ver o resultado).

## Onde está cada coisa

| Arquivo | Cobre |
| --- | --- |
| `parser_test.dart` | `ReceiptParser`, `Categorizer` (regras locais) e `Parcelas (x/y + expansão mensal)` |
| `backup_test.dart` | `CsvBackup` v2: exportar com perfil, linha de aviso, e o import de volta |
| `seguranca_test.dart` | `pinValido`, `criarConfigPin`, `verificarPin`, `rehashearPin`, `duracaoTrava`, `registrarFalhaDePin`, `SegurancaConfig` |
| `lock_test.dart` | `LockGate`, o teclado da `LockScreen`, a trava por tentativas (a espera **sobe com o tempo**) e o `BloqueioNotifier` |
| `seguranca_screen_test.dart` | a tela de Segurança (criar/alterar/desativar) |
| `l10n_test.dart` | `resolveAppLocale`, `AppStrings.of`, formatação por locale e a `LockScreen` traduzida |
| `crash_log_test.dart` | formatação do evento e o arquivo de falhas (em diretório de teste) |
| `receipt_photo_test.dart` | `salvarFotoCupom`, `fotoCupomPodeSerApagada`, `apagarFotoCupom`, `apagarCopiaTemporaria` |
| `app_info_test.dart` | `formatarVersao` |
| `widget_test.dart` | os fluxos de UI: backup CSV, lançamento manual (com date picker), relatórios, primeiro acesso, avatar e recorte, limite e foto do cupom, landing, cor de fundo em todas as telas, Segurança e Diagnóstico |
| `audit_probe_test.dart` | entradas extremas e maliciosas: `parseMoneyInput`, `expandirParcelas` com datas extremas, OCR adversarial, CSV malicioso, limites do import, limites do perfil |
| `audit_probe2_test.dart` | caminho de crash no formulário, o seletor de data/hora, valores gigantes do OCR e as fronteiras do `DateTime` |
| `fakes_seguranca.dart` | os dublês usados pelos testes (autenticador biométrico e relógio) — não é uma suíte |

Os `audit_probe*` merecem uma nota: eles não testam "o caminho feliz", e sim o
que acontece com **entrada absurda** — um valor colado com 400 dígitos, um
`DateTime` perto do máximo absoluto, um CSV com aspas quebradas. É onde estão
guardadas as decisões de robustez (travar no teto em vez de lançar, ignorar linha
inválida em vez de perder o arquivo).

## Os pontos de injeção (por que os testes não precisam de plugin)

O código foi desenhado para ser testável, e isso aparece em escolhas concretas:

| Ponto | Para quê |
| --- | --- |
| `autenticadorBiometricoProvider` | a biometria real (`local_auth`) é trocada por um falso |
| `relogioProvider` | `DateTime.now` é injetável — a espera da trava é testada sem dormir 30 s |
| `BloqueioNotifier.janelaCorrida` | a janela pós-desbloqueio é zerada no teste |
| `MangoApp.localeTest` | o `flutter_test` resolve sempre `en_US`; isto fixa o idioma do "aparelho" |
| `dir:` em `crash_log` e `receipt_photo` | as funções de arquivo rodam sem `path_provider` |
| `validarTamanhoImagem(bytes, strings)` | a validação recebe as frases por parâmetro |
| `reiniciarFila()` (`@visibleForTesting`) | reinicia a fila de escrita do log de falhas entre testes |

## Armadilha: teste que depende da data de hoje

Um caso real que já quebrou o CI, e que vale como regra: um teste do seletor de
data tocava sempre no **dia 15** do mês. Como `_pickDate` limita o seletor a
`lastDate = hoje + 1 dia`, do **dia 1 ao 14** o dia 15 está desabilitado — o
toque não fazia nada e o teste falhava. Passava no fim do mês e quebrava no
começo, o pior tipo de falha.

A correção foi **derivar a expectativa de `DateTime.now()`** em vez de fixar um
dia no código. Vale para qualquer teste novo:

- datas esperadas: calcule a partir de `DateTime.now()`, nunca hardcode;
- datas de entrada: quando o teste precisa de um valor fixo, use um `DateTime`
  explícito (`DateTime(2026, 3, 20)`) — mas nunca misture com "hoje";
- períodos (dia/semana/mês): teste as funções de borda (`Periods.startOfWeek`)
  com datas fixas; a semana começa na **segunda**.

## Convenções ao escrever um teste

- Nomeie pelo comportamento, em português, como o resto da suíte:
  `'cancelar o seletor de hora mantém a hora original'`.
- Ao corrigir um bug, **primeiro** escreva o teste que falha — é o que garante
  que a correção é a que resolve aquele caso.
- Prefira testar a **função pura** a montar a tela; `pumpWidget` só quando o que
  está em jogo é o fluxo (navegação, validação de formulário, diálogo).
- Não dependa de ordem entre testes: a fila do log de falhas, o relógio e o
  autenticador são reinjetados por teste justamente para isso.

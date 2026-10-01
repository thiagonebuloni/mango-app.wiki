**Para quem é:** quem vai mexer no código e quer o mapa antes de abrir os
arquivos. Para usar o app, veja [[Guia-de-uso]].

# Arquitetura

O Mango é um app Flutter de tela única, **sem backend**: a UI fala com um estado
reativo (Riverpod), que fala com o SQLite local. Não existe camada de rede — e o
APK de release nem tem permissão de internet.

## Camadas

```mermaid
flowchart TD
    UI["lib/screens + lib/widgets<br/>telas e componentes"] --> STATE["lib/state/providers.dart<br/>Riverpod: estado reativo"]
    STATE --> DB["lib/db/db.dart<br/>DBHelper + CsvBackup + Periods"]
    STATE --> SRV["lib/services<br/>OCR, parser, categorizer, segurança, fotos, falhas"]
    DB --> SQLITE[("mango.db<br/>SQLite via sqflite")]
    SRV --> NATIVE["MainActivity.kt<br/>canal nativo mango/ocr (ML Kit)"]
    SRV --> FILES["Arquivos privados<br/>fotos do cupom + falhas.jsonl"]
```

| Pasta | Papel |
| --- | --- |
| `lib/models/` | tipos do domínio (`Expense`, `Category`, `PaymentMethod`, `UserProfile`, `SegurancaConfig`, `TentativasBloqueio`, `ReceiptDraft`, `ReceiptItem`) e a serialização de cada um |
| `lib/db/` | persistência: `DBHelper` (SQLite, migrações, consultas e agregados) e `CsvBackup` (exportar/importar) |
| `lib/state/` | Riverpod: provedores, notificadores e as funções puras de agregação e parcelas |
| `lib/services/` | regras que não dependem de widget: OCR, parser de cupom, categorizador, PIN/biometria, fotos, log de falhas |
| `lib/screens/` | uma tela por arquivo, mais os "portões" de entrada |
| `lib/widgets/` | componentes reusados (`avatar.dart`, `common.dart` com formatação, tiles e o menu do FAB) |
| `lib/l10n/` | contrato de frases, traduções e formatação por locale ([[Internacionalização]]) |
| `lib/theme/` | tema derivado da cor de fundo escolhida no perfil |

## Fluxo do cupom (o caminho principal)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as capture_screen
    participant O as OcrService
    participant P as ReceiptParser
    participant K as Categorizer
    participant F as expense_form_screen
    participant S as ExpensesNotifier
    participant D as mango.db
    U->>C: foto (câmera ou galeria)
    C->>C: recusa acima de kMaxReceiptImageBytes
    C->>O: extractText(path)
    O-->>C: texto puro (on-device)
    C->>P: parse(texto)
    P-->>C: ReceiptDraft
    C->>K: categorize(estabelecimento, textoOcr)
    K-->>C: categoria (memória > palavras-chave)
    C->>F: ExpenseFormScreen.fromReceipt(...)
    U->>F: confere e salva
    F->>S: add(expense)
    S->>S: expandirParcelas
    S->>D: insert (batch quando parcelado)
```

Três decisões de desenho que valem saber:

- **O app nunca grava direto do OCR.** Toda leitura termina em um formulário para
  conferência humana — o parser é heurístico ([[Parser-de-cupom]]).
- **Se o fluxo do cupom falha** (picker, tamanho, OCR ilegível), a falha é
  registrada no log local com o contexto `ocr`, o usuário vê um aviso e o
  formulário **manual em branco** abre no lugar — o usuário nunca fica preso.
- **A foto é copiada** do cache do `image_picker` para os documentos do app no
  momento de salvar; é essa cópia que vai para o banco
  (`lib/services/receipt_photo.dart`, veja [[Modelo-de-dados]]).

## Estado (Riverpod)

Todos os provedores vivem em `lib/state/providers.dart`:

| Provedor | O que é |
| --- | --- |
| `expensesProvider` | lista de lançamentos; toda mutação chama `_reload()` |
| `expensesForReportsProvider` | a mesma lista para os relatórios, reagindo a `expensesProvider` |
| `profileProvider` | perfil do usuário; `null` = primeiro acesso |
| `perfilInicialProvider` | perfil já lido em `main()`, antes do primeiro frame (evita abrir com a cor errada) |
| `segurancaProvider` | configuração do bloqueio; `null` = desativado |
| `bloqueioProvider` | a tranca em si: `true` = travado (nasce travado) |
| `tentativasProvider` | PINs errados e espera em vigor |
| `autenticadorBiometricoProvider` | biometria; os testes injetam um falso |
| `relogioProvider` | `DateTime.now` injetável — deixa a trava por tentativas ser testada sem dormir de verdade |

As agregações são **funções puras** no mesmo arquivo, fora dos notificadores:
`expandirParcelas`, `addMonths`, `summarize`, `sumByCategory`, `sumByPayment`,
`totalOf`, `totalReceitas`, `saldoOf`. É isso que permite testá-las sem widget e
sem banco ([[Testes]]).

## Os dois portões de entrada

`lib/main.dart` monta `LockGate` → `MangoApp` → `ProfileGate`:

- **`ProfileGate`** decide entre `FirstRunScreen` (sem perfil) e `LandingScreen`.
  Enquanto o perfil carrega, mostra o splash do app em vez de um spinner solto.
- **`LockGate`** observa o ciclo de vida: com PIN ativo, o conteúdo fica
  **desmontado** atrás da `LockScreen`, então nada dele aparece no "app recentes"
  do Android. A tranca volta a cada ida ao segundo plano, mas uma **janela de
  corrida** (padrão de 3 s, injetável no teste) ignora o `resumed` que algumas
  OEMs entregam por conta do próprio sucesso da biometria.

`main()` também liga o log de falhas **antes de tudo** (`iniciarLogDeFalhas` e
`instalarHandlersDeErro`), para pegar um erro de abertura (banco/perfil) que de
outra forma só apareceria no `logcat`.

## Sem rede, por design

- O OCR é ML Kit empacotado no APK, chamado por canal nativo (`mango/ocr`, em
  `MainActivity.kt`) — sem plugin intermediário, para o APK levar só o modelo
  latino. É esse modelo embutido que também explica o tamanho do APK.
- `INTERNET` e `ACCESS_NETWORK_STATE`, que as bibliotecas arrastam, são
  **removidas** no manifesto mesclado do release — e o workflow de release falha
  se elas reaparecerem ([[CI-e-release]]).
- `lib/services/ai_fallback.dart` é um ponto de extensão **documentado e
  desligado** (Gemini Flash, enviando só o texto do OCR). Ligar isso quebra a
  promessa de 100% offline, então é decisão consciente, não acidente.

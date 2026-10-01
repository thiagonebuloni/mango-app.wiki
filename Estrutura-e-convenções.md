**Para quem é:** quem for fazer a primeira mudança no código e quiser seguir o
jeito que o projeto já faz as coisas — e quem precisa achar "onde mexo pra isso".

# Estrutura e convenções

## O mapa

O README tem a árvore completa com um comentário por arquivo (seção
*Estrutura*); o resumo em camadas é este:

```
lib/
├── main.dart            # app + LockGate + ProfileGate
├── models/models.dart   # Expense, Category, PaymentMethod, ReceiptDraft,
│                        # UserProfile, SegurancaConfig
├── db/db.dart           # SQLite (sqflite), perfil, bloqueio, agregações
├── state/providers.dart # Riverpod: gastos, perfil, sumários, segurança
├── theme/               # tema a partir da cor de fundo do perfil
├── l10n/                # contrato de frases + pt-BR + en-US + formatação
├── services/            # OCR, parser de cupom, foto, categorizador,
│                        # segurança, log de falhas, IA (desligada)
├── screens/             # uma tela por arquivo
└── widgets/common.dart  # FAB, tiles, formatação compartilhada

test/                    # por módulo + audit_probe* (entradas extremas)
tool/                    # generate_icon.py, install_release.sh
.github/workflows/       # ci.yml e release.yml (build + Release a cada tag)
```

Duas observações que a árvore sozinha não dá: **`lib/` não tem subpastas
aninhadas** (no máximo um nível) — se uma camada precisa de duas subpastas, é
sinal de que ela quer se separar; e `models/models.dart` é o único arquivo
"agregador" de propósito, para os modelos ficarem juntos.

## Onde mexer para…

| Quero | Lugar |
| --- | --- |
| Tela nova / mudar uma tela | `lib/screens/` (um arquivo por tela) + registrar rota em quem navega |
| Mudar uma frase | `lib/l10n/app_strings.dart` **e os dois** idiomas — não compila só com um ([[Internacionalização]]) |
| Regra de categoria | dicionário de `guessByKeywords` em `services/categorizer.dart` |
| Ler o cupom de outro jeito | `services/receipt_parser.dart` ([[Parser-de-cupom]]) |
| Coluna/banco | `db/db.dart` + `models/models.dart` + `migrations` ([[Modelo-de-dados]]) |
| Comportamento de tela (estado) | `state/providers.dart` (Riverpod) |
| Bloqueio/PIN/biometria | `services/seguranca.dart` + `lock_screen`/`seguranca_screen` ([[Segurança-do-app]]) |
| Teste | `test/` no arquivo do módulo correspondente ([[Testes]]) |
| CI, tag, Release | `.github/workflows/` ([[CI-e-release]]) |

## Convenções de código

### As camadas

Tela **não** fala com o banco: ela observa providers (Riverpod) e delega a
`services/` e `db/`. Isso não é decoração — é o que permite trocar o
`LocalAuthBiometrico` por um falso nos testes e rodar o parser sem emulador
([[Arquitetura]]).

### Serviço puro quando dá

`receipt_parser.dart`, `categorizer.dart` e `seguranca.dart` **não importam
Flutter**, só Dart (e `cryptography`/`local_auth` no caso da segurança, atrás de
abstração). Regra prática: se a lógica não desenha nada, ela não deve depender
de widget — assim ela é testável com `flutter test` puro e rápido.

### Texto de UI nunca fixo na tela

Toda frase sai de `context.strings`; toda data/moeda passa por
`formatMoney`/`formatDate`. Um texto literal em português dentro de um widget é
um bug de i18n esperando acontecer ([[Internacionalização]]).

### Comentário = o porquê

O projeto comenta **decisões**, não o óbvio. Exemplos que vale imitar:

- por que o parser força `crédito` em compra parcelada;
- por que `LockGate` **lê** e não **escuta** o `segurancaProvider` no `resumed`;
- por que os actions subiram de major juntos (Node 20 saiu dos runners).

O comentário que explica uma restrição estranha vale mais que o nome perfeito do
identificador: é o que impede alguém "consertar" aquilo depois.

### `async` + `context`

Depois de um `await`, ou o `context` é checado (`if (!context.mounted) return;`)
ou as frases são lidas **antes** do `await`. É a regra que o lint cobre e que o
commit `fix: warnings corrigidos, mounted check adicionado` deixou explícito.

### Lints e análise

`analysis_options.yaml` inclui `package:flutter_lints/flutter.yaml` (com
`dangling_library_doc_comments: false` desligado de propósito) e exclui as pastas
de plataforma e `build/`. **`flutter analyze` precisa terminar sem nenhum
problema** — é a mesma porta que o CI trava ([[Testes]]). Para supor um lint em
uma linha, `// ignore:`; para o arquivo todo, `// ignore_for_file:` — prefira
resolver a regra.

### Formatação — uma ressalva honesta

O CI **não** verifica formatação, e o repositório **não** está 100% sob o
`dart format` (um `dart format --output=none --set-exit-if-changed .` reporta
dezenas de arquivos alterados). Por isso a convenção prática é:

- formate **só o arquivo que você está mexendo**;
- nunca mande um commit com reformatagem de arquivo intocado junto com mudança
  funcional — é assim que um review de 10 linhas vira um diff de 500.

## CHANGELOG e versão

- `CHANGELOG.md` no formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
  em português: seção `## [X.Y.Z] - AAAA-MM-DD` com subseções `### Adicionado`,
  `### Corrigido`, `### Alterado`, `### Removido`.
- Versão no `pubspec.yaml` no formato SemVer `X.Y.Z+N`: o **`+N` é o build
  number do Android e precisa aumentar a cada release publicada** (o Android
  exige que a versão nunca diminua para atualização por cima).
- A seção do CHANGELOG da versão **é** o que vira as notas da Release — o
  workflow a extrai com `awk` ([[CI-e-release]]). Sem a seção `## [X.Y.Z]`, o
  job falha antes do build.

## Commits

Prefixo Conventional Commits em português, como o histórico já usa:
`feat:` (funcionalidade), `fix:` (correção), `docs:`/`doc:` (documentação),
`ci:` (workflow), `chore:` (manutenção). Assunto no imperative e uma linha
curta; a mensagem explica **o que mudou**, o porquê fica no corpo ou no
comentário do código.

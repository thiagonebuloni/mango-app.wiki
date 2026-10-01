**Para quem é:** quem for publicar uma versão, mexer nos workflows ou entender
por que uma Release (não) apareceu no GitHub.

# CI e release

Toda a automação mora em `.github/workflows/` do repositório principal, em dois
arquivos:

| Workflow | Dispara em | O que faz |
| --- | --- | --- |
| `CI` (`ci.yml`) | push e pull request em `main`, manual | `flutter analyze` + `flutter test` |
| `Release` (`release.yml`) | **tag `v*`**, manual | valida, builda, assina, **publica a Release** |

Nenhum dos dois toca em servidor próprio: rodam nos runners do GitHub.

## CI

O CI repete exatamente o que o README pede antes de qualquer commit — e nada
mais, de propósito:

1. `actions/checkout@v7`
2. `subosito/flutter-action@v2` com **Flutter fixado em 3.47.5** (stable) e
   cache ligado — a versão é a mesma do README, então **subir o Flutter é
   decisão consciente**, não efeito colateral de um `stable` que mudou durante a
   madrugada;
3. `flutter pub get`
4. `flutter analyze` (deve terminar em `No issues found!`)
5. `flutter test`

**Não há Android SDK no CI.** Análise e testes rodam na Dart VM, então o job é
rápido e não baixa o toolchain do Android — o build só existe no workflow de
Release.

Permissão mínima: `contents: read`.

> **Por que `checkout@v7` e não a versão que "sempre usamos":** o Node 20 foi
> removido dos runners em 23/09/2026. Actions que ainda declaravam `node20`
> passaram a ser executadas **à força** no Node 24 — funciona, mas gera aviso a
> cada run e executa um runtime para o qual a action não foi testada. Por isso os
> três majors foram subidos juntos: `checkout@v7`, `setup-java@v6`,
> `upload-artifact@v7`.

## Release

O `permissions: contents: write` dá direito de criar a Release; o
`concurrency` impede duas execuções da mesma tag brigar entre si, e
`timeout-minutes: 45` evita um build travado consumindo minutos. Os passos, na
ordem:

### 1. Ambiente

`checkout@v7` → `setup-java@v6` (Temurin **17**, o `sourceCompatibility` do
projeto, com cache do Gradle) → Flutter fixado **na mesma versão do CI** →
`flutter pub get`, `flutter analyze`, `flutter test`.

A tag **não** dispara o CI de branches, então a Release repete a análise e os
testes: uma tag nunca publica código que não passaria no CI.

### 2. Validações antes do build

- **Tag × pubspec × CHANGELOG** (só em tag): a tag tem que ser `v` +
  `version:` do `pubspec.yaml` (sem o `+build`), e o CHANGELOG precisa ter a
  seção `## [versão]`. Falhar aqui é barato; publicar Release errada, não.
- **Ensaio sem tag**: só lê a versão do pubspec para nomear o artefato.
- **Secrets de assinatura**: confere os 4 Secrets e falha **cedo e com
  instrução**, em vez do erro do Gradle no meio do build.
- **Keystore**: decodifica o base64 para um arquivo com `umask 077` e monta o
  `android/key.properties` (mesma estrutura do arquivo local, que fica fora do
  Git) — o `build.gradle.kts` valida senha e alias antes de empacotar.
- Aceita as licenças do Android SDK (`flutter doctor --android-licenses`).

### 3. Build e validação do APK

`flutter build apk --release`, e então duas checagens que são a **promessa do
app verificada em cada release**:

- **Assinatura**: `apksigner verify --print-certs` e comparação do hash do
  certificado com o da chave própria do Mango (a chave de **debug** é pública —
  qualquer um consegue assinar com ela; aceitá-la aqui seria aceitar qualquer
  APK).
- **Permissões**: `aapt2 dump permissions` e falha se aparecer `INTERNET` ou
  `ACCESS_NETWORK_STATE` — o app é offline, e isso é conferido, não presumido.

Depois calcula o SHA-256 do APK (vai para as notas da Release).

### 4. Notas da Release

`awk` extrai do CHANGELOG **só a seção da versão**; em seguida entram os blocos
"Instalação" (baixar, permitir app desconhecido, atualização por cima) e
"Verificação" (SHA-256 e a identidade da assinatura).

### 5. Publicação

- Tag **não** encontrada → `gh release create` com o APK e as notas;
- Tag já existe (re-execução) → `gh release upload --clobber` +
  `gh release edit` — o job é **idempotente**, pode ser re-executado sem medo;
- Versão com hífen (`1.3.0-beta.1`) → `--prerelease`; caso contrário
  `--latest`.

Em **toda** execução (tag ou ensaio) o APK é guardado como artefato
(`upload-artifact@v7`, `if-no-files-found: error`).

## Como publicar uma versão

```bash
# 1. pubspec.yaml: version: X.Y.Z+<build>
# 2. CHANGELOG.md: seção "## [X.Y.Z]" com as mudanças
git commit -am "release: vX.Y.Z"
git push
git tag vX.Y.Z
git push origin vX.Y.Z
gh run watch          # acompanha o job da Release
```

Os três primeiros passos **precisam** estar no mesmo commit antes da tag: a tag
aponta para o commit, e o workflow lê `pubspec.yaml` e `CHANGELOG.md` **dele**.
O conteúdo do CHANGELOG é discutido em [[Estrutura-e-convenções]].

## Ensaio sem publicar

`workflow_dispatch` no workflow Release: roda tudo (validações, build,
assinatura, permissões) e entrega o APK como **artefato**, sem criar Release.
É o caminho para testar mudanças nos workflows sem tag.

## Diagnóstico

| Sintoma | Causa provável |
| --- | --- |
| "Publiquei a tag e não apareceu Release" | `gh run list --workflow=Release` — ou a tag não começa com `v`, ou a versão do pubspec difere da tag, ou o job falhou nas validações |
| Falha em "Confere tag × pubspec × CHANGELOG" | o `pubspec.yaml` ou o `CHANGELOG.md` do commit da tag não batem com a tag |
| Falha nos Secrets | um dos 4 ausente/errado em *Settings → Secrets and variables → Actions* |
| Aviso de Node 20 em actions | uma action com major antigo; suba o major (ver nota acima) |
| Release existe mas sem APK | o upload usa `if-no-files-found: error`; veja o step "Cria a Release" no log |

## Segredos

Os 4, em *Settings → Secrets and variables → Actions* (descrevidos no README,
seção "Segredos do GitHub Actions"):

| Secret | Papel |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | o `.jks` em base64 (o arquivo local nunca entra no Git) |
| `ANDROID_KEYSTORE_PASSWORD` | senha do keystore |
| `ANDROID_KEY_ALIAS` | alias da chave |
| `ANDROID_KEY_PASSWORD` | senha da chave |

## Manutenção

- **Majors das actions**: manter no major com Node 24 (checkout v7,
  setup-java v6, upload-artifact v7); ao lançarem majors com Node novo, subir
  tudo junto.
- **`ubuntu-latest`**: quando o runner mudar de distribuição (migrações
  anunciadas pelo GitHub), vale re-executar o ensaio (`workflow_dispatch`)
  antes da próxima tag — o build Android é o que costuma quebrar primeiro.
- **Flutter fixado**: as duas actions usam a mesma versão; mudar é alterar nos
  dois arquivos e no README de uma vez só.



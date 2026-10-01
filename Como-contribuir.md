**Para quem é:** quem vai fazer a primeira contribuição — issue, correção,
tradução ou documentação.

# Como contribuir

O Mango é um app **local e offline** (MIT, sem servidor, sem analytics). Toda
contribuição é de uma pessoa para outra, e o combinado abaixo é o que faz o
projeto continuar pequeno e sólido.

## Ambiente

```bash
# Flutter ≥ 3.47 (testado com 3.47.5 / Dart 3.13) + Android SDK
flutter pub get
flutter analyze      # deve terminar com "No issues found!"
flutter test         # 210 testes — rodam na VM, sem emulador
flutter run          # no aparelho/emulador conectado
```

## Fluxo

1. Fork e branch a partir da `main` (`fix/...`, `feat/...`, `docs/...`).
2. Faça a mudança — com teste primeiro quando for correção ou caso novo.
3. `flutter analyze` limpo + `flutter test` verde **locais**; o CI repete os
   dois no PR ([[CI-e-release]]).
4. Commit com prefixo Conventional Commits em português
   (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`) — ver
   [[Estrutura-e-convenções]].
5. Se a mudança é **visível ao usuário** (comportamento, frase nova, correção
   de erro), acrescente a linha no `CHANGELOG.md` na seção da próxima versão.
6. Abra o PR descrevendo o *porquê*, não só o *o quê*.

## Checklist antes de abrir o PR

- [ ] `flutter analyze` sem nenhum problema (a barra do CI é essa);
- [ ] bug reproduzido por um teste que **falhava antes** da correção;
- [ ] texto de tela vem de `context.strings` — nenhum literal em português/inglês
      dentro de widget ([[Internacionalização]]);
- [ ] **nenhuma permissão nova** e nenhuma chamada de rede — o APK de release é
      sem `INTERNET`, e o workflow de Release falha se isso mudar
      ([[Decisões-de-arquitetura]]);
- [ ] banco: se mexeu em schema, migração **e** teste de ida e volta
      ([[Modelo-de-dados]]);
- [ ] não reformatou arquivo que você não tocou na mudança (o repo não está
      100% no `dart format`);
- [ ] comentário no código para o que não é óbvio — o *porquê* vale mais que o
      comentário do *o quê*.

## O que ajuda muito (por ordem de custo/benefício)

1. **Um caso de cupom que falhou:** descreva o que o app preencheu errado e o
   que o cupom diz. Um cupom novo é uma **string** em `test/parser_test.dart` —
   com o teste em mãos, a correção costuma ser uma linha de lista de palavras
   ([[Parser-de-cupom]]).
2. **Um teste faltando:** a suíte tem 210, mas cobre mais o caminho feliz que o
   estranho. Casos extremos têm casa própria: `audit_probe_test.dart`
   ([[Testes]]).
3. **Uma frase de tradução** que ficou igual no outro idioma (o compilador
   cobra a existência, não a qualidade).
4. **Documentação:** esta wiki é nova; correção de página é bem-vinda
   (repositório `mango-app.wiki`, mesmo fluxo de PR).

## Reportando um bug

Abra uma [issue](https://github.com/thiagonebuloni/mango-app/issues) com:

- **versão** do app (menu → *Diagnóstico*) e aparelho/Android;
- **passos** para reproduzir e o resultado esperado × obtido;
- se o app **fechou**, o log: *Diagnóstico → Compartilhar* (`falhas.jsonl`) —
  ele só sai do aparelho quando você compartilha
  ([[Backup-e-privacidade]]).

**Não envie foto de cupom nem print com dados reais** — cupom tem CNPJ, hora e
valor de compra. Descreva o campo errado ("total veio como R$ 999,99") que isso
já basta. Bug de privacidade tem prioridade sobre tudo.

## O que é conversa antes de código

Mudanças que **reabrem uma decisão** de [[Decisões-de-arquitetura]] — permissão
nova, rede, cifragem do banco, dependência pesada — merecem issue antes de PR.
Não por burocracia: porque essas decisões têm consequências documentadas, e a
discussão é mais barata ali do que no review.

## Licença

Contribuição sob **MIT** (o mesmo `LICENSE` do repositório): seu código entra
sob essa licença, sem CLA e sem burocracia.

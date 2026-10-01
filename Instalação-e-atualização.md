**Para quem é:** quem vai colocar o Mango no aparelho. Nada aqui é necessário
para quem só quer entender o que o app faz — nesse caso, comece por
[[Guia-de-uso]].

# Instalação e atualização

## De onde vem o app

A distribuição oficial é pelas
[**Releases**](https://github.com/thiagonebuloni/mango-app/releases) deste
repositório. Cada versão publica um `mango-<versão>.apk` junto das notas
(seção correspondente do CHANGELOG) e do **SHA-256** do arquivo.

Cada Release é montada automaticamente a partir de uma tag `v*` e o APK é
assinado com a **chave própria do projeto** — nunca com a chave de debug, que é
pública e permitiria a qualquer pessoa publicar uma "atualização" para o app.

> O APK é grande porque o modelo de OCR do ML Kit vem **embutido** nele. É esse
> sacrifício de tamanho que permite ler o cupom **offline**, sem enviar a foto
> para nenhum serviço.

## Instalando pela primeira vez

1. Abra a Release mais recente e baixe o `mango-<versão>.apk` (dá para baixar
   direto no celular, sem passar pelo computador).
2. Toque no arquivo baixado.
3. O Android vai pedir para permitir **"instalar apps desconhecidos"** para o
   app que abriu o arquivo (Arquivos, Chrome, o gerenciador…). Permita.
4. Confirme a instalação e abra o Mango.

Opcional, mas recomendado: confira a integridade do arquivo antes de instalar.
O valor tem que bater com o SHA-256 que está na descrição da Release:

```bash
sha256sum mango-<versão>.apk
```

Na primeira abertura o app pede para criar o **perfil** (nome, avatar e cor de
fundo) — veja [[Guia-de-uso]].

## Atualizando uma instalação existente

Basta baixar o APK da versão nova e tocar nele: é uma atualização **por cima**,
e os dados (lançamentos, perfil, fotos dos cupons) **não são tocados**. É o
mesmo comportamento de qualquer app da loja.

Duas condições para isso funcionar:

- o APK novo tem que ser assinado com a **mesma chave** do instalado;
- o `versionCode` (o número depois do `+` no `pubspec.yaml`) tem que ser maior
  — o Android recusa instalar "a mesma versão".

> **Guarde o CSV antes de versões grandes.** Se o app tiver de ser desinstalado
> algum dia, é o CSV que traz tudo de volta — veja [[Backup-e-privacidade]].

## "signatures do not match" ao instalar

```
INSTALL_FAILED_UPDATE_INCOMPATIBLE: Existing package br.com.mango.mango
signatures do not match newer version; ignoring!
```

O app já instalado no aparelho foi assinado com **outra chave**. Isso acontece
normalmente com quem instalou um release **antigo**, de antes da assinatura
própria: aqueles APKs saíam com a chave de debug (`CN=Android Debug`).

O Android **não permite trocar a chave de um app instalado** e nenhuma
`flag` do `adb install` contorna isso (`-r`, `-d` e
`--bypass-low-target-sdk-block` não ajudam). A saída é desinstalar e instalar de
novo — **exporte o CSV antes**, porque desinstalar apaga o banco:

1. No app: menu → *Exportar em CSV* (veja [[Backup-e-privacidade]]).
2. Desinstale o Mango.
3. Instale o APK novo (passos acima).
4. Na primeira abertura, escolha *Restaurar backup* e selecione o CSV.

Daí em diante, toda atualização precisa do mesmo keystore do projeto: outra
chave obriga a desinstalar de novo.

## Instalando por linha de comando (adb)

Só interessa a quem instala via USB. O ponto de atenção é **em qual usuário do
Android** o app cai:

`adb install` (e também o `flutter run`) instala para o usuário **ativo no
momento**. Se o aparelho estiver no *Segundo espaço* (Xiaomi/MIUI — geralmente o
usuário 10) ou no *espaço privado* do Android 15+ (usuário 11), o app vai **só**
para lá: fica invisível no espaço principal e uma instalação posterior falha com
`INSTALL_FAILED_UPDATE_INCOMPATIBLE`.

Para não depender do que está na tela, fixe o usuário principal:

```bash
tool/install_release.sh            # instala em --user 0 e confere onde caiu

# ou na mão (o `pm install` é o caminho garantido):
adb push build/app/outputs/flutter-apk/app-release.apk /data/local/tmp/
adb shell pm install --user 0 -r /data/local/tmp/mango-release.apk
adb shell pm list packages --user 0  | grep mango   # deve aparecer
adb shell pm list packages --user 10 | grep mango   # não deve aparecer nada
```

O script avisa se o aparelho está em outro usuário e mostra o comando para
limpar uma cópia que tenha ido para o Segundo espaço
(`adb shell pm uninstall --user 10 br.com.mango.mango`), sem tocar na do espaço
principal.

## Desinstalando

Desinstalar apaga **tudo** o que está na área privada do app: lançamentos,
perfil e as fotos dos cupons. Não existe cópia em servidor para restaurar.

Se quiser manter o histórico: exporte o CSV **antes**
([[Backup-e-privacidade]]).

## Outras plataformas

- **Android:** é o canal oficial, com APK assinado nas Releases.
- **iOS:** não há pacote publicado (IPA/TestFlight). O código pode ser compilado
  localmente com Xcode, mas o bloqueio por biometria no iOS **ainda não foi
  testado**.

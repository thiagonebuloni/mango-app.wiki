**Para quem é:** quem travou com um erro — no aparelho ou no build. Cada
sintoma com o que fazer; o passo a passo completo de build está no README,
seção *Solução de problemas*.

# Solução de problemas

## No app

### "Esqueci o PIN"

O Mango é local: **não existe conta, nem servidor, nem recuperação por e-mail**.
Errar também tem custo (5 tentativas livres e a espera dobra a cada erro novo,
até 30 min — [[Segurança-do-app]]). Caminhos:

- **Biometria ligada:** desbloqueie pela digital/rosto e troque o PIN em
  *menu → Segurança → Alterar PIN*.
- **Sem biometria:** a saída é desinstalar o app (apaga o banco **e** as fotos
  dos cupons). Se você tem um **CSV exportado**, reinstale, crie o perfil e
  use *menu → Importar em CSV* — ou *Restaurar backup* no primeiro acesso.
- Não há como mexer no banco por fora sem aparelho destravado **e** root: a
  tabela `seguranca` é justamente o que a área privada protege.

Detalhes em [[Backup-e-privacidade]].

### O OCR leu o cupom errado

Não é falha do app — é o preço de ler texto com heurística, e **conferir é parte
do fluxo**: o formulário abre pré-preenchido justamente para você ajustar antes
de salvar. Confira sempre **valor**, **data** e **estabelecimento** (o maior
valor monetário é o fallback do parser: em cupom com desconto grande, ele pode
não ser o total pago). A memória de categoria aprende com a sua correção:
categorize uma vez e ele repete. Detalhes de cada regra e de como corrigir um
caso de vez em [[Parser-de-cupom]].

### A importação do CSV não trouxe tudo

- **Linhas ignoradas:** o importa-lançamentos é linha a linha; o que não parseia
  (formato inválido, valor/data impossíveis) é **ignorado com contagem**, não
  derruba o arquivo. Um número alto de ignoradas quase sempre significa "outro
  arquivo" (exportado de outro app, editado à mão com separador diferente).
- **Arquivo muito grande:** o limite é **16 MB** e **200.000 linhas** —
  exporte pelo próprio Mango (o arquivo dele é texto e compacto) ou divida.
- **Só o que veio do Mango é reconhecido:** o backup carrega a marca
  `# MANGO_BACKUP v2` e o cabeçalho `tipo;valor;data_hora;...`; linhas `#` são
  comentários (o aviso no topo do CSV é uma delas — é ignorado no import, de
  propósito).
- **Perfil:** o nome/avatar/cor vêm da linha `# PERFIL`; **a foto do avatar não
  viaja no CSV** (é caminho local) — recoloque na edição do perfil.

### O app fechou sozinho / uma tela ficou estranha

Abra **menu → Diagnóstico**: o app mantém um log local de falhas
(`falhas.jsonl`), com **Listar / Compartilhar / Limpar**. O arquivo é texto puro
e fica no aparelho — só sai do aparelho quando *você* toca em Compartilhar
([[Backup-e-privacidade]]). Ao reportar, envie: a versão do app (o Diagnóstico
mostra), o aparelho/Android, o que você fazia no momento e esse log.

## No build / desenvolvimento

### "Falha ao ler o cupom ... getClass() ... on a null object reference"

**Só em release** (debug funciona). É o R8 removendo o construtor dos
registradores do ML Kit, instanciados por reflexão. Correção já aplicada em
`android/app/proguard-rules.pro`:

```proguard
-keep class * implements com.google.firebase.components.ComponentRegistrar { *; }
-keep class com.google.mlkit.** { *; }
```

Se você gerou APKs `--split-per-abi` **antes** da correção, apague-os: o build
normal reescreve só `app-release.apk`, e os splits antigos quebrados ficam no
disco.

### "Get Key failed: Given final block not properly padded"

A chave existe, mas não abre com a senha dada. Quase sempre o `keyPassword` de
`android/key.properties` difere do `storePassword`: o keystore é **PKCS12**
(padrão desde Java 9, mesmo com extensão `.jks`) e PKCS12 guarda **uma única
senha** — iguale as duas. Se o próprio `keytool -list` falhar, o problema é o
`storePassword`: não há como recuperá-lo, gere keystore novo (e lembre: APK com
outra assinatura **não** atualiza o instalado).

### "INSTALL_FAILED_UPDATE_INCOMPATIBLE ... signatures do not match"

O app instalado foi assinado com **outra chave** (em geral a chave de debug
pública, de antes da assinatura própria). O Android não troca a chave de um app
instalado e nenhuma flag do `adb install` contorna. Migração única:

```bash
# 1. exporte antes: menu → Exportar em CSV
adb uninstall br.com.mango.mango
tool/install_release.sh
```

Depois, **toda** release precisa do mesmo keystore. E cuidado com o
*Segundo espaço* do aparelho (problema de "instalar e não achar o app") — o
README tem a seção *Instalando no aparelho*.

### CI ou Release não rodou

Ver [[CI-e-release]] — diagnóstico por sintoma, incluindo "publiquei a tag e não
apareceu Release" (quase sempre: tag fora do padrão `v*` ou versão do pubspec
divergente).

### Teste falha só em uma certa data

Caso já vivido: teste do seletor de data fixo no dia 15 quebra do dia 1 ao 14.
A regra é derivar a expectativa de `DateTime.now()` — ver a seção *Armadilha* de
[[Testes]].

## Limites conhecidos (não são bugs)

- **Biometria no iOS não foi testada** (issue [#1 — Buildar e testar
  iOS](https://github.com/thiagonebuloni/mango-app/issues/1)); o Android é o
  alvo suportado.
- **Adiantar o relógio do aparelho encurta a espera da trava** por tentativas —
  a contagem é no banco, mas o relógio é o do sistema.
- **O CSV de backup não leva a foto do avatar nem as fotos dos cupoms** — o
  backup oficial é de lançamentos e perfil.

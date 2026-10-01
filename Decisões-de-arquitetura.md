**Para quem é:** quem vai mexer num ponto sensível e precisa saber **por que**
o código é assim — e quem discorda de uma decisão, que ela está aqui justamente
para ser discutida.

# Decisões de arquitetura

Formato: **contexto → escolha → consequência**. Não é um histórico datado de
ADRs, é o estado atual das decisões que sustentam o projeto; ao reverter uma
delas, atualize a página no mesmo commit.

## 1. Offline por design

**Contexto:** app de finanças pessoais; dados sensíveis; "custo R$ 0" é também
custo de infraestrutura.

**Escolha:** nenhuma rede. O OCR é do ML Kit **on-device**, não há servidor,
conta nem telemetria, e o `INTERNET`/`ACCESS_NETWORK_STATE` que o ML Kit
arrasta são **removidos** do manifesto mesclado — o APK de release sai sem
permissão de rede.

**Consequência:** a privacidade é **verificável** (o workflow de Release falha se
aparecer permissão de rede — [[CI-e-release]]); "nenhum dado coletado" no Play
Console é fato, não promessa. E é uma restrição real: **nenhuma feature que
precise de rede** pode entrar sem reabrir esta decisão — nuvem, sincronização,
IA em servidor ficam de fora.

## 2. Backup em CSV texto, não cópia do banco

**Contexto:** backup que sobreviva a mudanças de schema e seja auditável.

**Escolha:** exportar **texto** com separador `;` (abre no Excel/LibreOffice),
marca `# MANGO_BACKUP v2`, linhas `#` como comentários, data em ISO-8601 e valor
em centavos. Nenhum arquivo `.db` viaja.

**Consequência:** o backup sobrevive a qualquer refatoração de tabela (o import
é linha a linha e ignora o que não reconhece), qualquer pessoa lê o arquivo, e
ferramenta externa nenhuma é necessária. O preço: o import **não** é transacional
por escolha — linhas ruins viram contagem de ignoradas, não falha — e binários
(foto do avatar, foto do cupom) ficam de fora. Detalhes em
[[Backup-e-privacidade]].

## 3. Dinheiro em centavos inteiros

**Contexto:** soma de valores monetários com `double` acumula erro de ponto
flutuante.

**Escolha:** tudo é `int` de **centavos** — no banco, no parser, nos cálculos. A
conversão para "R$ 1.234,56" acontece **só na apresentação**
(`formatMoney`, `l10n_format.dart`).

**Consequência:** somas exatas e comparações simples; o risco migra para a
borda — quem lê/escreve texto precisa converter certo. Por isso
`moneyToCentavos` existe com trava de teto em vez de lançar exceção
([[Parser-de-cupom]]).

## 4. Chave estável no banco, tradução só na UI

**Contexto:** categorias e formas de pagamento são exibidas ao usuário, mas
consultadas em SQL e exportadas no CSV.

**Escolha:** no banco e no CSV vai o `name` do enum (`mercado`, `credito`) —
texto estável em ASCII; a tela mostra o rótulo traduzido via
`categoriaLabel(name)`/`pagamentoLabel(name)`.

**Consequência:** renomear uma frase **nunca** migra dados; adicionar idioma não
tocao CSV; agregações em SQL continuam possíveis. O custo: um nome de enum não
se renomea depois que existe — é dado, não código.

## 5. i18n como contrato compilado (não `.arb`/codegen)

**Contexto:** dois idiomas, zero vontade de descobrir frase faltando no
momento em que o usuário troca o idioma.

**Escolha:** `abstract class AppStrings` + `part`s com as traduções; as telas
leem `context.strings`. Nenhum gerador de código.

**Consequência:** **o compilador cobra a paridade** — frase só em português não
compila. Sem passo de build extra e sem artefato gerado no meio do código. O
custo: adicionar idioma é implementar a classe inteira à mão (o que é trabalho
único e barato — ver [[Internacionalização]]).

## 6. Estado com Riverpod; tela não fala com o banco

**Contexto:** telas com dados assíncronos, provedores de perfil, gastos,
segurança, bloqueio...

**Escolha:** `state/providers.dart` no meio: a tela observa providers e delega a
`services/` e `db/`. Injeção por provider é o mecanismo de teste — o autenticador
biométrico, o relógio e o locale têm provedores/fake trocáveis.

**Consequência:** testar comportamento **sem** montar tela nem plugin
([[Testes]]); um serviço novo entra atrás de um provider. O custo: um nível a
menos de "ler a tela e ver de onde vem" — o mapa de camadas está em
[[Arquitetura]].

## 7. `sqflite` direto, sem ORM

**Contexto:** 4 tabelas (`expenses`, `merchants`, `profile`, `seguranca`) e
consultas de agregação (totais por período).

**Escolha:** SQL escrito à mão sobre `sqflite`, com migrações incrementais por
número de versão. Nada de drift/isar.

**Consequência:** as agregações são consultas SQL simples e rápidas, e o custo
de uma migração é visível. O preço: nenhum gerador te ajuda — é por isso que a
regra do projeto é **toda migração vir acompanhada do teste de ida e volta**
([[Modelo-de-dados]]).

## 8. Cupom por heurística local, IA só como extensão desligada

**Contexto:** o OCR entrega texto ruidoso; extrair total/data/nome exige
interpretação.

**Escolha:** parser de regras **puro Dart** (marcadores de total, pontuação de
data, contexto de parcela), testado com strings; ML Kit só faz OCR. O
`ai_fallback` existe como ponto de extensão **desligado**.

**Consequência:** funciona sem rede, é testável em milissegundos e cada caso
errado vira teste reproduzível. O preço: heurística erra em layouts fora do
padrão — e a resposta é conferência no formulário, não mais heurística
([[Parser-de-cupom]]).

## 9. Tranca no app em vez de cifrar o banco

**Contexto:** querer proteger o app aberto (celular na mão de outra pessoa).

**Escolha:** PIN com hash PBKDF2-HMAC-SHA256 + sal, trava progressiva
persistida, biometria delegada ao sistema com reserva no PIN, e o conteúdo
**desmontado** atrás da tela de bloqueio (nada na prévia de apps recentes). O
banco em si não é cifrado.

**Consequência:** a proteção é contra o cenário real (aparelho destravado, app
não aberto), com custo zero de performance e sem misturar criptografia de disco
no meio do SQL. O preço, assumido e documentado: quem tem root tem o banco —
que é exatamente o mesmo que quem tem root tem de qualquer app sem cifrar;
e o backup CSV **não** carrega a tranca, de propósito
([[Segurança-do-app]], [[Backup-e-privacidade]]).

## 10. Serviço em Dart puro quando dá

**Contexto:** testes rápidos e sem emulador.

**Escolha:** `receipt_parser`, `categorizer` e a lógica de `seguranca` não
importam Flutter; o que precisa de plugin (`local_auth`, arquivo) fica atrás de
abstração injetável (`AutenticadorBiometrico`, `dir:` de teste).

**Consequência:** a suíte roda na Dart VM em segundos, e o CI não precisa de
Android SDK ([[Testes]]). A regra prática: se não desenha, não depende de
widget.

## 11. Flutter fixado; CI mínimo

**Contexto:** build reproduzível sem manutenção constante.

**Escolha:** Flutter **3.47.5** fixado no CI, na Release e no README; CI só
`analyze` + `test`; Release faz o build. Subir versão é commit consciente, nos
dois workflows e no README de uma vez.

**Consequência:** um `stable` que mude durante a noite não muda o projeto. O
preço: atualização é trabalho manual e frequente o bastante para valer a pena
agendar (a troca de majors das actions, com a saída do Node 20, foi o mesmo
padrão — [[CI-e-release]]).

## 12. Idioma segue o aparelho

**Contexto:** dois idiomas, público inicial brasileiro.

**Escolha:** sem seletor de idioma no app: `en_*` → en-US, o resto → pt-BR,
reavaliado quando o sistema muda com o app aberto.

**Consequência:** zero configuração para o usuário e uma única fonte de
verdade. O preço: quem quer o app em outro idioma que o do aparelho não tem
saída — uma preferência por app só entra se o número de idiomas crescer
([[Internacionalização]]).


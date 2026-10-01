**Para quem é:** quem quer entender onde os dados moram, como fazer (e
restaurar) um backup e o que exatamente sai ou não sai do aparelho.

# Backup e privacidade

O resumo em uma linha: **nada sai do aparelho sozinho**. Não há servidor, conta,
login, analytics, anúncio nem envio automático de falhas — e o APK de release
**não tem permissão de internet**.

## Onde cada dado mora

Tudo vive dentro da área privada do app (o *sandbox* do Android). O banco é o
`mango.db` (SQLite).

| Dado | Onde fica |
| --- | --- |
| Lançamentos (valor, data/hora, categoria, forma, descrição, estabelecimento) | `mango.db` |
| Texto bruto lido do cupom (OCR) | `mango.db`, coluna `raw` |
| Fotos dos cupons | Área privada do app (documentos) |
| Perfil (nome, emoticon, foto do avatar, cores, tema) | `mango.db` |
| Registro de falhas do app | `falhas.jsonl`, na área privada |
| Bloqueio (hash do PIN, sal, preferência de biometria, trava por tentativas) | `mango.db`, tabela `seguranca` |

O banco em si **não é criptografado** — quem protege os dados em repouso é o
sandbox do Android e, se você ligar, a tela de bloqueio do app
([[Guia-de-uso]]).

## O CSV é o backup oficial

**menu → *Exportar em CSV*** gera um arquivo
`mango_backup_DDMMAAAAHHMMSS.csv` e abre a folha de compartilhamento do sistema
— você escolhe o destino (arquivos, e-mail, mensageiro, nuvem).

**O que entra:** o perfil (nome, avatar, cor, tema) e os lançamentos, em uma
linha por lançamento, com as colunas
`tipo;valor;data_hora;categoria;forma;descricao;estabelecimento;origem`.

**O que NÃO entra:**

- a foto do avatar e o caminho da foto do cupom;
- o texto bruto do OCR (coluna `raw`) — que é justamente o que pode conter um
  CPF impresso na nota;
- o bloqueio do app (tabela `seguranca`);
- o registro de falhas (`falhas.jsonl`).

### Como restaurar

Três caminhos, dependendo do momento:

| Situação | Caminho |
| --- | --- |
| App já em uso | **menu → *Importar em CSV*** — os lançamentos são **somados**, sem apagar nada; duplicatas são ignoradas |
| Aparelho novo / primeira abertura | ***Restaurar backup*** na tela de escolha inicial, ou *Criar perfil novo* e importar depois |
| Backup completo com perfil | O CSV traz nome, avatar, cor e tema junto — a tela de restauração mostra o que vai voltar antes de confirmar |

Se o arquivo tiver lançamentos mas **não** tiver os dados de perfil, o app avisa
e deixa você importar mesmo assim, completando o cadastro em seguida.

## Por que o CSV não tem senha

É uma **decisão consciente**, não um esquecimento:

- o app não tem servidor nem recuperação de senha — uma senha esquecida
  significaria **backup perdido para sempre**;
- um arquivo cifrado deixaria de abrir no Excel/LibreOffice, que é metade da
  utilidade de um CSV.

O app avisa **antes** de exportar, e o mesmo aviso vai gravado no topo do
arquivo (uma linha `# AVISO;`) para quem o abrir depois. Como ele fica sob seu
controle, a proteção dele é sua: **guarde em local seguro**, porque contém todo
o seu histórico.

## Backup automático do Android: desligado de propósito

Os dados do app são **excluídos** do backup automático na conta Google
(*cloud backup*). O motivo é a coluna `raw`: o texto do cupom pode conter CPF
impresso na nota, e mandá-lo para a nuvem de terceiros contradiria a promessa de
app offline.

A **transferência direta entre aparelhos** (cabo / configuração inicial)
continua funcionando, porque não passa pela conta Google.

## O bloqueio do PIN não vai no CSV

A tabela `seguranca` (hash do PIN + preferência de biometria) fica **só neste
aparelho**. Restaurado em outro aparelho, o app abre **sem tranca** — o CSV não
carrega a configuração de bloqueio, de propósito.

## "Esqueci o PIN do app"

Não existe conta, e-mail nem servidor: **não há como recuperar o PIN**. Errar
também tem custo — 5 tentativas livres e, depois disso, espera de 30 s dobrando
a cada erro (até 30 min), que **não** se perde ao fechar o app. Os caminhos
possíveis:

- **Com biometria ligada:** entre pela digital/rosto e troque o PIN em
  *menu → Segurança → Alterar PIN*.
- **Sem biometria:** a saída é **desinstalar**, o que apaga o banco e as fotos
  dos cupons. Com um **CSV exportado**, instale de novo, crie o perfil e use
  *menu → Importar em CSV* (ou *Restaurar backup* no primeiro acesso).
- O `mango.db` fica na área privada do app: sem um aparelho destravado (e root)
  não há como editar a tabela `seguranca` por fora — que é exatamente a ideia.

Por isso o CSV continua sendo o backup oficial: **ele não é afetado pelo
bloqueio**.

## Exclusão dos dados

- **Desinstalar** o app apaga tudo o que está na área privada dele.
- **Excluir um lançamento** dentro do app remove junto a foto do cupom
  correspondente.
- **Desligar o bloqueio** (menu → *Segurança*, exige o PIN atual) apaga a linha
  da tabela `seguranca`.

Não existe cópia em servidor para pedir exclusão — porque não existe servidor.

## Política de privacidade (documento canônico)

O texto oficial é o
[**PRIVACIDADE.md**](https://github.com/thiagonebuloni/mango-app/blob/main/PRIVACIDADE.md)
do repositório: ele detalha os dados registrados, o que o app **não** coleta,
permissões, backup, exclusão, crianças e alterações. Mudanças relevantes são
registradas no
[CHANGELOG](https://github.com/thiagonebuloni/mango-app/blob/main/CHANGELOG.md).

Dúvidas sobre privacidade: abra uma
[issue](https://github.com/thiagonebuloni/mango-app/issues) ou escreva para
<thiago.nebuloni@gmail.com>.

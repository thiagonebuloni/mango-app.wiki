**Para quem é:** quem for mexer no bloqueio do app, no PIN ou na biometria — e
quem quiser saber exatamente o que essa proteção cobre e o que **não** cobre.

# Segurança do app

O bloqueio é uma **tranca de entrada**, não criptografia. Ele impede que alguém
que pegou o aparelho destravado abra o app; ele **não** cifra o banco. Quem
protege os dados em repouso é o sandbox do Android (veja [[Backup-e-privacidade]]
para o que isso significa em caso de aparelho destravado ou com root).

## PIN

`lib/services/seguranca.dart`, sem dependência de tela:

- **4 a 6 dígitos** (`kPinMinimo`, `kPinMaximo`); `pinValido` é a única regra de
  formato, usada tanto na criação quanto na verificação.
- O PIN em claro **nunca** é gravado. O que vai para o banco é o **hash
  PBKDF2-HMAC-SHA256** com **sal aleatório de 16 bytes** (`Random.secure`) e
  `kPinIteracoesPadrao` iterações. Hash, sal e iterações ficam em colunas
  separadas — guardar a contagem junto de cada hash permite **subir o custo no
  futuro sem invalidar os PINs já gravados**.
- `criarConfigPin` monta a configuração; `rehashearPin` troca o PIN preservando a
  preferência de biometria; `verificarPin` compara em **tempo constante**
  (`_iguaisTempoConstante`, XOR acumulado), para o tempo de resposta não revelar
  quantos bytes já batem. O **tamanho** é conferido antes disso de propósito: ele
  já é informação pública (a tela de bloqueio mostra os slots).

### O que o PIN protege — e o que não

Um PIN de 4 a 6 dígitos tem pouca entropia: contra um atacante com o banco em
mãos e tempo de GPU, as 100.000 iterações do PBKDF2 atrasam, não impedem. A
defesa principal continua sendo o sandbox do Android; o PIN existe para o caso
realista de "alguém pegou meu celular desbloqueado" — e, para isso, o que
importa é a tela não abrir.

## Trava por tentativas

A espera é **progressiva e persistida** (`kTentativasLivres = 5`,
`kTravaBase = 30 s`, `kTravaMaxima = 30 min`):

- As 5 primeiras tentativas erradas são livres.
- Da 5ª em diante a espera **dobra** a cada erro: 30 s, 1 min, 2 min, 4 min… até
  o teto de 30 min (`duracaoTrava`).
- `registrarFalhaDePin(atual, agora)` conta a falha e agenda o fim da espera; a
  contagem vai para o banco (tabela `seguranca`), então **fechar ou reiniciar o
  app não zera nada**.
- Nada zera a espera, exceto um **desbloqueio bem-sucedido** (ou criar/trocar o
  PIN) — senão bastaria esperar passar para voltar às 5 tentativas livres.

`duracaoTrava` tem uma guarda de sanidade: passadas 20 dobradas, devolve o teto
sem calcular `1 << passos` (que só serviria para estourar a conta).

> **Limite conhecido:** a espera é calculada a partir de `DateTime.now()`
> (`relogioProvider`). **Adiantar o relógio do aparelho encurta a espera.** É por
> isso que a contagem mora no banco e não em memória, mas ela não é à prova de
> quem controla o relógio do sistema.

## Biometria

`AutenticadorBiometrico` é a abstração; `LocalAuthBiometrico` é a implementação
real com `local_auth`:

- **`disponivel()`** usa `getAvailableBiometrics()` — diferente de
  `canCheckBiometrics`, que só diz se há **hardware**. Este lista o que o usuário
  realmente cadastrou, então o app só oferece biometria quando ela existe.
- **`autenticar(motivo)`** usa `biometricOnly: true`: o fallback é o **PIN do
  Mango**, não o PIN/padrão do sistema. Assim existe **um único caminho de
  desbloqueio**, com todas as regras (trava por tentativas incluída) no app.
- `persistAcrossBackgrounding: true` evita falhar quando o app vai para o fundo
  com o diálogo aberto (uma ligação, por exemplo).
- Toda exceção vira `false`: falta de hardware ou serviço **nunca** derruba o
  fluxo.

Nenhum dado biométrico passa pelo app: ele recebe apenas "deu certo" ou "não deu
certo" do sistema.

## Os portões e a UI

- **`LockGate`** (`lib/main.dart`) observa o ciclo de vida e, com PIN ativo,
  mantém o conteúdo **desmontado** atrás da `LockScreen`. Deliberadamente lê
  (e não escuta) o `segurancaProvider` no `resumed`: o evento pode chegar antes
  de a configuração terminar de carregar.
- **`bloqueioProvider`** nasce **travado** (`build() => true`): toda abertura com
  bloqueio ativo passa por aqui. A **janela de corrida** (3 s por padrão,
  injetável no teste) ignora o `resumed` que algumas OEMs entregam por conta do
  sucesso da biometria — sem ela, quem acabou de destravar seria travado na cara.
- **`lock_screen.dart`** desenha o teclado do próprio app (não usa o teclado do
  sistema) e o botão de biometria, que fica **sem toque durante a espera**.
- **`seguranca_screen.dart`** cria, altera e desativa o bloqueio. **Alterar e
  desativar exigem o PIN atual**; desativar apaga a linha da tabela `seguranca`.

## O que fica fora do backup

A tabela `seguranca` **não** entra no CSV nem no backup do sistema. Restaurado em
outro aparelho, o app abre **sem tranca** — decisão consciente: o bloqueio é do
aparelho, não do arquivo. O efeito colateral prático (esqueci o PIN) está em
[[Backup-e-privacidade]].

Se o bloqueio fosse para viajar no backup, o CSV passaria a carregar um hash de
PIN — e um arquivo de texto puro com hash e sal é justamente o tipo de artefato
que não se quer espalhando por e-mail e nuvem.

## Testes

`test/seguranca_test.dart` (PIN válido, criar/verificar/rehash, `duracaoTrava` e
`registrarFalhaDePin` com datas injetadas), `test/lock_test.dart` (`LockGate`,
teclado, a espera que **sobe com o tempo** e a janela de corrida) e
`test/seguranca_screen_test.dart` (a tela). Os testes injetam um autenticador
biométrico falso e um relógio falso — nenhum teste dorme de verdade. Detalhes em
[[Testes]].

## Pendência conhecida

O bloqueio por biometria **no iOS ainda não foi testado** (o `local_auth` exige
`NSFaceIDUsageDescription`, já configurado em `ios/Runner/Info.plist`, mas não há
pacote iOS publicado para exercitar de verdade).

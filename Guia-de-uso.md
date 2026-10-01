**Para quem é:** quem já instalou o app e quer usar bem — cupom, parcelas,
categorias, relatórios e bloqueio.

# Guia de uso

## Primeiro acesso: o perfil

O app abre pedindo o **perfil**, que é só seu e fica no aparelho:

- **Nome** — aparece na tela inicial.
- **Avatar** — um emoticon (atalhos rápidos ou a grade com todos os emojis,
  incluindo busca) ou uma **foto** da galeria/câmera, com ajuste de
  posicionamento e zoom. A foto tem limite de **5 MB**.
- **Cor de fundo** e **tema** (claro/escuro) — o app inteiro segue essa cor.

Depois disso, tudo é editável em **menu → Editar perfil**.

## A tela inicial

Os três cartões do topo (**Dia**, **Semana**, **Mês**) mostram os totais. Toque
em um deles para **filtrar a lista** por esse período; toque de novo para voltar
a ver o mês inteiro. As setas navegam entre os meses e o título do mês abre um
seletor em dois passos (ano → mês).

## Registrando um gasto

O botão **+** oferece o caminho:

- **Foto do cupom fiscal** — câmera ou galeria. O OCR roda **no aparelho** e o
  parser preenche o formulário: estabelecimento (com CNPJ), data/hora, valor
  total e forma de pagamento.
- **Lançamento manual** — você digita valor, estabelecimento, categoria, forma
  de pagamento, data/hora e uma descrição opcional. Também há a entrada manual
  para **receita**.

Mesmo vindo da foto, o app **nunca grava sozinho**: ele abre o formulário
pré-preenchido e **você confere** antes de salvar. Vale conferir sempre, porque
o parser é heurístico — ele acerta muito, mas cupom é cupom.

O que o parser já sabe fazer sozinho:

- **"À VISTA"** vira **Dinheiro**.
- Cupom **parcelado** (`PARCELA 2/10`, `2 DE 10`, `EM 10X`) força a forma de
  pagamento para **Crédito** e mantém o número da parcela no estabelecimento
  (`LOJA XYZ 2/10`).
- A data é escolhida priorizando as linhas de emissão/venda/cupom, ignorando
  validade/vencimento.

## Parcelas

Um lançamento com o sufixo `x/y` no estabelecimento (ex.: `LOJA XYZ 1/10`),
vindo do cupom ou digitado à mão, é tratado como **compra parcelada**: o valor
total é dividido entre as parcelas restantes e uma cópia é criada para o mesmo
dia dos meses seguintes (`2/10`, `3/10`…).

A memória de categoria ignora o sufixo — `LOJA 1/10` e `LOJA 2/10` contam como
o **mesmo** estabelecimento.

## Categorias

As categorias são fixas e separam despesas de receitas:

- **Despesas:** alimentação, transporte, mercado, saúde, lazer, moradia e
  outros.
- **Receitas:** salário, investimentos, bonificação, freelance, renda extra,
  aluguel e pensão.

Além das regras por palavra-chave, o app tem **memória por estabelecimento**:
corrija a categoria de um lançamento e as próximas compras naquele
estabelecimento já vêm com a categoria certa.

## Relatórios

A aba **Relatórios** mostra, para o período escolhido:

- gráfico de barras **despesas × receitas** e o **saldo** (receitas − despesas);
- total do período;
- quebra **por categoria**;
- quebra **por forma de pagamento**, com os lançamentos agrupados dentro de
  cada forma.

Períodos disponíveis: **mês**, **últimos 30 dias**, **ano** e um **intervalo
custom** escolhido no calendário.

## Editando e excluindo

Toque em um lançamento na lista para abrir a edição. A exclusão pede
confirmação e **apaga também a foto do cupom** daquele lançamento — quando
várias parcelas vieram do mesmo cupom, o arquivo só sai do aparelho quando
**nenhum** lançamento o usa mais.

## Foto do cupom

- Limite de **8 MB**: imagens maiores são recusadas **antes** de decodificar.
  Decodificar uma imagem enorme aloca muita memória e pode travar o app em
  aparelhos simples.
- A foto aprovada é **copiada para a área privada do app** quando o lançamento é
  salvo (a cópia temporária do sistema pode ser limpa a qualquer momento).
- Na edição do lançamento aparece a miniatura — toque para ampliar.

## Bloqueio do app (PIN e biometria)

Em **menu → Segurança** você pode:

- **criar** um PIN de 4 a 6 dígitos — só o *hash* é guardado, nunca o PIN;
- **alterar** ou **desativar** o bloqueio (os dois exigem o PIN atual);
- ligar o **desbloqueio por biometria** (se o aparelho tiver digital/rosto
  cadastrados). Quem valida é o sistema: nenhum dado biométrico passa pelo app,
  e o PIN continua valendo como reserva.

Com o bloqueio ativo, o app pede o PIN ao abrir e **sempre que volta do segundo
plano**, e o conteúdo fica desmontado atrás da tela de bloqueio — nada aparece
na prévia de "apps recentes".

Tentativas erradas custam caro de propósito: as primeiras **5 são livres**, e da
quinta em diante a tela espera 30 s, **dobrando** a cada erro novo (até 30 min).
A contagem fica no banco, então fechar ou reiniciar o app não zera a espera.

> **Esqueceu o PIN?** Como o app é local, não há recuperação por e-mail. Veja o
> que dá para fazer em [[Backup-e-privacidade]].

## Registro de falhas (Diagnóstico)

Quando algo quebra, o detalhe (erro, pilha e hora) é gravado em um arquivo
**local**. Em **menu → Diagnóstico** você vê a lista, copia ou compartilha uma
falha — mas só quando **você** manda: nada sai do aparelho sozinho.

## Idioma

O app segue o **idioma do aparelho**: inglês (qualquer `en_*`) abre em **en-US**,
todo o resto abre em **pt-BR**. Não há troca manual dentro do app. Moeda, datas,
categorias e formas de pagamento acompanham o mesmo idioma.

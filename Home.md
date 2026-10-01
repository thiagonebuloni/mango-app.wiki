<p align="center">
  <img src="https://raw.githubusercontent.com/thiagonebuloni/mango-app/main/assets/icon/app_icon_master.png" width="128" alt="Ícone do Mango"/>
</p>

# 🥭 Mango

App Android (Flutter) para registrar gastos, organizá-los em categorias e somar
o total **diário, semanal e mensal**. Cada gasto entra à mão ou direto da
**foto de um cupom fiscal**, lida por OCR **no próprio aparelho**.

Tudo é local: **sem servidor, sem conta, sem login** — e o APK de release não
tem nem permissão de internet.

## Por onde começar

| Se você quer… | Comece por |
| --- | --- |
| **Instalar e usar** o app | [[Instalação-e-atualização]] → [[Guia-de-uso]] |
| Entender **backup, privacidade e onde ficam os dados** | [[Backup-e-privacidade]] |
| **Mandar bem no app** (cupom, parcelas, categorias, relatórios) | [[Guia-de-uso]] |

> Todas as páginas estão prontas: as de **desenvolvedor** (arquitetura, modelo
> de dados, parser de cupom, internacionalização, segurança, testes) e as de
> **mantenedor** (CI e release, estrutura e convenções, solução de problemas,
> roadmap, decisões de arquitetura, como contribuir) — na sidebar. A política
> de privacidade também tem página própria em
> <https://thiagonebuloni.github.io/mango-app/privacidade/>.

## O que o app faz

- **Foto do cupom → formulário:** o OCR roda no aparelho e o parser heurístico
  extrai estabelecimento (CNPJ), data/hora, itens, **TOTAL** e forma de
  pagamento de cupons SAT/NFC-e brasileiros. O app **nunca grava direto da
  foto**: o formulário abre pré-preenchido para você conferir com um toque.
- **Parcelas:** um lançamento com sufixo `x/y` no estabelecimento (ex.:
  `LOJA XYZ 1/10`) é dividido entre as parcelas restantes e replicado no mesmo
  dia dos meses seguintes.
- **Categorias que aprendem:** regras por palavra-chave mais **memória por
  estabelecimento** — quando você corrige a categoria, o app passa a acertar
  sozinho nas próximas vezes.
- **Relatórios:** totais por dia, semana, mês, ano e período escolhido, com
  gráfico de despesas × receitas, saldo, quebra por categoria e por forma de
  pagamento.
- **Bloqueio opcional:** PIN de 4 a 6 dígitos (só o *hash* é guardado, nunca o
  PIN) e desbloqueio pela biometria do aparelho, com espera que **dobra** a cada
  tentativa errada.
- **Idioma pelo aparelho:** o app abre em **pt-BR** ou **en-US** conforme o
  idioma do sistema.

## Links rápidos

- **[Releases](https://github.com/thiagonebuloni/mango-app/releases)** — baixe
  o `mango-<versão>.apk` e instale no aparelho.
- [CHANGELOG.md](https://github.com/thiagonebuloni/mango-app/blob/main/CHANGELOG.md)
  — o que mudou em cada versão.
- [PRIVACIDADE.md](https://github.com/thiagonebuloni/mango-app/blob/main/PRIVACIDADE.md)
  — política de privacidade (documento canônico).
- [Issues](https://github.com/thiagonebuloni/mango-app/issues) — problemas e
  ideias.
- [Código-fonte](https://github.com/thiagonebuloni/mango-app) — licença MIT.


**Para quem é:** quem quer saber onde o projeto está — o que já existe, o que
está em aberto e o que está fora de escopo.

# Roadmap e status

**Status em 01/10/2026: v1.2.0 publicada** (3 releases, 210 testes, CI verde).

## Linha do tempo

| Versão | Data | O que trouxe |
| --- | --- | --- |
| **1.0.0** | 2026-09-28 | Lançamento: gastos manual e por **foto de cupom** (OCR ML Kit on-device), categorização com memória, parcelamento, relatórios por período, perfil com avatar/cor, **backup CSV**, foto do cupom, CI, **APK sem permissão de rede** |
| **1.1.0** | 2026-09-29 | **Registro local de falhas** (`falhas.jsonl`) e a tela Diagnóstico — o app passa a conseguir contar o que deu errado |
| **1.2.0** | 2026-10-01 | **Bloqueio do app**: PIN (PBKDF2), biometria, trava por tentativas, conteúdo desmontado atrás da tranca; testes e limpeza de avisos |

O detalhe de cada versão está no `CHANGELOG.md` do repositório — e é dele que a
Release do GitHub herda as notas ([[CI-e-release]]).

## O que já está pronto

- **Uso do dia a dia:** lançamento manual e por cupom, parcelas com cópias
  mensais, categorias que aprendem com suas correções, relatórios por
  dia/semana/mês/ano/intervalo, perfil com avatar e cor de fundo
  ([[Guia-de-uso]]).
- **Dados:** backup e restauração em CSV, tudo local, sem rede
  ([[Backup-e-privacidade]]).
- **Idioma:** pt-BR e en-US pelo idioma do aparelho, com a paridade garantida
  pelo compilador ([[Internacionalização]]).
- **Segurança do aparelho:** PIN + biometria + trava progressiva
  ([[Segurança-do-app]]).
- **Manutenção:** CI a cada push, Release automática por tag com APK assinado e
  validado, Flutter fixado ([[CI-e-release]]).
- **Documentação:** esta wiki (uso + desenvolvedor) e o README.
- **Site estático:** landing + política de privacidade publicados em
  <https://thiagonebuloni.github.io/mango-app/> — a URL pública que o Play
  Console pede; o CI compara a cópia publicada com o `PRIVACIDADE.md` do
  repositório e falha se divergirem.

## Em aberto

- **[#1 — Buildar e testar iOS](https://github.com/thiagonebuloni/mango-app/issues/1)**
  (única issue aberta): o app é Android-first; o `ios/` já tem os `Info.plist`
  certificados (câmera, fotos, Face ID) e o ML Kit pede iOS ≥ 15.5, mas **não
  há build publicado** e o desbloqueio por biometria em iOS **não foi
  testado**. Enquanto a issue estiver aberta, iOS é experimento, não alvo.
- **Extensão de IA** (`lib/services/ai_fallback.dart`): existe como ponto de
  extensão, **desligada por padrão** e fora da rede do app. Só entra se um dia
  der para fazer offline — ligar com rede seria incompatível com a promessa do
  APK sem permissão de internet.

## Limitações conhecidas (decididas, não esquecidas)

- A espera da trava por tentativas usa o relógio do sistema: adiantar o relógio
  encurta a espera (o registro, no banco, não se perde).
- O repositório não está 100% sob `dart format`; o CI não formata nem verifica
  formatação — a regra é formatar só o arquivo que se mexe
  ([[Estrutura-e-convenções]]).
- O parser de cupom tem fallbacks heurísticos (maior valor = total; nome acima
  do CNPJ) — [[Solução-de-problemas]] e [[Parser-de-cupom]] documentam quando
  eles enganam.

## Fora de escopo (por decisão)

Estas não estão no radar **de propósito** — mudar uma delas é mudar a natureza
do app, e a discussão é [[Decisões-de-arquitetura]]:

- contas, login, nuvem ou sincronização entre aparelhos;
- qualquer telemetria, analytics ou anúncio;
- permissão de internet no APK de release.

## Como acompanhar

- **[Releases](https://github.com/thiagonebuloni/mango-app/releases)** — APKs e
  notas de cada versão.
- **`CHANGELOG.md`** — o histórico completo, mais cedo que a Release.
- **[Issues](https://github.com/thiagonebuloni/mango-app/issues)** — o que está
  em aberto (hoje: só a #1).
- Esta wiki, pela página [[Home]].

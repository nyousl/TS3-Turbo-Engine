# TS3 Turbo Engine 4.0

Mod de desempenho para **The Sims 3** (32 bits). É um arquivo `Turbo.asi`, carregado por um ASI Loader.

## ⬇️ Download oficial

**Baixe só por aqui:** https://github.com/nyousl/TS3-Turbo-Engine/releases/latest

Este é o **único link oficial**. Cópias em outros sites, Discord, pacotes de mods ou "repacks" não
são autorizadas e podem estar alteradas.

## O que faz

- **Turbo (TPS):** controla a velocidade da simulação (10 a 3000 TPS).
- **Limite de FPS** e **modo janela sem bordas**.
- **Menu dentro do jogo** (tecla `Insert`).
- **Memória:** limpeza automática da RAM e pré-carregamento de pacotes na tela inicial.
- **Telemetria** (RAM, CPU) e Discord Rich Presence.

## Versões do jogo

| Versão | Executável | Situação |
|---|---|---|
| 1.67 (Steam) | `TS3W.exe` | Compatível (versão principal) |
| 1.69 (EA) | `TS3.exe` | Funciona, mas sem suporte |

## Como instalar

1. Tenha um **ASI Loader** na pasta `Game\Bin` do jogo (por exemplo, um `wininet.dll` compatível).
2. Baixe o `Turbo.asi` do link oficial acima e copie para `Game\Bin`.
3. Abra o jogo. O mod cria o `Turbo.txt` (configuração) na mesma pasta. Aperte `Insert` para abrir o menu.

Com o jogo aberto, o `Turbo.asi` fica travado: feche o jogo (e o launcher) antes de trocar o arquivo.

### Arquivos do Turbo

Para o TPS funcionar por completo, a pasta `GameData\Shared\Packages` precisa dos 12 arquivos
(`DeltaBuild0/1/2`, `FullBuild0/1/2` e os pedaços extras `DeltaBuild0-1`, `FullBuild0-1`,
`FullBuild1-1`, `FullBuild2-1`, `FullBuild2-2`, `FullBuild2-3`). Sem eles, o mod avisa
"Instalação incorreta" e trava o TPS em 1000; o resto continua funcionando.

## Licença

**Todos os direitos reservados.** O TS3 Turbo Engine **não é código aberto** e o código-fonte não é
publicado. Veja o arquivo [LICENSE](LICENSE). Em resumo:

- ✅ Pode baixar do link oficial e usar de graça no seu jogo.
- ✅ Pode mostrar o mod em vídeos e lives, com o link oficial (sem reenviar o arquivo).
- ❌ Não pode reenviar/redistribuir o arquivo em outro lugar.
- ❌ Não pode vender, revender ou cobrar pelo mod.
- ❌ Não pode modificar, descompilar ou fazer engenharia reversa.

Cópias não autorizadas serão removidas por pedido de remoção (DMCA).

Componentes de terceiros: Dear ImGui (licença MIT), ver [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

## English (short)

Performance mod for The Sims 3. **Official download:** https://github.com/nyousl/TS3-Turbo-Engine/releases/latest
— the only authorized source. **All rights reserved**: free for personal use; redistribution,
resale, modification and reverse engineering are prohibited. See [LICENSE](LICENSE).

---

*Projeto de fã, sem ligação com a EA ou a Maxis. The Sims é marca registrada da Electronic Arts.*

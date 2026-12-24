# TS3 Turbo Engine 4.1

Mod de desempenho para **The Sims 3** (32 bits). É um arquivo `Turbo.asi`, carregado por um ASI Loader.

## ⬇️ Download oficial

**Baixe só por aqui:** https://github.com/nyousl/TS3-Turbo-Engine/releases/latest

Este é o **único link oficial**. Cópias em outros sites, Discord, pacotes de mods ou "repacks" não
são autorizadas e podem estar alteradas.

## Novidades da 4.1

- **TPS real:** o menu mostra o valor escolhido e o que o jogo está alcançando de verdade.
- **Aba Aparência:** 12 temas prontos (Original, Preto, Vermelho, Azul, Verde, Roxo, Rosa, Laranja,
  Dourado, Cinza, Claro e Plumbob) ou as suas próprias cores de fundo e destaque.
- **Menu reorganizado:** Início, Desempenho, Memória, Aparência, Avançado, Menu e ajuda, com textos mais simples.
- **TPS sem trava:** se faltarem arquivos do Turbo, aparece só um aviso. Antes o TPS travava em 1000.
- **Perfis rápidos ajustados:**

  | Perfil | TPS | Limite de FPS |
  |---|---|---|
  | PC fraco | 500 | 30 |
  | Equilibrado | 1000 | 60 |
  | Máximo | 3000 | 60 |

- **Pré-carregar pacotes** e **Leitura sequencial** vêm desligados. Ligue no menu, se quiser.
- **Restaurar padrões** pede um segundo clique, para não apagar tudo sem querer.
- **Correções:** a troca da tecla do menu pode ser cancelada com `Esc`, teclas especiais e com acento
  aparecem com o nome certo, cada página abre no topo e o teste de alerta de memória não dispara mais
  uma limpeza.

## O que faz

- **Turbo (TPS):** controla a velocidade da simulação (10 a 3000 TPS).
- **TPS real:** o menu mostra, ao lado do valor escolhido, o que o jogo está alcançando de verdade.
- **Perfis rápidos:** PC fraco (30 FPS), Equilibrado (60 FPS) e Máximo (60 FPS, TPS no máximo).
- **Limite de FPS** e **modo janela sem bordas**.
- **Menu dentro do jogo** (tecla `Insert`), com temas prontos e cores personalizadas.
- **Memória:** limpeza automática da RAM.
- **Opcionais, desligados por padrão:** pré-carregamento de pacotes na tela inicial e leitura sequencial.
  Ligue no menu, se quiser.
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

Para a instalação ficar completa, a pasta `GameData\Shared\Packages` precisa dos 12 arquivos
(`DeltaBuild0/1/2`, `FullBuild0/1/2` e os pedaços extras `DeltaBuild0-1`, `FullBuild0-1`,
`FullBuild1-1`, `FullBuild2-1`, `FullBuild2-2`, `FullBuild2-3`). Sem eles, o mod avisa
"Instalação incorreta", mas nada é travado: o TPS e as outras opções continuam funcionando.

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

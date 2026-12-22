# adicTTY

<img src="data/adictty.svg" alt="" width="96">

**Um terminal rápido para quem vive no terminal, com os seus agentes de IA nas abas.**

[English](README.md) · [Um passeio rápido](#um-passeio-rápido) · [Recursos](#recursos) · [Instalar](#instalar) · [Compilar e rodar](#compilar-e-rodar) · [Linha de comando](#linha-de-comando) · [Atalhos de teclado](#atalhos-de-teclado)

O adicTTY é um terminal escrito em Rust e acelerado pela GPU. Ele mantém as suas abas organizadas, mostra qual agente está trabalhando e qual já terminou, e já vem com suporte ao agente [Kli](https://github.com/pacmanalx/kli). Roda no **macOS** e no **Linux**.

<p align="center">
  <img src="preview/pt-BR/kli.png" alt="O Kli respondendo a uma pergunta sobre um arquivo de código numa aba do adicTTY" width="85%">
</p>

## Um passeio rápido

### Todas as abas de uma vez

Aperte `F4` para ver todas as abas abertas e o que cada uma está fazendo. As sessões de IA recentes aparecem logo abaixo, prontas para retomar.

<p align="center">
  <img src="preview/overview.png" alt="Visão geral com três abas abertas e as sessões de IA recentes" width="75%">
</p>

### O seu agente, as suas skills

Escolha Claude, Copilot, Agy, OpenCode ou Kli como agente padrão. Depois aperte `Cmd+Shift+S` (`Ctrl+Shift+S` no Linux) para escolher uma skill: o adicTTY abre o agente e deixa o pedido escrito, à espera do seu Enter.

<p align="center">
  <img src="preview/pt-BR/agents.png" alt="Preferências de IA e Agentes com o Kli selecionado" width="49%">
  <img src="preview/skills.png" alt="Lançador de skills com três skills na lista" width="49%">
</p>

### À vontade com programas de terminal

Editores, monitores e outros programas de tela cheia funcionam como você espera, com true color e suporte a mouse.

<p align="center">
  <img src="preview/pt-BR/vi.png" alt="vi editando um arquivo Rust" width="49%">
  <img src="preview/pt-BR/btop.png" alt="btop mostrando o uso de processador, memória e disco" width="49%">
</p>

### Divida e pinte

Divida uma aba em painéis e escolha uma das 18 paletas que já vêm no app, ou acrescente as suas.

<p align="center">
  <img src="preview/light-split.png" alt="Três painéis na paleta clara Mint" width="49%">
  <img src="preview/tokyo-night.png" alt="vi na paleta Tokyo Night" width="49%">
</p>
<p align="center">
  <img src="preview/pt-BR/palettes.png" alt="Escolha da paleta nas preferências" width="75%">
</p>

## Recursos

**Abas e janelas**

- Dê a uma aba um nome, uma cor e um comando inicial (`F2`), e reabra depois as abas salvas (`F3`).
- Divida os painéis na vertical ou na horizontal, arraste as divisórias, ou solte uma aba na borda do terminal para dividi-lo.
- Destaque uma aba para uma janela própria e reanexe quando quiser.
- As abas mudam de cor em sessões SSH e de root, e mostram quando há um comando rodando.

**Agentes de IA**

- Estado nas abas, no cabeçalho e na visão geral: `Trabalhando`, `Aguardando`, `Concluído` e `Erro`. O Claude Code, o GitHub Copilot CLI e o Agy podem informá-lo por hooks opcionais; nos outros, ele é deduzido pela saída do terminal.
- Lançador de skills que encontra os arquivos `SKILL.md` no projeto e em `~/.agents/skills`, `~/.claude/skills` e `~/.copilot/skills`.
- Histórico de sessões para retomar, bifurcar (só no Claude) ou fixar sessões passadas.
- Barra lateral de projetos opcional (`Cmd+B` / `Ctrl+Shift+B`), que agrupa abas e sessões por projeto. Ligue em `Preferências → IA e Agentes`.

> **Kli:** as skills ficam sempre como rascunho, porque `kli "pedido"` responde e sai. O Kli também ainda não tem opção de retomar, então **Retomar** começa uma sessão nova na mesma pasta.

**Terminal**

- Busca com expressões regulares, palavras inteiras e diferença entre maiúsculas e minúsculas.
- Links e caminhos de arquivo clicáveis, inclusive `arquivo.rs:12:5`. O que puder executar um programa pergunta antes.
- O texto colado perde os caracteres de controle escondidos, e você é avisado quando um programa altera a área de transferência.
- Copie ao selecionar, copie a última saída e arraste arquivos para colar os caminhos entre aspas.
- Fira Code incluída, com ligaduras opcionais.
- Arquivos `.palette` próprios, carregados da pasta de dados `adictty/palettes/`.
- Interface traduzida para dezenas de idiomas, conforme o idioma do sistema.

## Plataformas

| Sistema | Situação |
| ------- | -------- |
| **macOS** | Plataforma principal. As capturas acima foram feitas nele. |
| **Linux** (Wayland e X11) | Suportado pelo código herdado do Velocitty, com pacotes `.deb`, `.rpm` e `.tar.gz`. Os testes passam no Ubuntu 24.04 (ARM); ninguém experimentou a janela em si ainda. |
| **Windows** | Sem teste e incompleto. |

## Instalar

Baixe o arquivo do seu sistema na [página de releases](https://github.com/pacmanalx/adictty/releases). O `SHA256SUMS`, na mesma página, traz a soma de cada arquivo; no Mac, compare com:

```bash
shasum -a 256 ~/Downloads/adicTTY-*.dmg
```

- **macOS:** abra o `.dmg` e arraste o adicTTY para Aplicativos. Escolha `arm64` para Apple Silicon e `x86_64` para Intel. O app não é notarizado pela Apple, então o macOS o bloqueia na primeira vez: vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
- **Linux:** instale o `.deb` ou o `.rpm` com o seu gerenciador de pacotes, ou extraia o `.tar.gz` e rode `./install.sh`.

### Compile você mesmo

```bash
git clone https://github.com/pacmanalx/adictty.git
cd adictty
./build_mac.sh --no-dmg
ditto adicTTY.app /Applications/adicTTY.app
```

Você precisa das ferramentas listadas em [Pré-requisitos](#pré-requisitos). Para o Linux, veja [Pacotes (Linux)](#pacotes-linux).

O adicTTY pode ser instalado ao lado do Velocitty, porque cada app tem a sua pasta de configurações. Na primeira abertura, ele copia as configurações de um Velocitty que já exista e deixa as originais intactas.

## Compilar e rodar

### Pré-requisitos

- **Rust** (`rustup` / `cargo`, edição 2024 do Rust, versão mínima `1.100`)
- **macOS**: Xcode Command Line Tools (`xcode-select --install`)
- **Linux**: `libxkbcommon-dev`, `libxkbcommon-x11-dev`, `libxcb1-dev`, `libwayland-dev` / `libx11-dev`, `libfreetype-dev`, `libfontconfig-dev`, `libssl-dev`, drivers Vulkan/Mesa
- **Windows** *(sem teste)*: Visual Studio MSVC Build Tools

### Clonar

```bash
git clone https://github.com/pacmanalx/adictty.git
cd adictty
```

### Comandos do Cargo

```bash
# Confere os tipos do projeto
cargo check

# Roda os testes de unidade e de integração com o PTY
cargo test

# Roda em modo debug
cargo run

# Roda em modo release (recomendado para o dia a dia)
cargo run --release

# Gera o binário otimizado (target/release/adictty)
cargo build --release

# Instala em ~/.cargo/bin/adictty
cargo install --path .
```

### Pacotes (macOS)

Gera o `adicTTY.app` e a imagem de disco `.dmg` (com o `app.icns` criado a partir de `data/adictty.svg` e `codesign` ad hoc), mais um arquivo de soma `.dmg.sha256`:

```bash
./build_mac.sh
```

Opções:

```bash
./build_mac.sh --no-dmg       # Gera só o adicTTY.app
./build_mac.sh --universal    # Gera um binário universal (arm64 + x86_64)
```

### Pacotes (Linux)

Gera em `dist/` um `.tar.gz` portátil (com `install.sh`, entrada `.desktop` e ícone), um pacote `.deb` e um pacote `.rpm` (para Fedora e distribuições baseadas em RPM):

```bash
./build_linux.sh
```

Opções:

```bash
./build_linux.sh --no-deb     # Não gera o pacote .deb
./build_linux.sh --no-rpm     # Não gera o pacote .rpm
./build_linux.sh --no-tar     # Não gera o arquivo .tar.gz
./build_linux.sh --install    # Instala em ~/.local
```

## Linha de comando

Passe as opções direto ao binário compilado ou por `cargo run -- ...`:

```bash
cargo run --release -- --working-directory ~/Projects --title "Dev"
cargo run --release -- -e htop
```

```text
adictty [OPÇÕES] [-- COMANDO...]
  -d, --working-directory DIR   Começa em DIR
  -T, --title TITLE             Dá um título próprio à primeira aba
  -e, --command COMMAND         Roda COMMAND no lugar do shell
      --new-window              Abre uma janela nova
      --tab                     Abre numa aba
      --workspace-root DIR      Inclui DIR como pasta de trabalho dos projetos
      --context PROJECT         Seleciona/abre um projeto correspondente ao iniciar
      --agent NAME              Troca o agente de IA padrão (claude, copilot, agy, opencode, kli)
```

## Atalhos de teclado

| Ação                          | macOS                                  | Linux / Windows                    |
| ----------------------------- | -------------------------------------- | ---------------------------------- |
| Nova aba                      | `Cmd+T`                                | `Ctrl+Shift+T`                     |
| Nova janela                   | `Cmd+N`                                | `Ctrl+Shift+N`                     |
| Fechar painel / aba           | `Cmd+W`                                | `Ctrl+Shift+W`                     |
| Dividir verticalmente         | `Cmd+D`                                | `Ctrl+Shift+D`                     |
| Dividir horizontalmente       | `Cmd+Shift+D`                          | `Ctrl+Shift+E`                     |
| Focar painel (por direção)    | `Cmd+Alt+Setas`                        | `Ctrl+Alt+Setas`                   |
| Próximo painel / anterior     | `Cmd+]` / `Cmd+[`                      | `Ctrl+Alt+]` / `Ctrl+Alt+[`        |
| Personalizar aba              | `F2`                                   | `F2`                               |
| Ver abas personalizadas       | `F3`                                   | `F3`                               |
| Ver todas as abas (visão geral) | `F4`                                 | `F4`                               |
| Barra lateral de projetos     | `Cmd+B`                                | `Ctrl+Shift+B`                     |
| Buscar projetos               | `Cmd+K` / `F5`                         | `Ctrl+Shift+K` / `F5`              |
| Lançador de skills            | `Cmd+Shift+S` / `F6`                   | `Ctrl+Shift+S` / `F6`              |
| Menu principal                | `F10`                                  | `F10`                              |
| Tela cheia                    | `Ctrl+Cmd+F` / `F11`                   | `F11`                              |
| Preferências                  | `Cmd+,`                                | `Ctrl+,`                           |
| Atalhos de teclado            | `Cmd+/` / `Cmd+Shift+?`                | `Ctrl+Shift+?`                     |
| Sair                          | `Cmd+Q`                                | `Ctrl+Shift+Q`                     |
| Copiar / colar                | `Cmd+C` / `Cmd+V`                      | `Ctrl+Shift+C` / `Ctrl+Shift+V`    |
| Selecionar tudo               | `Cmd+A`                                | `Ctrl+Shift+A`                     |
| Buscar                        | `Cmd+F`                                | `Ctrl+Shift+F`                     |
| Ampliar / reduzir / redefinir | `Cmd++` / `Cmd+=` / `Cmd+-` / `Cmd+0`  | `Ctrl++` / `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |
| Aba anterior                  | `Ctrl+Shift+Tab` / `Cmd+Shift+[` / `Ctrl+PageUp`   | `Ctrl+Shift+Tab` / `Ctrl+PageUp`   |
| Próxima aba                   | `Ctrl+Tab` / `Cmd+Shift+]` / `Ctrl+PageDown`       | `Ctrl+Tab` / `Ctrl+PageDown`       |
| Última aba ativa              | `Ctrl+End`                             | `Ctrl+End`                         |
| Mover aba para a esquerda / direita | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown`  | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown` |
| Destacar / reanexar aba       | `Cmd+Alt+N` / `Cmd+Alt+R`              | `Ctrl+Alt+N` / `Ctrl+Alt+R`        |
| Ir para a aba 1–9             | `Cmd+1..9` / `Alt+1..9`                | `Alt+1..9`                         |
| Ir para a aba 10              | `Alt+0`                                | `Alt+0`                            |

## Limitações conhecidas

- **Troca entre claro e escuro com programas TUI abertos**:
  - Das paletas que já vêm no app, `Mint`, `Nord`, `Solarized`, `Tokyo Night` e `iTerm2` têm as variantes `[Light]` e `[Dark]`; as outras são só escuras.
  - O adicTTY exporta `COLORFGBG` ao iniciar o shell, responde às consultas de cor `OSC 10` / `OSC 11` e repinta na hora as células com as cores padrão de texto e fundo quando você troca de tema. Mas o `alacritty_terminal` (`0.26.0`) ainda não tem suporte nativo ao **Mode 2031** (`CSI ? 2031 h` / `CSI ? 996 n` / `CSI ? 997 ; 1/2 n`), que avisa os programas da mudança de esquema de cores. Por isso, os programas TUI já abertos, e as linhas antigas do histórico impressas com cores RGB TrueColor explícitas, ficam com as cores de quando começaram até o programa ser reiniciado (ou até o Mode 2031 chegar ao `alacritty_terminal`).

## Créditos

O adicTTY é um fork do [Velocitty](https://github.com/carlosxfelipe/velocitty), de **Carlos Felipe**, que reescreveu em Rust o [Velocitty do Linux Mint](https://github.com/xapp-project/velocitty). O terminal é obra do Carlos e dos autores originais. Este fork acrescenta o suporte ao Kli, que está fora do escopo do projeto do Carlos; se você não usa o Kli, conheça [o original](https://github.com/carlosxfelipe/velocitty).

A integração com IA foi inspirada no [webjoaoneto/velocitty](https://github.com/webjoaoneto/velocitty). O app é feito com [GPUI](https://gpui.rs), `alacritty_terminal` e `portable-pty`.

O adicTTY tem numeração de versões própria. A janela Sobre e o [histórico de mudanças](CHANGELOG.md) (em inglês) dizem em qual versão do Velocitty cada uma se baseia; a 1.0.0 se baseia no Velocitty 3.1.0.

Para relatar um problema ou contribuir, veja o [CONTRIBUTING.md](CONTRIBUTING.md) (em inglês).

## Licença

GPL-3.0-or-later. Veja [LICENSES/](LICENSES/).

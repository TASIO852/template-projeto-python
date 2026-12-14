# Ambiente de desenvolvimento

Configuração mínima para trabalhar neste template (e nos outros repositórios) com Linux, Docker e um bom terminal, em qualquer sistema. Baseado na palestra "Ambiente de desenvolvimento produtivo", de Luiz Carlos (Full Cycle), com notas do meu uso.

## Windows

| Ferramenta | Para quê |
| --- | --- |
| WSL 2 | Um Linux de verdade dentro do Windows, com o kernel completo |
| Windows Terminal | Abas, divisão de tela e temas; abre o WSL, o PowerShell e o Git Bash |
| Docker Desktop com o back-end do WSL 2 | Containers rodando no Linux do WSL |

Requisitos: Windows 10 (19.03 ou mais) ou 11, e 8 GB de RAM (com 4 GB funciona, mas sofre). Guia de instalação do WSL 2 com Docker: [codeedu/wsl2-docker-quickstart](https://github.com/codeedu/wsl2-docker-quickstart).

Cuidados que aprendi:
- **Guarde os projetos no disco do Linux** (`~/projetos`), não em `/mnt/c`. Acessar o disco do Windows pelo WSL é bem mais lento para Git, Docker e instalação de pacotes.
- **Não deixe projetos com Git dentro do OneDrive.** A sincronização trava pastas com `.git`, cria pastas de conflito ao renomear só maiúsculas e minúsculas (`Data` para `data`) e sobe `node_modules`, volumes e datasets.
- Limite a memória do WSL no `%UserProfile%\.wslconfig` (por exemplo `memory=6GB`) se o Docker estiver consumindo tudo.

## Linux

- Bash (não `sh`) e um terminal com abas, como Terminator.
- Comece pelo Docker Desktop. Se ele passar de 80% da memória, troque pelo Docker Engine, que é mais leve.

## Mac

- iTerm2 como terminal e Docker Desktop (macOS 11 ou mais).

## Shell

- **zsh com oh-my-zsh:** autocompletar, correção de comando, histórico melhor e muitos plugins.

  ```bash
  sudo apt install zsh   # no Mac: brew install zsh
  sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
  ```

- **Plugins:** [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions), [zsh-completions](https://github.com/zsh-users/zsh-completions) e um realce de sintaxe ([fast-syntax-highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting)).
- **Tema:** [powerlevel10k](https://github.com/romkatv/powerlevel10k), que mostra branch, ambiente virtual e status do último comando.

## Versões de linguagens

Um gerenciador de versões evita "funciona na minha máquina": [asdf](https://asdf-vm.com) (ou o mise, compatível) instala Python, Node, Terraform e outros, com versão por projeto num arquivo `.tool-versions`. Para Python, crie o ambiente virtual dentro do projeto (`python -m venv .venv`), como no [README](../README.md).

## Editor

VS Code com Settings Sync ligado, para não perder a configuração. Extensões que valem para estes repositórios:

| Extensão | Uso |
| --- | --- |
| WSL e Dev Containers | Abrir o projeto dentro do Linux ou de um container |
| Docker | Ver imagens, containers e logs |
| GitLens, GitHub Pull Requests, GitHub Actions | Histórico, revisão de PR e CI sem sair do editor |
| Code Spell Checker + dicionário pt-BR | Erros de digitação em código e documentação |
| REST Client | Testar APIs com arquivos `.http` versionados |
| Prettier | Formatação de Markdown, JSON e YAML |
| Kubernetes | Quando o projeto tiver cluster |

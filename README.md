# Template de projeto Python

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Template de projeto Python com a estrutura de pastas padrão dos meus repositórios: código em src/, testes, dados, notebooks, documentação em doc/ e pasta .claude/ para agentes e skills. |
| **Tipo** | Template |
| **Tecnologias** | Python, pytest |
| **Como rodar** | No GitHub, use "Use this template" para criar um repositório novo a partir deste. Depois ajuste as pastas ao tipo de projeto (ver abaixo). |
| **Segurança** | `.gitignore` padrão (segredos, `.env`, Terraform state e tfvars, ambientes virtuais, mídia pesada). Use `.env.example` para documentar variáveis, nunca o `.env`. |
| **Decisão (revisão 2026)** | Ponto de partida de todo projeto novo. Próximo passo: virar template Copier, que gera só as pastas do tipo escolhido e propaga melhorias com `copier update`. |
<!-- ficha-fase0:fim -->

## Estrutura

```text
nome-do-projeto/
├── src/                 # código-fonte
│   ├── data/            # obtenção e tratamento de dados
│   ├── models/          # modelos e classes de domínio
│   └── utilities/       # funções auxiliares
├── tests/               # testes (pytest)
├── data/
│   ├── raw/             # dados originais, nunca editados
│   └── processed/       # dados gerados pelo projeto
├── notebooks/           # exploração em Jupyter
├── doc/                 # documentação e insumos para os agentes e skills
│   └── modelos/         # escopo de engenharia, especificação de painel, indicadores, requisitos, rastreabilidade, card e produto de dados
├── .claude/
│   ├── agents/          # subagentes do projeto
│   └── skills/          # skills que os agentes usam
├── .env.example         # variáveis de ambiente esperadas (sem valores)
├── .gitignore
├── requirements.txt
└── README.md            # ficha do projeto, estrutura e como rodar
```

## Adaptando ao tipo de projeto

A estrutura acima é a base. Cada tipo de projeto remove o que não usa e acrescenta o que precisa:

| Tipo | Ajuste | Exemplo |
| --- | --- | --- |
| Análise de dados | Foco em `data/`, `notebooks/` e `reports/figures/`; `src/` só com funções reutilizáveis | [ciencia-de-dados-lab](https://github.com/TASIO852/ciencia-de-dados-lab) |
| Pipeline de dados | Acrescente `infra/` (Terraform) e `dags/` (Airflow) | [pipelines-serverless-aws](https://github.com/TASIO852/pipelines-serverless-aws) |
| API ou app | `src/<módulo>/` por responsabilidade e `pytest.ini` | [python-backend-lab](https://github.com/TASIO852/python-backend-lab) |
| Coleção de estudos | Uma subpasta por projeto, cada uma com o próprio README e `requirements.txt` | [web-scraping-lab](https://github.com/TASIO852/web-scraping-lab) |

## Modelos de documentação

Em [`doc/modelos/`](doc/modelos) ficam os modelos que todo projeto usa: [escopo de engenharia de dados](doc/modelos/escopo-engenharia-de-dados.md), [especificação de painel](doc/modelos/especificacao-de-painel.md), [mapeamento de indicadores](doc/modelos/mapeamento-de-indicadores.md), [levantamento de requisitos](doc/modelos/levantamento-de-requisitos.md), [matriz de rastreabilidade](doc/modelos/matriz-de-rastreabilidade.md), [card de tarefa](doc/modelos/card-de-tarefa.md) e [documentação de produto de dados](doc/modelos/documentacao-produto-de-dados.md).

## Como começar

Máquina nova? Configure antes o [ambiente de desenvolvimento](doc/ambiente-de-desenvolvimento.md) (WSL 2, Docker, terminal e VS Code).

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
pytest
```

Para registrar as dependências depois de instalar pacotes novos: `pip freeze > requirements.txt`.

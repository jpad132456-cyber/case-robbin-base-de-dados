# Base do case: triagem de crédito com agentes

A base usada pelo projeto [case-robbin](https://github.com/jpad132456-cyber/case-robbin), separada do código. **Todos os dados são fictícios**: nenhum lojista, empresa, pessoa, telefone ou documento é real.

Com esta pasta, quem baixar o projeto sobe a base para o Databricks **sem nenhuma chamada de IA** e chega no mesmo resultado da preparação original: a mesma base, o mesmo de-para aprovado e a mesma consulta das séries públicas.

## O que tem aqui

| Pasta | O que é |
|---|---|
| `dados/desenvolvimento/` | O conjunto de desenvolvimento, em CSV, como chegou. É o conjunto dos ambientes `dev` e `staging`. |
| `dados/demonstracao/` | O conjunto de demonstração, em CSV, como chegou. É o conjunto do ambiente `prod` (D8). Não tem de-para aprovado: prepará-lo exige a IA (abaixo). |
| `lakehouse/dev/`, `lakehouse/staging/` | O de-para aprovado da versão `ee5d9b00d260dd63` do conjunto de desenvolvimento (`de_para_ee5d9b00d260dd63.json`) e a cópia local do ouro (`ouro.sqlite`). |
| `lakehouse/series_publicas/20261208T090537Z/` | A consulta das séries públicas usada na preparação. |

**Não abra e salve os CSVs em outro programa** (o Excel, por exemplo). A versão da base é reconhecida por uma impressão digital do conteúdo. Se um byte muda, o de-para aprovado deixa de valer, e o programa pede um de-para novo, feito com IA.

## Como usar

### 1. Juntar a base ao código
Baixe os dois repositórios lado a lado e copie as pastas `dados/` e `lakehouse/` daqui para a raiz do projeto:
```bash
gh repo clone jpad132456-cyber/case-robbin
```
```bash
gh repo clone jpad132456-cyber/case-robbin-base-de-dados
```
```bash
cp -R case-robbin-base-de-dados/dados case-robbin-base-de-dados/lakehouse case-robbin/
```
```bash
cd case-robbin && uv sync && uv run pytest
```
Com a base no lugar, os testes que dependem dela deixam de ser pulados.

### 2. Usar sem Databricks
A cópia do ouro (`lakehouse/<ambiente>/ouro.sqlite`) já é o que as análises leem. Sem Databricks, já funcionam:
- `uv run python -m motor.medicao staging`: os pedidos decididos só com regras, sem IA.
- `uv run python -m avaliacao.indicadores_dados staging`: o relatório de qualidade da base.
- `uv run python -m avaliacao.benchmark staging`: a sugestão dos casos-chave, sem IA.
- `uv run analisar.py staging <pedido>`: uma análise completa. Esta usa IA (login da Anthropic ou chave em `.env`).

### 3. Subir para o seu Databricks, sem IA
Numa conta gratuita do Databricks (Free Edition), uma vez:
1. Instale a CLI do Databricks (o projeto usou a versão 1.30.0) e faça o login pelo navegador, com o nome de perfil que o projeto espera:
   ```bash
   databricks auth login --profile case-robbin
   ```
2. No editor de SQL do Databricks, crie o catálogo do ambiente (na Free Edition, a API não cria catálogo):
   ```sql
   CREATE CATALOG IF NOT EXISTS staging;
   ```
   Para `dev`, o mesmo com `dev`.
3. Na raiz do projeto:
   ```bash
   uv run preparar.py staging
   ```

O `preparar.py` lê a base, reconhece a versão, aplica o de-para aprovado, confere a cota de tabelas, publica os esquemas e a pipeline, sobe os arquivos, roda a pipeline, confere o bronze e baixa o ouro de novo para `lakehouse/staging/`. Nenhum passo chama IA.

**Não rode `python -m carga.series` antes**: ele busca as séries de novo, e o `preparar.py` usa a consulta mais recente. Com outra data, os números das séries mudam, e o resultado deixa de ser igual ao original.

### 4. O conjunto de demonstração
Ele vai aqui como chegou, sem de-para aprovado e sem ouro. Na versão atual do programa, ele fica fechado até a rodada final (D8; plano, 12.14):
- `config/prod.yml` ainda não aponta para ele (`caminhos.base: null`);
- o `preparar.py` recusa `prod`.

Abri-lo é fazer o de-para com IA (`uv run python -m preenchimento prod`, depois de apontar `caminhos.base` para `dados/demonstracao`) e liberar `prod` no `preparar.py`, com o catálogo `prod` criado como acima.

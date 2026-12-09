# Base do Robinho: triagem de crédito com agentes

A base do Robinho, o projeto [case-robbin](https://github.com/jpad132456-cyber/case-robbin), separada do código. **Dados 100% fictícios**: nenhum lojista, empresa, pessoa, telefone ou documento é real.

Com ela, a base sobe para o Databricks **sem nenhuma chamada de IA** e chega no mesmo resultado da preparação original: mesma base, mesmo de-para aprovado, mesma consulta das séries públicas.

## Conteúdo
| Pasta | O que é |
|---|---|
| `dados/desenvolvimento/` | o conjunto de `dev` e `staging`, em CSV, como chegou |
| `dados/demonstracao/` | o conjunto de `prod` (D8), em CSV, como chegou; sem de-para nem ouro (seção 4) |
| `lakehouse/dev/`, `lakehouse/staging/` | o de-para aprovado da versão `ee5d9b00d260dd63` do conjunto de desenvolvimento (`de_para_ee5d9b00d260dd63.json`) e a cópia do ouro (`ouro.sqlite`) |
| `lakehouse/series_publicas/20261208T090537Z/` | a consulta das séries públicas usada na preparação |

**Não abra e salve os CSVs em outro programa** (o Excel, por exemplo). A versão da base é uma impressão digital do conteúdo: se um byte muda, o de-para aprovado deixa de valer, e o programa pede um novo, feito com IA.

## 1. Juntar a base ao código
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
Com a base no lugar, nenhum teste é pulado.

## 2. Usar sem Databricks
As análises leem a cópia do ouro (`lakehouse/<ambiente>/ouro.sqlite`). Sem Databricks, já rodam:

| Comando | O que faz | IA |
|---|---|---|
| `uv run python -m motor.medicao staging` | os pedidos decididos só com regras | não |
| `uv run python -m avaliacao.indicadores_dados staging` | o relatório de qualidade da base | não |
| `uv run python -m avaliacao.benchmark staging` | a sugestão dos casos-chave | não |
| `uv run analisar.py staging <pedido>` | uma análise completa | sim: `ant auth login` ou chave em `.env` |

## 3. Subir para o seu Databricks, sem IA
Numa conta Free Edition, uma vez:
1. Instale a CLI do Databricks (o projeto usou a 1.30.0) e faça o login pelo navegador, com o perfil que o projeto espera:
   ```bash
   databricks auth login --profile case-robbin
   ```
2. No editor de SQL do Databricks, crie o catálogo (na Free Edition, a API não cria). Para `dev`, o mesmo com `dev`:
   ```sql
   CREATE CATALOG IF NOT EXISTS staging;
   ```
3. Na raiz do projeto:
   ```bash
   uv run preparar.py staging
   ```

O `preparar.py` reconhece a versão da base, aplica o de-para aprovado, confere a cota de tabelas, publica os esquemas e a pipeline, sobe os arquivos, roda a pipeline, confere o bronze e baixa o ouro de novo para `lakehouse/staging/`. Nenhum passo chama IA.

**Não rode `python -m carga.series` antes:** ele busca as séries de novo, o `preparar.py` usa a consulta mais recente, e com outra data o resultado deixa de ser igual ao original.

## 4. O conjunto de demonstração
Vai como chegou, sem de-para e sem ouro, e o programa o mantém fechado até a rodada final (D8; plano, 12.14): `config/prod.yml` não aponta para ele (`caminhos.base: null`) e o `preparar.py` recusa `prod`. Para abri-lo:
1. apontar `caminhos.base` de `config/prod.yml` para `dados/demonstracao`;
2. fazer o de-para com IA: `uv run python -m preenchimento prod`;
3. liberar `prod` no `preparar.py` e criar o catálogo `prod` como na seção 3.

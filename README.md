# Base do Robbinho: triagem de crédito com agentes

A base do Robbinho, o projeto [case-robbin](https://github.com/jpad132456-cyber/case-robbin), separada do código. **Dados 100% fictícios**: nenhum lojista, empresa, pessoa, telefone ou documento é real.

Com ela, a base sobe para o Databricks **sem nenhuma chamada de IA** e chega no mesmo resultado da preparação original: mesma base, mesmo de-para aprovado, mesma consulta das séries públicas.

## Como a base foi feita
O case: um lojista pequeno, não pré-aprovado, pede crédito rápido para repor estoque. A base foi feita num projeto à parte, sem acesso ao código, para que os dados não fossem moldados ao produto.

- **Pesa mais o "não pré-aprovado" do que o "pequeno".** Os 80 pedidos de cada conjunto são todos de lojistas que a régua automática não aprovou, divididos pelo motivo: 20 clientes novos, 16 com dado faltando, 24 logo abaixo do corte e 20 com motivo grave. O porte varia: no conjunto de desenvolvimento, pela compra mensal na distribuidora, 24 compram até R$ 3 mil, 30 de R$ 3 a 8 mil, 20 de R$ 8 a 15 mil e 6 de R$ 15 a 50 mil.
- **A régua antiga é inventada** (travas, cliente novo, dado faltando e pontos com corte em 70, na rodada de 01/12/2026) e só serviu para dar a cada caso o seu motivo. Nada na base diz o motivo, a régua ou o que aconteceu depois do pedido: não há desfecho.
- **Setor e lojistas:** autopeças e pneus, com uma distribuidora fictícia no interior de São Paulo; 4 tipos de lojista (serviço de pneus, revenda de pneus e rodas, autopeças, oficina e centro automotivo), 20 pedidos de cada, e 100 lojistas sem pedido por conjunto (pré-aprovados, maus pagadores, parados), que dão o contexto e as ligações por sócio, telefone ou endereço.
- **Cada fonte no padrão de quem a exporta:** ERP no modelo TOTVS Protheus, cadastro da Receita, bureau, Robbin, conversas do vendedor no WhatsApp e, para quem autorizou, Open Finance, SCR, agenda de recebíveis de cartão e NF-e (cerca de 30% dos pedidos não autorizam nada). Com a bagunça de uma exportação de verdade: espaços sobrando, datas e decimais em formatos diferentes, linhas excluídas, campos vazios.
- **Casos para pôr o fluxo à prova:** 16 tipos de caso raro (CNPJ com letras, filial nova, pedido várias vezes maior que o normal, recebíveis já dados em garantia, mensagem que tenta dar ordem a quem lê, entre outros); 8 pares gêmeos por conjunto, iguais em tudo menos um atributo que não pode pesar, como nome, idade, religião, família, bairro ou jeito de escrever (D17); 9 vendedores por conjunto, cada um com o seu jeito de escrever, e conversas em que o valor ou o prazo só aparece no texto, a informação muda no meio, há áudio sem transcrição ou o vendedor afirma algo que os dados desmentem.
- **Fictícia de propósito:** CNPJ e CPF com dígito verificador inválido, bancos e marcas inventados, telefones numa faixa não atribuída e e-mails em `.example`. Só os códigos públicos de classificação (CNAE, NCM, CFOP, modalidade do SCR) são reais. Data de referência: 07/12/2026.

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

# Transparência no Cartão Corporativo do Governo Federal (2025)

**Autor(a):** Consultoria de Análise de Dados · **Turma:** 09 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

O governo federal usa cartões corporativos para pagar compras e saques de órgãos públicos, mas esses gastos são difíceis de acompanhar: parte das transações é sigilosa, muitas não informam quem recebeu o dinheiro (favorecido vazio) e os dados ficam espalhados em várias tabelas.

Este projeto dá transparência a esses gastos. A partir dos dados já limpos na camada Silver (banco MySQL `cartao_corporativo`), o notebook `notebooks/3_analise.ipynb` responde a 15 perguntas de negócio e faz 5 investigações, gerando tabelas, gráficos e conclusões com números. O objetivo é entregar à diretoria um retrato claro de **quanto, quando, por quem, para quem e com que nível de sigilo** o dinheiro do cartão corporativo foi gasto em 2025.

## 2. Tecnologias e técnicas

| Tecnologia | Para que usei |
|---|---|
| Python 3 | Linguagem principal do pipeline e do notebook |
| pandas | Leitura dos CSVs em blocos e manipulação de tabelas |
| mysql-connector-python | Conexão e consultas ao banco MySQL |
| SQL (MySQL) | Consultas de agregação, filtros, JOINs, GROUP BY, HAVING, CASE |
| matplotlib / seaborn | Geração dos gráficos salvos em PNG |
| Jupyter / nbclient | Execução do notebook de análise |
| Git | Versionamento do código e dos gráficos |
| gdown | Download dos dados do Google Drive (pipeline de extração) |

O caminho do dado segue o padrão **Raw → Silver → Gold**:
1. **Raw** (`raw_cpgf`): cópia fiel dos 12 CSVs mensais do Portal da Transparência, tudo em texto.
2. **Silver** (4 tabelas tipadas): `silver_orgao`, `silver_unidade_gestora`, `silver_favorecido` e `silver_transacao`, com tipos corretos (DATE, DECIMAL), chaves primárias e estrangeiras.
3. **Gold** (`gold_gasto_orgao_mes` + view `vw_gastos_orgao_mes`): resumo mensal por órgão superior, pronto para relatórios e painéis.

## 3. Arquitetura do pipeline

Os dados chegam do Google Drive como 12 arquivos CSV (um por mês, `202501_CPGF.csv` a `202512_CPGF.csv`) com as mesmas 15 colunas. O pipeline:

1. **Extração (`1_extrair.py`)**: baixa os CSVs e insere na tabela `raw_cpgf`.
2. **Transformação (`2_transformar.py`)**: quebra o CSV achatado em 4 tabelas Silver tipadas, trata datas, valores monetários e códigos especiais (ex.: CNPJ negativo vira NULL).
3. **Análise (`notebooks/3_analise.ipynb`)**: roda consultas SQL sobre a Silver, gera 15 gráficos em PNG e responde às perguntas de negócio e investigações.
4. **Gold**: cria uma tabela e uma VIEW com o resumo mensal por órgão superior.

## 4. Diagrama Entidade-Relacionamento (DER)

![DER da camada Silver](docs/der.png)

A camada Silver tem 4 tabelas:

- **`silver_orgao`** (PK: `cod_orgao`): cada órgão (ex.: Polícia Federal) pertence a um órgão superior (`cod_orgao_superior`, `nome_orgao_superior`).
- **`silver_unidade_gestora`** (PK: `cod_ug`, FK: `cod_orgao` → `silver_orgao`): cada unidade gestora pertence a exatamente um órgão (relação 1:N de órgão para unidades gestoras).
- **`silver_favorecido`** (PK: `cod_favorecido`): empresa (PJ) ou pessoa (PF) que recebeu o pagamento.
- **`silver_transacao`** (PK: `id_transacao`, FK: `cod_ug` → `silver_unidade_gestora`, FK: `cod_favorecido` → `silver_favorecido`): cada linha do extrato do cartão.

Relacionamentos importantes:
- Órgão → Unidade gestora é **1:N** (um órgão tem várias unidades gestoras; cada unidade tem um órgão).
- Unidade gestora → Transação é **1:N** (uma unidade gera várias transações).
- Favorecido → Transação é **1:N** (um favorecido pode receber várias transações).
- Órgão × Favorecido é **N:N** indireto: um órgão faz transações para vários favorecidos, e um favorecido recebe de vários órgãos. Não há tabela direta entre eles; a relação só existe através da tabela `silver_transacao`.

## 5. Como executar

Você precisa do **MySQL 8.0** rodando e do **Python 3** com as dependências instaladas. Não é necessário informar senha no código: ela fica no arquivo `.env` (que não é versionado).

### 1. Prepare o ambiente

Crie e ative o ambiente virtual:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure as credenciais

Copie `.env.example` para `.env` e preencha com os seus dados do MySQL:

```powershell
copy .env.example .env
```

Abra o `.env` e preencha `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD` e `MYSQL_DATABASE`. Não coloque aspas nem espaços ao redor do `=`. **O `.env` nunca sobe para o Git.**

### 3. Crie o banco e as tabelas Silver

Abra o MySQL Workbench (ou qualquer cliente MySQL), rode o script `sql/0_criar_banco.sql`. Ele cria o banco `cartao_corporativo`, as tabelas Raw e Silver e a tabela de log.

### 4. Carregue os dados

Rode os scripts de pipeline em ordem:

```powershell
python scripts/1_extrair.py
python scripts/2_transformar.py
```

Isso baixa os CSVs do Google Drive e popula as tabelas Silver.

### 5. Rode a análise principal

Abra o notebook `notebooks/3_analise.ipynb` no VS Code ou Jupyter e execute as células de cima para baixo (`Shift + Enter`). Ele se conecta ao MySQL usando o `.env`, cria a VIEW `vw_transacao_completa`, responde a todas as perguntas e investigações e salva os gráficos na pasta `graficos/`.

Ao final, o notebook cria a tabela Gold `gold_gasto_orgao_mes` e a view `vw_gastos_orgao_mes`.

## 6. Principais insights

A seguir, os achados mais importantes, sempre com números retirados das tabelas do notebook.

### O gasto cresce durante o ano e explode em dezembro

O cartão movimentou **R$ 122,3 milhões** em 2025, em **160.799 transações**. O gasto sobe a cada trimestre: **R$ 17,4 milhões** no 1º trimestre, **R$ 28,6 milhões** no 2º, **R$ 32,4 milhões** no 3º e **R$ 43,8 milhões** no 4º. Dezembro sozinho foi o mês mais caro: **R$ 19,5 milhões** (21.891 transações), contra **R$ 12,6 milhões** em novembro.

![Gasto mensal com o cartão corporativo (exemplo)](graficos/p00_exemplo_gasto_mensal.png)

### Quem gasta mais

A **Polícia Federal lidera com folga**: **31.819 transações** e **R$ 33,4 milhões** (27,3% do total anual). Em seguida vêm a Presidência da República (11.541 transações, R$ 22,6 milhões) e o Comando do Exército (15.480 transações, R$ 10,8 milhões).

![Top 10 órgãos que mais gastaram](graficos/p04_top10_orgaos.png)

Entre os órgãos superiores, o **Ministério da Justiça e Segurança Pública** gasta mais (**R$ 35,1 milhões** em 68 unidades gestoras), seguido pela Presidência da República (**R$ 23,1 milhões** em apenas 9 unidades) e pelo Ministério da Defesa (**R$ 19,6 milhões** em 382 unidades). Ter mais unidades gestoras não significa gastar mais.

### Para quem vai o dinheiro (e o que falta saber)

Das 160.799 transações, **94.790 foram para empresas (PJ, R$ 50,5 milhões)** e **6.094 para pessoas físicas (R$ 5,0 milhões)**. O ponto mais grave para a transparência: **59.915 transações não têm favorecido identificado**, somando **R$ 66,8 milhões** — ou seja, **54,6% de todo o gasto do ano não permite saber quem recebeu o dinheiro**.

![Para quem o dinheiro foi enviado](graficos/p07_tipo_favorecido.png)

A empresa que mais recebeu foi a **PAGAR.ME S.A.** (intermediadora de pagamento): **R$ 607.153,74** em 631 vendas para 95 órgãos. Duas das 10 líderes têm mais de 100 filiais cadastradas: **KALUNGA S.A. (145 filiais)** e **SENDAS Distribuidora (111 filiais)**.

### O sigilo concentra o gasto

Das R$ 122,3 milhões do ano, **R$ 50,6 milhões (41,4%) são sigilosos**, em 38.663 transações. O sigilo concentra-se na **Polícia Federal (R$ 26,3 milhões, 78,7% do seu gasto)** e na **Presidência da República (R$ 22,4 milhões, 99,4% do seu gasto)**. Juntas, essas duas respondem por cerca de 96% de tudo o que é sigiloso.

![Gasto sigiloso no cartão corporativo](graficos/p13_gasto_sigiloso.png)

### Dinheiro vivo é o mais difícil de rastrear

O **IBGE é o órgão que mais sacou**: **R$ 5,6 milhões**, o que corresponde a **63% do seu próprio gasto com o cartão** (R$ 8,8 milhões). Saques em dinheiro vivo não têm favorecido, então são quase impossíveis de rastrear.

## 7. Transparência: o que dá e o que não dá para fiscalizar

O cidadão **não consegue fiscalizar a maior parte do gasto do cartão**. Nas **38.663 transações sigilosas** não há **data**, **favorecido** nem **portador** preenchidos (três campos zerados). Além disso, o valor **R$ 1.000,00** repete sozinho **27.961 vezes** entre as sigilosas. Somando saques, compras sem favorecido e sigilo, **R$ 66,8 milhões (54,6% do total anual) não têm favorecido identificado**.

Isso é um **ponto de atenção**, não uma prova de irregularidade: o sigilo pode ser legal em casos de segurança e investigação. No entanto, os dados, por si só, não permitem fiscalização plena. Qualquer gasto deveria ter, pelo menos, data, favorecido e portador preenchidos — com controle de acesso para as partes sensíveis — para que a sociedade pudesse acompanhar onde o dinheiro foi parar.

## 8. Limitações e melhorias futuras

- A base não informa o **objeto da compra** (o que foi comprado) nem o **fornecedor final** por trás das intermediadoras de pagamento, então os dados apontam pontos de atenção, mas não provam irregularidade nem permitem acusar ninguém.
- Nem todos os órgãos têm dados para todos os meses; fevereiro, por exemplo, tem bem menos transações (2.455 contra 10.796 em janeiro), possivelmente por liberação orçamentária de início de exercício — hipótese que os dados não confirmam.
- Com mais tempo, valeria cruzar essas informações com o Portal da Transparência e com contratos públicos para verificar se os favorecidos realmente entregaram o que foi pago.
- A tabela Gold (`gold_gasto_orgao_mes`) é uma "foto" dos dados no momento da criação; para dashboards sempre atualizados, use a VIEW `vw_gastos_orgao_mes`, que recalcula a cada consulta.

# Dashboard de Performance de Corretores de Imóveis

[English](README.md) | **Português**

Dashboard em Streamlit que acompanha o desempenho dos corretores de imóveis no atendimento a potenciais compradores de uma loteadora. Lê os dados diretamente do PostgreSQL e mostra volume, conversão, qualidade dos leads e avaliações do atendimento.

## Visão geral

Uma loteadora vende por meio de uma rede de corretores. Os gestores comerciais precisam saber:

- quais corretores e empreendimentos geram mais atendimentos
- quantos desses atendimentos viram compra do primeiro lote
- qual é o nível de interesse dos leads
- como os clientes avaliam o atendimento recebido

O dashboard transforma os registros de atendimento guardados em uma tabela PostgreSQL em uma visão de desempenho filtrável e quase em tempo real. O público-alvo são gestores comerciais e a liderança de vendas. A interface está em português do Brasil.

## Principais funcionalidades

**Barra lateral**
- Filtros por período, empreendimento e corretor.
- Um botão "Atualizar Dados Agora", que limpa o cache e recarrega os dados. Fora isso, os dados ficam em cache por 15 segundos.

**Linha de KPIs**
| KPI | Definição |
|---|---|
| Total de atendimentos | Número de registros no período filtrado |
| Conversões | Registros em que o cliente comprou o primeiro lote, com a taxa de conversão (%) |
| Interesse alto | Leads classificados com interesse alto, com sua participação (%) |
| Média de avaliação (1–5) | Média das notas de atendimento considerando só os atendimentos avaliados (nota 0, sem avaliação, fica de fora), com o número de avaliações |
| Corretor destaque | Corretor com mais atendimentos no período filtrado |

**Gráficos (Plotly)**
- Atendimentos por empreendimento (barras)
- Top 10 corretores por volume de atendimentos (barras horizontais)
- Distribuição por nível de interesse (rosca)
- Compras vs. não compras por nível de interesse (barras agrupadas)

**Dados brutos**
- Uma tabela expansível com os registros filtrados, ordenados do mais recente para o mais antigo.
- Exportação para CSV com um clique.

**Estilo**
- CSS próprio em uma paleta verde, alinhada à identidade visual da loteadora.

## Stack tecnológica

- **Python**, **Streamlit**
- **pandas** para transformação e KPIs, **Plotly Express** para os gráficos
- **PostgreSQL** via **psycopg2**
- **python-dotenv** para a configuração local

## Modelo de dados

A aplicação lê uma única tabela, `atendimentos`:

| Coluna | Significado | Tratamento na aplicação |
|---|---|---|
| `id` | ID do registro | |
| `data_hora` | Data e hora do atendimento | Convertida para datetime; alimenta o filtro de período |
| `nome` | Nome do cliente | Exibido apenas na tabela de dados brutos |
| `nome_corretor` | Corretor | Valores ausentes viram "Não Informado/Orgânico" |
| `cidade` | Cidade do cliente | Apenas na tabela de dados brutos |
| `loteamento` | Empreendimento (loteamento) | Valores ausentes viram "Não Informado" |
| `comprou_1o_lote` | Comprou o primeiro lote (`Sim`/`Não`) | Valores ausentes viram `Não`; `Sim` conta como conversão |
| `nivel_interesse` | Nível de interesse (ex.: `Alto`) | Valores ausentes viram "Não Classificado" |
| `foi_atendido` | Se o cliente foi atendido | Apenas na tabela de dados brutos |
| `nota_atendimento` | Nota do atendimento, de 1 a 5 | Convertida para número; valores ausentes viram 0 (sem avaliação) |

## Estrutura do projeto

```
App_Corrretores_KPIs.py   # A aplicação Streamlit: carga de dados, filtros, KPIs, gráficos, exportação
requirements.txt
```

## Como executar

Requisitos: Python 3 e acesso de rede a um banco PostgreSQL que tenha a tabela `atendimentos`.

```bash
git clone https://github.com/anielloheronville/App_Dashboard_Performance.git
cd App_Dashboard_Performance
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Defina a variável de ambiente `DATABASE_URL` com uma string de conexão PostgreSQL. Você também pode colocá-la em um arquivo `.env` local; se ele não existir, a aplicação procura um `.env.txt`. Depois, execute:

```bash
streamlit run App_Corrretores_KPIs.py     # http://localhost:8501
```

Se a `DATABASE_URL` não estiver definida ou a consulta falhar, a aplicação mostra uma mensagem de erro e nenhum KPI.

## Dados

- Este repositório **não inclui dados** nem o esquema do banco.
- O dashboard apenas lê uma tabela `atendimentos` já existente. Ele não cria nem popula a tabela; os registros são capturados fora deste repositório.
- A tabela contém informações de clientes e corretores, por isso deve ser tratada como confidencial.

## Limitações e próximos passos

- **Não dá para testar sem o banco.** Sem acesso ao banco de produção, não é possível demonstrar a aplicação. Um script de esquema e uma base sintética de exemplo resolveriam isso.
- **Sem autenticação.** A tabela de dados brutos e a exportação CSV incluem nomes de clientes. É preciso um login, ou mascarar essas colunas, antes de compartilhar o dashboard de forma ampla.
- **"Corretor destaque" mede só volume.** O ranking usa o número de atendimentos, e não conversões nem avaliações. Um ranking ponderado por conversão seria mais justo.
- **Filtro de data frágil.** Ele espera uma data inicial e uma final; enquanto só uma data está selecionada, a aplicação gera erro.
- **Consultas à tabela inteira.** Cada atualização carrega a tabela completa e filtra no pandas. Levar os filtros para o SQL ajudaria quando o volume crescer.
- **Dependências soltas.** O `requirements.txt` não fixa versões, lista o `psycopg2-binary` duas vezes e inclui Flask e gunicorn, que esta aplicação não usa.
- **Sem testes automatizados.**

## Autor

[anielloheronville](https://github.com/anielloheronville) no GitHub

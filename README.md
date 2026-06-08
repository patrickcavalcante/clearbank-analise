# ClearBank - Pipeline de Analytics & Compliance

Este projeto consiste no desenvolvimento de um pipeline de dados robusto de ponta a ponta (ETL) utilizando **Python**, projetado para resolver os problemas operacionais da fintech **ClearBank**. O sistema realiza a extração de históricos mensais de transações corrompidos, higieniza as inconsistências estruturais através de validações rígidas, executa auditorias de conformidade (*compliance*) e exporta relatórios gerenciais consolidados em formatos estruturados e visuais.

---

## 📌 Arquitetura e Fluxo do Projeto

O core da aplicação foi construído seguindo o princípio da **responsabilidade única (SRP)**, dividindo-se em um pipeline composto por camadas isoladas:

1. **Extraction (Leitura CSV)**: Carregamento defensivo com `csv.DictReader`, blindado contra falhas de arquivos inexistentes (`FileNotFoundError`).
2. **Transformation (Higienização)**: Processamento e descarte silencioso de registros com anomalias críticas (IDs inválidos, datas fora de padrão ou valores negativos).
3. **Analytics & Compliance (Agrupamento)**: Agregação temporal (`AAAA-MM`), mapeamento de extremos cronológicos e gatilho de monitoramento para transações que violam regras de prevenção de fraudes (acima de R$ 10.000,00).
4. **Loading (Carga/Persistência)**: Geração de arquivo estruturado `relatorio.json` e renderização em terminal com máscaras monetárias locais brasileira (`R$`).

---

## 📂 Estrutura do Repositório

```text
clearbank-analise/
├── transacoes.csv          # Massa de dados brutos com registros para testes
├── desafio-final.ipynb     # Notebook principal com o pipeline nativo e blocos didáticos
├── analise_pandas.py       # (Opcional) Script espelho utilizando a biblioteca Pandas
├── grafico.png             # (Opcional) Gráfico executivo com a performance dos saldos mensais
└── README.md               # Documentação técnica do projeto
```

## 🛠️ Pré-requisitos e Instalação
Para executar a solução principal utilizando apenas a biblioteca padrão do Python, nenhuma instalação externa é necessária (Python 3.10+).

Caso queira executar os módulos opcionais analíticos (Pandas e Matplotlib) no seu ambiente local, instale as dependências executando o comando abaixo no terminal:

pip install pandas matplotlib

## 📊 Estrutura de Dados Esperada (transacoes.csv)
O pipeline espera um arquivo separado por vírgulas contendo as seguintes colunas:

Coluna,Tipo Esperado,Regra de Validação / Descrição

```text 
id,Inteiro,Identificador único da transação (Não nulo/Não vazio)
data,Texto,Data formatada estritamente em AAAA-MM-DD
cliente_id,Texto,Código identificador do cliente (Não pode ser vazio)
tipo,Texto,Domínio estrito: credito ou debito
valor,Decimal,Valor monetário da operação (Deve ser estritamente maior que 0)
descricao,Texto,Descrição livre da operação comercial
categoria,Texto,"Segmentação do gasto (Ex: salario, compra, transporte)"
```

## 🚀 Como Executar o Projeto
Certifique-se de que o arquivo transacoes.csv está preenchido e localizado na raiz do projeto.

Abra o arquivo desafio-final.ipynb em seu ambiente de preferência (VS Code Jupyter Extension ou Google Colab).

Selecione o kernel correto do seu ambiente Python instalado.

Execute as células sequencialmente de cima para baixo (Run All).

## 📈 Resultados Gerados
1. Relatório Estruturado (relatorio.json)
Ao final do processamento, o pipeline consolida os KPIs mensais e metadados de auditoria gerando o arquivo relatorio.json:

```text 
{
    "gerado_em": "2026-06-08",
    "total_transacoes_validas": 350,
    "total_transacoes_invalidas": 6,
    "periodo_analisado": {
        "mais_antiga": "2026-01-01",
        "mais_recente": "2026-11-28",
        "dias_de_intervalo": 331
    },
    "resumo_mensal": {
        "2026-01": {
            "quantidade": 32,
            "total_credito": 14200.00,
            "total_debito": 8450.30,
            "saldo": 5749.70,
            "media": 707.82,
            "maior_valor": 4500.00,
            "menor_valor": 15.00
        }
    },
    "transacoes_suspeitas": [
        {
            "id": 142,
            "cliente_id": "CLI003",
            "data": "2026-05-15",
            "valor": 15500.0
        }
    ]
}
```

##  Visão Executiva Visual (grafico.png)
Implementado via matplotlib, o gráfico de barras mapeia o saldo líquido mensal dinamicamente. Ele altera a paleta de cores de forma inteligente para destacar cenários operacionais: meses com superávit são coloridos em verde e meses com déficit em vermelho.
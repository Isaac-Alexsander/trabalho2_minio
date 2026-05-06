# 🚀 Projeto Pipeline Delta Lake - Trabalho 2

Bem-vindo à documentação técnica do pipeline de dados desenvolvido para a 5ª fase de Engenharia de Software (SATC). Este projeto demonstra a implementação prática de uma arquitetura Medalhão utilizando Apache Spark e Delta Lake.

---

## 🏗️ Arquitetura do Fluxo de Dados

O pipeline foi desenhado para garantir a integridade e a rastreabilidade do dado desde a sua origem até a camada de consumo.

1.  **Extração**: Simulação de dados provenientes de um banco SQL Server.
2.  **Landing Zone (Raw)**: Armazenamento bruto em formato CSV para conformidade e histórico.
3.  **Camada Bronze (Trusted)**: Transformação dos dados para o formato **Delta Lake**, permitindo operações ACID e versionamento.

!!! info "Conceito Chave"
    A grande diferença deste projeto é a transição de arquivos estáticos (CSV) para tabelas inteligentes (Delta), que suportam atualizações e deleções de registros individuais diretamente no Data Lake.

---

## 🛠️ Implementação Técnica

### 1. Extração para Landing Zone
Nesta etapa, o Spark realiza a leitura do banco de dados e persiste os dados em CSV no MinIO.

**Evidência de Armazenamento:**
![Landing Zone no MinIO](img/minio_landing.png)

### 2. Processamento Camada Bronze (Delta Lake)
Conversão dos arquivos CSV para o formato Delta. Abaixo, o trecho principal da lógica utilizada no PySpark:

\`\`\`python
# Exemplo de conversão para Delta Lake
df_landing.write \\
    .format("delta") \\
    .mode("overwrite") \\
    .save("../data_lake/bronze/vendas_v1")
\`\`\`

---

## ⚡ Operações DML Realizadas
Validamos a robustez da Camada Bronze executando manipulações de dados que seriam impossíveis em arquivos CSV comuns:

| Operação | Descrição | Status |
| :--- | :--- | :--- |
| **Insert** | Adição de novos produtos (ex: Headset Gamer) | ✅ Sucesso |
| **Update** | Reajuste de preços de acessórios (Mouse) | ✅ Sucesso |
| **Delete** | Limpeza de registros obsoletos | ✅ Sucesso |

**Resultado do Processamento:**
![Tabela Final Delta](img/resultado_delta.png)

---

## 📊 Análise: Tabelas Gerenciadas vs. Externas

Durante a defesa do trabalho, discutiremos a escolha por **Tabelas Externas (Não Gerenciadas)**.

* **Vantagem**: Os dados permanecem no diretório mesmo se a tabela for excluída no catálogo do Spark.
* **Segurança**: Maior controle sobre o ciclo de vida do dado físico no Data Lake.

!!! tip "Dica de Apresentação"
    Enfatize que a Camada Bronze é o "alicerce" do Data Lakehouse, onde os dados ganham estrutura, tipagem e confiabilidade para as camadas superiores (Silver/Gold).

---
**Desenvolvido por:** Isaac Alexsander Pereira Pessoa  
**Professor:** J. L. Silva  
**Disciplina:** Engenharia de Dados
EOF
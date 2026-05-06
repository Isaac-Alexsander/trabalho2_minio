🚀 Como Executar
Clone o repositório.

Certifique-se de que os containers do Docker (SQL Server e MinIO) estão ativos.

Instale as dependências: pip install -r requirements.txt.

Execute o notebook pipeline_vendas.ipynb célula a célula.

📝 Conclusões Técnicas
Este trabalho demonstra a superioridade do Delta Lake sobre formatos de arquivos tradicionais (como CSV), permitindo governança de dados, versionamento (Time Travel) e manipulação de registros individuais sem a necessidade de reescrever todo o dataset.

Desenvolvido por: Isaac Alexsander Pereira Pessoa
Instituição: SATC - Engenharia de Software (5ª Fase)
"""

Conteúdo do mkdocs.yml
mkdocs_yml_content = """site_name: Pipeline Delta Lake - Trabalho 2
theme:
name: material
palette:
scheme: slate
primary: indigo

nav:

Home: index.md

Arquitetura: index.md#arquitetura

Tecnologias: index.md#tecnologias

markdown_extensions:

admonition

pymdownx.highlight:
anchor_linenums: true

pymdownx.inlinehilite

pymdownx.snippets

pymdownx.superfences
"""

Conteúdo do docs/index.md
index_md_content = """# Documentação do Projeto - Pipeline de Engenharia de Dados

Bem-vindo à documentação técnica do Trabalho 2. Este documento detalha a implementação do pipeline de dados utilizando a arquitetura Delta Lake.

🎯 Objetivos
O trabalho visa consolidar conhecimentos em:

Conectividade JDBC com Spark.

Manipulação de sistemas de arquivos distribuídos (S3/MinIO).

Implementação de tabelas Delta e operações DML em Data Lakes.

⚙️ Arquitetura Detalhada
1. Camada Landing (Bruta)
Nesta fase, os dados são extraídos "como estão" da origem. O uso do formato CSV permite que ferramentas externas leiam os dados facilmente, mas carece de performance e segurança.

Caminho: landing_zone/vendas_brutas

Formato: CSV

2. Camada Bronze (Delta)
Aqui ocorre a conversão para Delta Lake. Os dados ganham um log de transações (_delta_log), permitindo:

Transações ACID: Garantia de que escritas parciais não corrompam a tabela.

Schema Enforcement: Impede que dados com colunas erradas sejam inseridos.

🛠️ Comandos DML Realizados
Durante o desenvolvimento, validamos as seguintes operações na camada Bronze:

Update: Atualização de preços de produtos específicos.

Delete: Remoção de registros de testes ou vendas canceladas.

Insert (Append): Adição de novos registros sem processar a tabela inteira novamente.

📊 Análise: Tabelas Gerenciadas vs. Não Gerenciadas
No laboratório, optamos por Tabelas Não Gerenciadas (External).

Ao contrário das tabelas do SQL Server (Trabalho 1), onde o banco controla o arquivo físico, no nosso Data Lake o Spark controla apenas os metadados.

Isso permite que, caso a tabela seja excluída no Spark, os dados permaneçam seguros no MinIO/Sistema de Arquivos.

Documentação gerada para a disciplina de Engenharia de Dados.
"""

Escrita dos arquivos
with open("README.md", "w", encoding="utf-8") as f:
f.write(readme_content)

with open("mkdocs.yml", "w", encoding="utf-8") as f:
f.write(mkdocs_yml_content)

if not os.path.exists("docs"):
os.makedirs("docs")

with open("docs/index.md", "w", encoding="utf-8") as f:
f.write(index_md_content)

print("Arquivos README.md, mkdocs.yml e docs/index.md criados.")
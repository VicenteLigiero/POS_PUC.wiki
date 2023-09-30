# **PUC - MVP - Banco de Dados**

## _Visão_

### 1. Objetivo 
Contextualizar e descrever o problema, informar a solução, definindo o seu escopo e identificando as restrições que a limitam.

### 2. Referencias

### 3. Envolvidos
Cliente: Sociedade
Usuários: Cidadão
Desenvolvedor: Aluno
Gestor: Professor PUC

### 4. Usuários
Cidadão brasileiro

### 5. Visão Geral do Problema
Permitir ao cidadão brasileiro ter uma leitura clara e objetiva dos contratos firmados pelos entes públicos e divulgados no Portal da Transparência do Governo Federal.

### 6. Visão Geral do Ambiente Atual
Os dados estão disponíveis em formato texto o que dificulta a análise consolidada das informações contratuais, não permitindo assim ter uma visão de todo o cenário de contratação do Governo Federal na utilização dos recursos públicos.

### 7. Visão Geral da Solução Proposta
Foi proposta a utilização de infra estrutura da Microsoft Azure na Nuvem, com a implantação de Banco de Dados no Azure Synapse Analytics e Ingestão de dados via Pipeline do Data Factory, consumindo dados de um Containers de Dados do Azure Blob Storage e desenvolvimento de scripts em SQL para agregação dos dados, como repositório de desenvolvimento o uso do Git Hub.

### 8. Requisitos do Negócio
8.1 Funcionais
Disponibilizar os dados de Contratação e Licitação do Portal da Transparência.

Tabelas
Compras
Licitação
Item Compra

8.2 Não funcionais
N/A 
 
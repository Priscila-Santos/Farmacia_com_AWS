# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 11 de agosto de 2025  
Empresa: Farmácia Vitalis  
Responsável: Priscila Santos

## Sumário

- [Introdução](#introdução)
- [Descrição do Projeto](#descrição-do-projeto)  
  - [Etapa 1: Amazon S3 + CloudFront](#etapa-1-amazon-s3--cloudfront)  
  - [Etapa 2: AWS Lambda + Amazon API Gateway](#etapa-2-aws-lambda--amazon-api-gateway)  
  - [Etapa 3: Amazon DynamoDB](#etapa-3-amazon-dynamodb)
- [Diagrama de Arquitetura AWS](#diagrama-de-arquitetura-aws)
- [Explicação dos Componentes](#explicação-dos-componentes)
- [Conclusão](#conclusão)
- [Anexos](#anexos)  
  - [Banco de dados NoSQL](#banco-de-dados-nosql)  
  - [Infraestrutura como Código](#infraestrutura-como-código)  
  - [Protótipo de Interface](#protótipo-de-interface)  
  - [Diagrama de Arquitetura](#diagrama-de-arquitetura)  
  - [Planilha de Estimativa de Custos](#planilha-de-estimativa-de-custos)  
  - [Manual de Operação](#manual-de-operação)
- [Assinatura do Responsável](#assinatura-do-responsável)

---

## Introdução

Este relatório apresenta o processo de implementação de uma plataforma virtual para a Farmácia Vitalis, utilizando serviços AWS que visam alta disponibilidade, escalabilidade e redução de custos imediatos. O projeto foi conduzido por Priscila Souza e contempla a escolha de três serviços principais para compor toda a infraestrutura da aplicação.

---

## Descrição do Projeto

O projeto foi dividido em três etapas, cada uma enfocando um serviço AWS com objetivo de implementar funcionalidades críticas e otimizar custos.

### Etapa 1: Amazon S3 + CloudFront  
- Foco da ferramenta  
  - Armazenamento de conteúdo estático (imagens de produtos, documentos, CSS/JS) e distribuição global via CDN.  
- Caso de uso  
  - O site da farmácia e o portal de clientes são hospedados em bucket S3 com hosting estático. O CloudFront distribui esses ativos para reduzir latência e custo de transferência.

### Etapa 2: AWS Lambda + Amazon API Gateway  
- Foco da ferramenta  
  - Backend serverless para lógica de negócio: cadastro de clientes, consultas de estoque, processamento de pedidos.  
- Caso de uso  
  - Toda requisição HTTP chega no API Gateway, dispara funções Lambda escritas em Node.js ou Python. Não há servidores EC2 permanentes, reduzindo custo de infraestrutura ociosa.

### Etapa 3: Amazon DynamoDB  
- Foco da ferramenta  
  - Banco NoSQL totalmente gerenciado, sob demanda, para armazenar informações de produtos, usuários e pedidos.  
- Caso de uso  
  - Tabelas com chave primária simples e indexes secundários para consultas por categoria de produto e histórico de pedidos. Paga-se apenas pelas leituras e gravações efetivamente realizadas.

---

## 🧭 Diagrama de Arquitetura AWS — Farmácia Vitalis (Mermaid)

Esse diagrama representa uma aplicação web com autenticação, banco de dados, lógica de negócios e integração com serviços AWS. A arquitetura é **serverless**, escalável e econômica.

```mermaid
graph TD
  subgraph Cliente
    A[Navegador Web ou App Mobile]
  end

  subgraph Frontend
    B[Amazon S3 - Hospedagem do site]
    C[Amazon CloudFront - CDN]
  end

  subgraph Backend
    D[Amazon API Gateway]
    E[AWS Lambda - Funções de negócio]
    F[AWS Cognito - Autenticação]
  end

  subgraph Banco de Dados
    G[Amazon DynamoDB - Pedidos e Produtos]
  end

  subgraph Monitoramento
    H[Amazon CloudWatch - Logs e Métricas]
  end

  A --> C
  C --> B
  A --> D
  D --> E
  A --> F
  E --> G
  E --> H
```

---

## 🔍 Explicação dos Componentes

| Serviço               | Função                                                                 |
|-----------------------|------------------------------------------------------------------------|
| **Amazon S3**         | Hospeda os arquivos estáticos do site (HTML, CSS, JS, imagens)         |
| **CloudFront**        | Distribui o conteúdo com baixa latência e alta velocidade              |
| **API Gateway**       | Gerencia as requisições HTTP para o backend                            |
| **AWS Lambda**        | Executa a lógica de negócio (ex: adicionar ao carrinho, consultar pedidos) |
| **Amazon Cognito**    | Gerencia login, cadastro e autenticação de usuários                    |
| **DynamoDB**          | Armazena dados de produtos, pedidos e usuários                         |
| **CloudWatch**        | Monitora logs, erros e desempenho das funções Lambda                   |

---



## Conclusão

A implementação dos serviços Amazon S3, AWS Lambda, API Gateway e Amazon DynamoDB na Farmácia Vitalis deve resultar em:

- Redução de custos com servidores ociosos e licenças de banco de dados tradicionais.  
- Escalabilidade automática para suportar picos de acesso em promoções e lançamentos de produtos.  
- Alta disponibilidade e desempenho global garantidos pelo CloudFront.  
- Menor tempo de desenvolvimento e operação com infraestrutura serverless gerenciada pela AWS.

Recomenda-se manter o monitoramento via Amazon CloudWatch e explorar futuramente AWS Amplify para CI/CD e Amazon Cognito para autenticação de usuários.

---

## Anexos

1. Banco de dados NoSQL  
   - [Script de criação de tabelas DynamoDB](./src/db/dynamodb_schema.json)
      

2. Infraestrutura como Código  
   - [CloudFormation template completo](./src/infra/cloud_formation%20.yaml) 
     

3. Protótipo de Interface  
   - [Template do Projeto ](./src/assets/interface.png)
  

4. Diagrama de Arquitetura  
   - [Diagrama AWS](./src/assets/diagramaAWS.png)

5. Planilha de Estimativa de Custos  
   - [Simulação de custos mensais ](./src/assets/planilha.md)
      

6. Manual de Operação  
   - [Documento em PDF com procedimentos para deploy e rollback](./src/assets/Manual_de_Operação.pdf)

---

Assinatura do Responsável pelo Projeto:

Priscila Santos

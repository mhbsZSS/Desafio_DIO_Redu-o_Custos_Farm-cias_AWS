# Relatório de Implementação de Serviços AWS ☁️

**Empresa:** Abstergo Industries 

**Data:** 14/12/2025  
**Responsável:** Marcio Hernani  

---

## 1. Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por Marcio Hernani. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos imediatos, modernizando a infraestrutura legada que mantinha servidores ociosos e armazenamento ineficiente.

## 2. Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos voltados para a otimização de recursos (FinOps).

### Etapa 1: Armazenamento Inteligente
- **Nome da ferramenta:** Amazon S3 Intelligent-Tiering
- **Foco da ferramenta:** Otimização automática de custos de armazenamento.
- **Descrição de caso de uso:** A farmácia armazena terabytes de imagens de receitas digitalizadas e notas fiscais antigas (compliance) que raramente são acessadas após 30 dias. Com o **S3 Intelligent-Tiering**, esses arquivos são movidos automaticamente para camadas de acesso frequente ou infrequente conforme o uso real, reduzindo o custo de armazenamento em até 40% sem intervenção manual.

### Etapa 2: Elasticidade Computacional
- **Nome da ferramenta:** Amazon EC2 Auto Scaling
- **Foco da ferramenta:** Elasticidade e eliminação de capacidade ociosa.
- **Descrição de caso de uso:** O e-commerce da Abstergo Industries mantinha 10 servidores ligados 24 horas por dia para suportar picos. Com o **Auto Scaling**, configuramos o sistema para manter apenas 2 servidores na madrugada (baixo tráfego) e escalar automaticamente para 10 ou mais apenas durante horários de pico. Isso elimina o custo de "ociosidade".

### Etapa 3: Computação Serverless
- **Nome da ferramenta:** AWS Lambda
- **Foco da ferramenta:** Computação sob demanda (pagamento por execução).
- **Descrição de caso de uso:** Substituição do servidor dedicado que rodava scripts de verificação de estoque e relatórios de fechamento. Ao migrar para o **AWS Lambda**, a empresa deixa de pagar por uma instância EC2 ligada o tempo todo e passa a pagar apenas pelos milissegundos que o código leva para rodar.

---

## 3. Conclusão

A implementação de ferramentas na empresa **Abstergo Industries** tem como resultado esperado a **redução de cerca de 30% a 50% nos custos mensais de infraestrutura**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como *Spot Instances*, para otimizar ainda mais os processos.

---

## 📂 Anexos

### Anexo 1: Estimativa de Custos Mensal (Simulação)

| Serviço / Recurso | Custo Mensal (Legado) | Custo Mensal (Novo - AWS) | Economia Estimada | Detalhes |
| :--- | :--- | :--- | :--- | :--- |
| **Armazenamento** | US$ 230,00 | US$ 145,00 | **~37%** | Migração para S3 Tiering |
| **Servidores Web** | US$ 750,00 | US$ 320,00 | **~57%** | Uso de Auto Scaling |
| **Scripts Backend** | US$ 75,00 | US$ 5,00 | **~93%** | Migração para Lambda |
| **TOTAL** | **US$ 1.055,00** | **US$ 470,00** | **US$ 585,00** | **Economia Total** |

### Anexo 2: Diagrama da Arquitetura Proposta

```mermaid
graph TD
    User((Cliente)) -->|Acessa Site| ALB(Load Balancer)
    ALB --> ASG{Auto Scaling Group}
    ASG -->|Mantém 2 a 10 instâncias| EC2[Servidores Web EC2]
    EC2 -->|Salva Receitas| S3[("Amazon S3<br/>Intelligent-Tiering")]
    
    subgraph "Processamento Noturno (Serverless)"
    Event("EventBridge<br/>Agendamento") -->|Dispara 23:00| Lambda["AWS Lambda<br/>Script de Fechamento"]
    Lambda -->|Lê dados| DB[(Banco de Dados)]
    Lambda -->|Envia Relatório| Email(Gerente)
    end
```
### Anexo 3: Boas Práticas de Segurança e Custos (AWS Well-Architected)
- Otimização de Custos:

Uso de Tags de Alocação de Custos (CentroDeCusto: Farmacia-Digital).

Configuração de AWS Budgets para alertas de gastos acima de US$ 600,00.

- Segurança:

Princípio do Menor Privilégio: Funções Lambda com acesso restrito apenas ao necessário.

Criptografia: Dados sensíveis no S3 criptografados em repouso (SSE-S3).

---
Assinatura do Responsável pelo Projeto: 
Marcio Hernani
---

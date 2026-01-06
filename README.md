# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 06/01/2026
Empresa:
Responsável: Luís Gustavo Silva Dias

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa . O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos durante a transição do modelo de negócio para revenda.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos focados na redução de TCO (Custo Total de Propriedade). A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- **Amazon EC2 com Auto Scaling**
- **Foco da ferramenta:** Computação Flexível e Hospedagem de E-commerce/ERP
- **Descrição de caso de uso:** Substituição de servidores físicos fixos (que geram custos mesmo ociosos) por instâncias virtuais que escalam conforme a demanda. No modelo de revenda, o tráfego oscila muito. O Auto Scaling garante que a empresa pague apenas pela capacidade computacional necessária no momento, desligando máquinas automaticamente em horários de baixo movimento.

Etapa 2: 
- **Amazon S3 e S3 Glacier**
- **Foco da ferramenta:** Armazenamento de Arquivos e Compliance (Anvisa)
- **Descrição de caso de uso:** Armazenamento do catálogo de produtos e imagens no S3 Standard para acesso rápido, e migração automática de documentos regulatórios antigos (notas fiscais, laudos de lotes antigos) para o S3 Glacier. O Glacier custa uma fração do preço do armazenamento comum, ideal para dados que precisam ser guardados por lei (5-10 anos) mas raramente acessados, reduzindo drasticamente a conta de storage.

Etapa 3: 
- **AWS Lambda**
- **Foco da ferramenta:** Automação Serverless (Sem Servidor)
- **Descrição de caso de uso:** Automação do processamento de pedidos de revenda. Ao invés de manter um servidor ligado 24/7 esperando pedidos entrarem, o Lambda executa o código de processamento apenas quando uma venda ocorre (gatilho). Isso zera o custo de infraestrutura nos momentos em que não há vendas sendo processadas.

## Conclusão
A implementação de ferramentas na empresa tem como esperado a **redução drástica de custos fixos operacionais (OPEX) e a eliminação da necessidade de renovação de hardware (CAPEX)**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.


Assinatura do Responsável pelo Projeto:

**Luís Gustavo Silva Dias**

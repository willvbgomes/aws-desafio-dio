# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 13 de março de 2026

**Empresa:** Abstergo Industries

**Responsável:** William

## Introdução

Este relatório apresenta o processo de implementação de serviços na empresa **Abstergo Industries**, realizado por **William**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar a estruturação de um hub de distribuição farmacêutico com foco em escalabilidade e diminuição de custos operacionais imediatos.

## Descrição do Projeto

O projeto de implementação de serviços foi dividido em 3 etapas, cada uma com seus objetivos específicos para transformar a Abstergo em um nó central de comunicação entre fornecedores e farmácias.

**Etapa 1:**

- **AWS Lambda**
- **Processamento de Dados Serverless**
- **Caso de Uso:** Como a Abstergo atua como um hub, ela recebe pedidos e atualizações de estoque de diversas farmácias em horários imprevisíveis. O Lambda permite processar essas requisições (integração de APIs) sem a necessidade de manter servidores ligados 24/7.
- **Redução de Custos:** Elimina o custo de ociosidade. Paga-se apenas pelo tempo de execução (milisegundos) de cada pedido processado.
- **Principal Ganho:** Escalabilidade automática para lidar com picos de demanda em períodos sazonais de venda de medicamentos.

**Etapa 2:**

- **Amazon SQS (Simple Queue Service)**
- **Desacoplamento de Mensageria**
- **Caso de Uso:** Para garantir que nenhuma ordem de compra seja perdida caso o sistema de uma farmácia parceira fique offline ou apresente lentidão, o SQS retém as mensagens de transação de forma segura até que o backend da Abstergo consiga processá-las.
- **Redução de Custos:** Reduz a necessidade de infraestruturas robustas e complexas de "retry" manual, diminuindo o custo de suporte técnico e falhas de transação.
- **Principal Ganho:** Resiliência e integridade dos dados, garantindo que o fluxo de distribuição entre o hub e os clientes finais nunca seja interrompido por falhas de conexão.

**Etapa 3:**

- **Amazon RDS (Relational Database Service) com instâncias Aurora Serverless**
- **Banco de Dados Relacional Gerenciado**
- **Caso de Uso:** Armazenamento de inventário, catálogos farmacêuticos e registros de vendas. O Aurora Serverless ajusta a capacidade do banco de dados automaticamente com base na carga de trabalho.
- **Redução de Custos:** Ajuste automático de performance (scaling up/down), evitando o pagamento por instâncias de banco de dados superdimensionadas durante a madrugada ou períodos de baixa atividade.
- **Principal Ganho:** Alta disponibilidade e backups automatizados, essenciais para a conformidade regulatória do setor farmacêutico.

## Conclusão

A implementação de serviços na empresa **Abstergo Industries** tem como esperado **a modernização da infraestrutura para um modelo 100% sob demanda e resiliente**, o que aumentará a eficiência na comunicação com farmácias parceiras e a produtividade da empresa. Recomenda-se a continuidade da utilização dos serviços implementados e a busca por novas tecnologias, como o AWS Step Functions, para orquestrar fluxos logísticos ainda mais complexos.

## Anexos

- Manual de integração de APIs para farmácias parceiras.
- Tabela de estimativa de economia mensal (Modelo Pay-as-you-go).
- Diagrama de arquitetura Serverless.

Assinatura do Responsável pelo Projeto:

**William**

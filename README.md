# Lab 14 - Lab 178 - Trabalhando com AWS Lambda

Documentação do laboratório prático **Trabalhando com AWS Lambda**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Objetivo

Realizar o deploy e a configuração de uma solução serverless baseada em AWS Lambda para extrair dados de vendas de um banco MariaDB/MySQL em uma instância Amazon EC2 e enviar relatórios diários por e-mail via Amazon SNS, utilizando parâmetros armazenados no AWS Systems Manager Parameter Store e agendamento no Amazon EventBridge.

## 2. Arquitetura e Fluxo da Solução

A solução opera de forma orientada a eventos seguindo seis etapas:

1. **Agendamento:** Uma regra do Amazon EventBridge (`salesAnalysisReportDailyTrigger`) aciona a função `salesAnalysisReport` diariamente de segunda a sábado.
2. **Orquestração:** A função `salesAnalysisReport` recupera os parâmetros de conexão no Parameter Store e invoca a função `salesAnalysisReportDataExtractor`.
3. **Extração de dados:** Conectada à `Cafe VPC`, a função `salesAnalysisReportDataExtractor` utiliza a Lambda Layer `pymysqlLibrary` para consultar os pedidos no banco `cafe_db` da instância EC2 LAMP.
4. **Retorno:** Os dados agregados de vendas são devolvidos para a função `salesAnalysisReport`.
5. **Publicação:** A função orquestradora formata o relatório e publica a mensagem no tópico `salesAnalysisReportTopic` do Amazon SNS.
6. **Entrega:** O tópico SNS envia o relatório por e-mail ao destinatário inscrito.

## 3. Etapas Realizadas

1. **Análise de IAM Roles:** Inspeção das permissões e relações de confiança das roles `salesAnalysisReportRole` (acesso a SNS, Parameter Store, CloudWatch Logs e invocação de Lambda) e `salesAnalysisReportDERole` (CloudWatch Logs e interfaces de rede na VPC).
2. **Criação de Lambda Layer e Função Extratora:** Upload do pacote `pymysql-v3.zip` na layer `pymysqlLibrary` (Python 3.10), criação da função `salesAnalysisReportDataExtractor`, importação do código (`salesAnalysisReportDataExtractor-v3.zip`) e configuração de rede na `Cafe VPC` (`Cafe Public Subnet 1` e `CafeSecurityGroup`).
3. **Testes e Solução de Problemas:** Execução do evento de teste `SARDETestEvent` com os parâmetros `/cafe/dbUrl`, `/cafe/dbName`, `/cafe/dbUser` e `/cafe/dbPassword`, diagnóstico de timeout de 3 segundos e liberação da porta `3306` (MySQL) no Security Group da instância EC2, seguida de registro de pedidos no site da cafeteria e validação do retorno `statusCode: 200`.
4. **Configuração do Amazon SNS:** Criação do tópico Standard `salesAnalysisReportTopic` (`SARTopic`) e confirmação da assinatura por e-mail.
5. **Deploy via AWS CLI e Agendamento:** Conexão à instância `CLI Host` via EC2 Instance Connect, configuração da AWS CLI, criação da função `salesAnalysisReport` via comando `aws lambda create-function`, definição da variável de ambiente `topicARN`, teste manual (`SARTestEvent`) com envio do e-mail `Daily Sales Analysis Report.` e configuração do trigger agendado no EventBridge.

## 4. Solução de Problemas

- **Problema:** Durante o primeiro teste da função `salesAnalysisReportDataExtractor`, a execução falhou com erro de tempo limite (`Task timed out after 3.00 seconds`), pois a função não conseguia estabelecer conexão com o banco de dados na instância EC2.
- **Solução:** Adição de regra de entrada (Inbound Rule) no Security Group da instância EC2 liberando o tráfego na porta TCP `3306` (MySQL) proveniente da função Lambda, permitindo a consulta ao banco `cafe_db`.
- **Observação:** No teste da função `salesAnalysisReport`, a segunda execução concluiu dentro do tempo limite padrão sem necessidade de alterar o timeout.

## 5. Evidências

### Funções Lambda criadas no ambiente
![Funções Lambda](images/01_lambda_functions_list.png)

### Teste da função extratora retornando dados de vendas
![Teste da função extratora](images/02_data_extractor_test_success.png)

### Trigger agendado configurado no Amazon EventBridge
![Trigger EventBridge](images/03_eventbridge_trigger_configured.png)

## 6. Serviços AWS Utilizados

- **AWS Lambda:** Execução de código serverless (`salesAnalysisReport` e `salesAnalysisReportDataExtractor`) e gerenciamento de dependências via Lambda Layers (`pymysqlLibrary`).
- **AWS IAM:** Controle de permissões de execução e acesso entre serviços por meio de IAM Roles.
- **AWS Systems Manager (Parameter Store):** Armazenamento seguro dos parâmetros de conexão do banco de dados.
- **Amazon EC2 e Amazon VPC:** Hospedagem do banco MariaDB/MySQL, instância `CLI Host` e configuração de Security Groups.
- **Amazon SNS:** Publicação e entrega do relatório de vendas por e-mail.
- **Amazon EventBridge e CloudWatch Logs:** Agendamento recorrente da execução e análise de logs de diagnóstico.

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-178-trabalhando-com-aws-lambda/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.

![](https://github.com/ttinonin/locadora-veiculos/blob/466f70f9da13e03af669c55cb532bc54608540d7/Casos%20de%20Uso/casos_de_uso.png)

## Documentação dos Casos de Uso

### UC01 - Realizar cadastro

| **Nome do Caso de Uso**  | Realizar cadastro |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Cliente |
| **Atores Secundários**  | Atendente |
| **Resumo**  | Esse caso de uso descreve as etapas percorridas pelo cliente para realizar o cadastro no sistema  |
| **Pré-Condições** |  |
| **Pós-Condições** |  |
| **Fluxo Principal** |  |
| **Ações do Ator** | **Ações do sistema** |
| 1. Informar documentos ao atendente |  |
|  | 2. Cadastrar dados pessoais do cliente |
|  | 3. Informar ao cliente o código de cadastro |

### UC02 - Realizar locação

| **Nome do Caso de Uso**  | Realizar locação |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Cliente |
| **Atores Secundários**  | Atendente, Time do pátio |
| **Resumo**  | Esse caso de uso descreve as etapas percorridas pelo cliente para realizar a locação de um veículo  |
| **Pré-Condições** | O cliente já deve estar cadastrado |
| **Pós-Condições** | O cliente deve pagar eventuais multas geradas pelo DETRAN |
| **Fluxo Principal** |  |
| **Ações do Ator** | **Ações do sistema** |
| 1. Informar código de cadastro |  |
|  | 2. Consultar cadastro de cliente |
|  | 3. Verificar a existência de locações pendentes |
|  | 4. Validar documentos do cliente |
| 5. Informar a categoria de veículo que deseja alugar |  |
|  | 6. Liberar cliente ao pátio |
|  | 7. Liberar veículo |
| **Restrições/Validações** | |
| 1. Só pode haver locação caso os documentos estejam validados |  |
| 2. Só pode haver locação caso não hajam locações pendentes |  |
| **Fluxo Alternativo** |  |
| **Ações do Ator** | **Ações do sistema** |
| 1. Realizar login no portal com seu código de cadastro |  |
| 2. Informar a categoria de veículo que deseja alugar |  |
| 3. Confirmar locação |  |
|  | 4. Avisar o time do pátio sobre a eventual retirada do veículo |
| 5. Após 4h retirar o veículo do pátio |  |
| **Fluxo de Exceção I - Documentos Irregulares** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |
| **Fluxo de Exceção II - Locações Pendentes** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |
| **Fluxo de Exceção III - Cliente não cadastrado** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |
| 2. Executar Caso de Uso Realizar Cadastro |  |

### UC03 - Recusar locação

| **Nome do Caso de Uso**  | Recusar locação |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Atendente |
| **Atores Secundários**  | Cliente |
| **Resumo**  | Esse caso de uso descreve as etapas percorridas pelo atendente para recusar a locação de um veículo  |
| **Pré-Condições** |  |
| **Pós-Condições** | O cliente deve ser instruído como prosseguir. |
| **Fluxo Principal** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Recusar locação |
|  | 2. Instruir o cliente aos próximos passos |

### UC04 - Verificar locações pendentes

| **Nome do Caso de Uso**  | Verificar locações pendentes |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Atendente |
| **Atores Secundários**  | Cliente |
| **Resumo**  | Esse caso de uso descreve as etapas percorridas pelo atendente para verificar locações de um cliente  |
| **Pré-Condições** | O cliente deve possuir um cadastro |
| **Pós-Condições** |  |
| **Fluxo Principal** |  |
| **Ações do Ator** | **Ações do sistema** |
| 1. Informar o código de cadastro |  |
|  | 2. Verificar existência de locações pendentes |
|  | 3. Prosseguir a locação do cliente |
| **Fluxo de Exceção - Locação Pendente** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |

### UC05 - Validar documentos

| **Nome do Caso de Uso**  | Validar documentos |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Atendente |
| **Atores Secundários**  | Cliente |
| **Resumo**  | Esse caso de uso descreve as etapas percorridas pelo atendente para verificar documentos de um cliente  |
| **Pré-Condições** | O cliente deve possuir um cadastro |
| **Pós-Condições** |  |
| **Fluxo Principal** |  |
| **Ações do Ator** | **Ações do sistema** |
| 1. Informar o código de cadastro |  |
|  | 2. Executar caso de uso Verificar locações pendentes |
|  | 3. Reconhecer os documentos do cliente  |
|  | 3. Prosseguir a locação do cliente |
| **Fluxo de Exceção - Documentos Irregulares** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |

### UC06 - Liberar cliente ao pátio

| **Nome do Caso de Uso**  | Liberar cliente ao pátio |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Atendente |
| **Atores Secundários**  | Cliente |
| **Resumo**  | Esse caso de uso descreve as etapas percorridas pelo atendente para liberar o cliente ao pátio |
| **Pré-Condições** | O cliente deve possuir um cadastro |
| **Pós-Condições** | O veículo deve ser liberado pelo time do pátio |
| **Fluxo Principal** |  |
| **Ações do Ator** | **Ações do sistema** |
| 1. Informar o código de cadastro |  |
|  | 2. Executar caso de uso Verificar locações pendentes |
|  | 3. Executar caso de uso Validar documentos |
|  | 3. Liberar cliente ao pátio |
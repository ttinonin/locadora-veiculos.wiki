![](https://github.com/ttinonin/locadora-veiculos/blob/466f70f9da13e03af669c55cb532bc54608540d7/Casos%20de%20Uso/casos_de_uso.png)

## Documentação dos Casos de Uso

| **Nome do Caso de Uso**  | Realizar locação |
| ------------- | ------------- |
| **Caso de Uso Geral**  |   |
| **Ator Principal**  | Cliente, Time do pátio |
| **Atores Secundários**  | Atendente |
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
| **Fluxo Alternativo I - Documentos Irregulares** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |
| **Fluxo Alternativo II - Locações Pendentes** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |
| **Fluxo Alternativo III - Cliente não cadastrado** |  |
| **Ações do Ator** | **Ações do sistema** |
|  | 1. Executar Caso de Uso Recusar Locação |
| 2. Executar Caso de Uso Realizar Cadastro |  |
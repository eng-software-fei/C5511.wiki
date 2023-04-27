<h3>CSU01 - Especificação de cadastramento de disponibilidade<h3>

Guilherme Bizon Jeronymo

|   |  Cadastramento de disponibilidade|
| ------------- | ------------- |
| Atores  | Guia/Sistema/Banco  |
| Súmario  | Adicionar disponibilidade ao banco de dados  |
| Pré-Condições| Não ter outra disponibilidade para a mesma data  |
| Pós-Condições  |  Registrar no sistema  |
| Ponto de Inclusão  | Não há ponto de inclusão  |
| Ponto de Extensão  |  Não há ponto de extensão   |

Fluxo Principal

1. Entrar no sistema.
2. Acessar a aba “Disponibilidades”.
3. Clicar no botão “Adicionar Período”.
4. Passar as informações solicitadas (Local de serviço, data de início, data de término e valor da diária).
5. Finalizar o registro com o botão “Confirmar”.
6. Guia é notificado que o cadastro foi realizado com sucesso.

<br>

Fluxo Alternativo

1. Entrar no sistema.
2. Acessar a aba “Disponibilidades”.
3. Clicar no botão “Adicionar Período”.
4. Passar as informações solicitadas (Local de serviço, data de início, data de término e valor da diária).
5. Finalizar o registro com o botão “Confirmar”.
6. Sistema nega a adição.
    * Já existir uma disponibilidade para a data informada.
7. Guia é notificado do erro.
8. Retorna para a tela de adição

<br>

<h3>CSU03 - Especificação do Processo de Reserva<h3>

Thomas Alexander Ulrich

|   | Reserva |
| ------------- | ------------- |
| Atores  | Guia/Cliente/Sistema/Banco  |
| Súmario  | Continuar o processo de reserva e pagamento do serviço  |
| Pré-Condições| Guia ter aceitado a oferta  |
| Pós-Condições  |  O início do serviço pelo guia  |
| Ponto de Inclusão  | Não há ponto de inclusão  |
| Ponto de Extensão  | Não há ponto de extensão  |

Fluxo Principal

1. O guia aceita a solicitação de serviço
2. É registrado no sistema a ordem de serviço
3. O cliente insere suas informações e realiza o pagamento
4. O banco confirma o pagamento e envia o dinheiro ao site
5. O sistema recebe o pagamento do serviço e registra a confirmação do serviço
6. Inicia o serviço. Caso de uso é encerrado.

<br>

Fluxo Alternativo

1. O guia aceita a solicitação de serviço
2. É registrado no sistema a ordem de serviço
3. O cliente insere suas informações e realiza o pagamento
4. O banco rejeita a transação por algum problema
   * O usuário não tem fundos o bastante
   * Não foi inserido o método de pagamento correto (Por exemplo cartão de débito)
   * Erro no sistema do banco 
5. O sistema mostrará ao usuário a mensagem de erro e dará a oportunidade de tentar novamente. Retorna ao passo 4.

<br>

<h3>CSU04 - Especificação Finalização Serviço<h3>

Victor Martins Gnidarxic

|   | Finalização Serviço |
| ------------- | ------------- |
| Atores  | Guia/Cliente/Sistema  |
| Súmario  | Realizar finalização do Serviço  |
| Pré-Condições| Cliente ter feito uma reserva com algum Guia  |
| Pós-Condições  | Guia ter recebido pagamento e proposta salva na base  |
| Ponto de Inclusão  | Não há ponto de inclusão  |
| Ponto de Extensão  | Não há ponto de extensão  |

Fluxo Principal

1. Guia envia a solicitação de encerramento do serviço.
2. O sistema recebe a solicitação do Guia e confirma com o Cliente do serviço se o mesmo foi encerrado.
3. O cliente confirma que o serviço foi finalizado.
4. O sistema realiza uma verificação para garantir que o serviço foi finalizado com sucesso por ambas as partes (Guia e Cliente).
5. Com a resposta positiva de ambas as partes, o sistema realiza a liberação de pagamento para o Guia contratado.
6. O sistema salva a proposta na base e o caso de uso é encerrado.


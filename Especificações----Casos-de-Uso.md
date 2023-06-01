<h3>CSU01 - Especificação de cadastramento de disponibilidade<h3>

Guilherme Bizon Jeronymo

|   |  Cadastramento de disponibilidade|
| ------------- | ------------- |
| Atores  | Guia/Sistema/Banco  |
| Sumário  | Adicionar disponibilidade ao banco de dados  |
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

Fluxo de Exceção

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

<h3> CSU02 | Especificação do Processo de Pré-reserva<h3>
<p>  Bruno Umeoka Higuti <p>

|   | Pré-reserva |
| ------------- | ------------- |
| Atores  | Guia/Cliente/Sistema  |
| Sumário  |Cliente realiza a data e local onde deseja ter um turista para guiá-lo e escolhe conforme o seu interesse  |
| Pré-Condições| Precisa ter  um guia no local e na data disponivel onde cliente filtrou|
| Pós-Condições  | Guia aceita a solicitação do cliente |
| Ponto de Inclusão  | Não há ponto de inclusão  |
| Ponto de Extensão  | Não há ponto de extensão  |

Fluxo Principal

1. Sistema solicita os dados referentes a viagem que o cliente deseja (local, data de início e data de término)
2. Cliente informa os dados da viagem que deseja realizar:

    * Cidade a ser visitada
    * Data de Início e data de término 

3. Sistema avalia os dados informados pelo cliente
4. Sistema filtra os guias compatíveis com os dados informados pelo cliente
5. Sistema exibe os guias compatíveis (Nome do guia, idade, especialidade e uma breve descrição de si e do seu conhecimento em determinada região)
6. Cliente seleciona o guia de interesse
7. Sistema exibe detalhes do guia selecionado
8. Cliente escolhe o guia de interesse
9. Notificação é enviada ao guia ao ser selecionado por um cliente (A solicitação fica em uma aba do sistema)
10. O cliente aguarda o guia aceitar ou recusar a sua solicitação. O caso de uso é encerrado

Fluxo Alternativo

11. Não há um guia disponível para o cliente no local e data da sua pesquisa

    * 3a1. Sistema mostra a seguinte mensagem ‘Não há guias disponíveis’ 
    * 3a2. Retorna ao passo 1 do fluxo principal

	
	

<br>

<h3>CSU03 - Especificação do Processo de Reserva<h3>

Thomas Alexander Ulrich

|   | Reserva |
| ------------- | ------------- |
| Atores  | Guia/Cliente/Sistema/Banco  |
| Sumário  | Continuar o processo de reserva e pagamento do serviço  |
| Pré-Condições| Guia ter aceitado a oferta  |
| Pós-Condições  |  O início do serviço pelo guia  |
| Ponto de Inclusão  | CSU02  - Pré-Reserva  |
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

1. O guia rejeita a solicitação de serviço
   * 1a1. O sistema notifica o cliente que sua solicitação foi rejeitada
   * 1a2. Retorna ao CSU02

<br>

Fluxo de Exceção

1. O guia aceita a solicitação de serviço
2. É registrado no sistema a ordem de serviço
3. O cliente insere suas informações e realiza o pagamento
4. O banco rejeita a transação por algum problema
   * O usuário não tem fundos o bastante
   * Não foi inserido o método de pagamento correto (Por exemplo cartão de débito)
   * Erro no sistema do banco 
5. O sistema mostrará ao usuário a mensagem de erro e dará a oportunidade de tentar novamente. Retorna ao passo 4.

<br>

### CSU04 - Especificação Finalização Serviço

Victor Martins Gnidarxic

|   | Finalização Serviço |
| ------------- | ------------- |
| Atores  | Guia/Cliente/Sistema  |
| sumário| Realizar finalização do Serviço  |
| Pré-Condições| Cliente ter feito uma reserva com algum Guia  |
| Pós-Condições  | Guia ter recebido pagamento e proposta salva na base  |
| Ponto de Inclusão  | Não há ponto de inclusão  |
| Ponto de Extensão  | Não há ponto de extensão  |

Fluxo Principal

1. Guia envia a solicitação de encerramento do serviço.

2. O sistema recebe a solicitação e verifica que o serviço preenchido existe.

3. Após a verificação, o sistema confirma com o Cliente do serviço se o mesmo foi encerrado.

4. O cliente confirma que o serviço foi finalizado.

5. O sistema realiza uma verificação para garantir que o serviço foi finalizado com sucesso por ambas as partes (Guia e Cliente).

6. Com a resposta positiva de ambas as partes, o sistema realiza a liberação de pagamento para o Guia contratado e notifica o mesmo.

7. O sistema salva a proposta na base e o caso de uso é encerrado.


Fluxo Alternativo

1.1.0 O Guia envia a solicitação de encerramento de um serviço incorretamente.

2.1.0 O sistema verifica que o serviço não existe.

2.1.1 O sistema notifica o Guia o ocorrido.

2.1.2 Retorna ao passo 1 do Fluxo Principal.

Fluxo de Exceção

4.1.0 O Cliente informa que o serviço não foi finalizado.

5.1.0 O Sistema verifica que o serviço não foi finalizado com sucesso por ambas as partes (Guia e Cliente).

5.1.1 Retorna passo 2.1.1 do Fluxo Alternativo.


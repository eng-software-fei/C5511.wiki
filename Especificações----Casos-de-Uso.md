<h3>CSU04 - Especificação Finalização Serviço - Victor Martins Gnidarxic<h3>

|   | Finalização Serviço |
| ------------- | ------------- |
| Atores  | Guia/Cliente/Sistema  |
| Súmario  | Realizar finalização do Serviço  |
| Pré-Condições| Cliente ter feito uma reserva com algum Guia  |
| Pós-Condições  | Guia ter recebido pagamento e proposta salva na base  |
| Ponto de Inclusão  | Não há ponto de inclusão  |
| Ponto de Extensão  | Não há ponto de extensão  |

<h3>Fluxo Principal<h3>


1. Guia envia a solicitação de encerramento do serviço.
2. Sistema recebe o pedido de encerramento e verifica com o cliente do serviço relacionado se o mesmo foi encerrado.
3. O cliente confirma que o serviço foi finalizado.
4. Para todos os casos o sistema faz uma verificação se o serviço foi finalizado com sucesso por ambas as partes (Guia e Cliente).
5. Com a resposta positiva de ambas as partes, o sistema realiza a liberação de pagamento para o Guia contratado.
6. O sistema salva a proposta na base e o caso de uso é encerrado.


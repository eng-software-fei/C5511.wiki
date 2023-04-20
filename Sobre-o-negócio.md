# MyGuide
 
## Software responsável por conectar o turistas com o guias
 Bem-vindo ao MyGuide, nosso software tem como objetivo conectar turistas a guias locais experientes! Com o aumento do turismo em todo o mundo, muitas vezes pode ser difícil encontrar informações confiáveis e autênticas sobre as atrações locais. É por isso que criamos uma plataforma que conecta turistas a guias que conhecem bem a cidade ou região que estão visitando. Com nosso software, os turistas podem encontrar guias locais qualificados e experientes em poucos cliques, para que possam explorar a cidade com confiança e conhecer os pontos turísticos, histórias e cultura local de uma forma mais autêntica e agradável.

## Turista
* O cliente tem várias formas de se logar com contas que ele já possui (Gmail/Email, Apple ID, Facebook, Instagram, etc.);
* Turista seleciona o guia de acordo com a localização, data e preço de sua preferência;
* Após a seleção, o guia é notificado sobre o serviço e deve confirmar o serviço;
* Após a confirmação do guia, o cliente deve fazer o pagamento do serviço;
* Um acordo pode ser feito entre o turista e o guia e relação aos detalhes da viagem, como por exemplo, ter presença de condução, tempo que o serviço será necessário, tipo de turismo, preço, etc;        
* O cliente ao final de sua viagem pode e escrever uma avaliação sobre a qualidade do serviço prestado.
	  

## Guia
* Define local, data e preço para prestar seu serviço;
* Sendo selecionado, o mesmo deve confirmar que irá prestar o serviço;
* Entra em contato com o Cliente e realiza serviço;
* Após o término da data do serviço contratado é realizado o pagamento do Guia;
* Conforme a avaliação de seus serviços, ele terá uma nota em seu perfil, composta do resultado das avaliações de seus clientes.

## Exceções
* Caso o guia não aceite o serviço, será enviado uma resposta para o cliente e o mesmo será redirecionado para a lista de guias de acordo com os filtros que ele selecionou.
 
## Fluxos BPMNs

BPMN - Guia registrando informações (Data, local e preço do serviço)

![image](https://user-images.githubusercontent.com/126208099/227801930-b9db59c2-0aec-43d3-878a-18fd076ca8dd.png)


BPMN - Contratação Cliente/Guia

![contratacaoGuiaeCliente](https://user-images.githubusercontent.com/126208099/233425880-9c97ae23-5205-4825-8ddb-403160935921.PNG)



BPMN - Término de serviço

![finalizacaoServico](https://user-images.githubusercontent.com/126208099/233426068-d78acf29-a6cb-402e-9869-2f8db547f1f7.PNG)



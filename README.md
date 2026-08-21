# jQuery Carousel

Outra versão da página de captação de clientes pra venda de carros: carrossel com Porsche, BMW e Ford no topo e, embaixo, um formulário pedindo nome, e-mail, telefone, endereço, CPF e CEP de quem tem interesse em comprar.

Esse projeto foi onde eu fui um pouco além do básico do exercício. Além do carrossel automático com Slick, escrevi minha própria validação de CPF (com o cálculo dos dígitos verificadores, não só checando se tinha 11 números) e fiz a máscara do telefone mudar sozinha entre fixo e celular dependendo da quantidade de dígitos digitados. Também integrei com a API do ViaCEP pra conferir se o CEP digitado existe de verdade, e coloquei uma borda vermelha nos campos que a pessoa preenche errado assim que ela sai do campo, pra dar um feedback na hora. Foi um bom exercício de misturar plugins prontos (Slick, jQuery Mask, jQuery Validate) com lógica própria em JavaScript.

Tecnologias e ferramentas: HTML, CSS, jQuery, Slick Carousel, jQuery Mask Plugin, jQuery Validate e a API ViaCEP.

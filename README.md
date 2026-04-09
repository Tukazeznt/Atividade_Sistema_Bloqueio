Este projeto apresenta um sistema de login simples desenvolvido em JavaScript com o objetivo de simular um processo básico de 
autenticação de usuários. O funcionamento ocorre por meio de caixas de diálogo, onde o usuário insere seu login e senha
utilizando o prompt do navegador, e recebe mensagens de retorno através de alertas.

O sistema possui uma base de dados interna composta por dez usuários, cada um contendo um login e uma senha previamente
definidos no código. Quando o programa é executado, ele solicita essas credenciais ao usuário e verifica se as informações
digitadas correspondem a algum dos registros existentes.

Para controlar o acesso, o sistema permite no máximo três tentativas. Caso o usuário informe dados incorretos, o número de
tentativas restantes é reduzido e uma mensagem de erro é exibida. Se o login e a senha estiverem corretos, o acesso é liberado
imediatamente. Caso contrário, ao atingir o limite de tentativas, o sistema é bloqueado e o usuário é orientado a procurar 
suporte.

Durante o processo, também é possível cancelar a operação a qualquer momento. Se isso acontecer, o sistema encerra a execução 
sem realizar novas verificações.

A lógica do programa é construída utilizando estruturas de repetição, condicionais e manipulação de arrays, especialmente
o método find, que é responsável por localizar um usuário correspondente às credenciais informadas.

Para executar o projeto, basta inserir o código em um arquivo HTML dentro da tag script e abrir o arquivo em um navegador.
O sistema funcionará diretamente na tela por meio das interações com o usuário.

Este projeto tem caráter educativo e não deve ser utilizado em aplicações reais, pois não possui mecanismos de segurança
adequados, como criptografia de senhas ou proteção de dados sensíveis.

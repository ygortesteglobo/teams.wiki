Olá! Bem vindo! =)

Este projeto tem por objetivo realizar o cadastro de times de futebol. O serviço criado é composto por 3 microserviços:

1. **Gerenciamento de Times**: Permite realizar o cadastro e consulta de clubes de futebol.
2. **Autenticação**: Permite garantir a identidade dos usuários que utilizarão o serviço.
3. **Autorização**: Realiza o controle de acesso dos usuários

PS: Veja todas as tecnologias cloud que usamos [aqui](https://github.com/ygortesteglobo/teams/wiki/Tecnologias-envolvidas)

### Gerenciamento de Times

Neste serviço utilizamos o DynamoDb da AWS como repositório dos dados. Possui uma API para realizar a consulta de armazenamento das informações relacionadas aos clubes de futebol.
Para maiores informações da API clique [aqui](https://github.com/ygortesteglobo/teams/wiki/API-de-consulta-e-armazenamento-de-clubes)

### Autenticação

A autenticação armazena os dados em memória. A senha armazenada é criptografada utilizando o algoritmo HMAC (RFC 2104) utilizando a função de hash SHA-1. Também expõe a funcionalidade de geração de token com base no usuário e senha que será utilizada nas requisições ao serviço de Gerenciamento de Times.

Para maiores informações da API clique [aqui](https://github.com/ygortesteglobo/teams/wiki/API-de-consulta-e-armazenamento-de-usuários)

PS: Não sou especialista em segurança, apenas estudei um pouco de criptografia para utilizar nesse teste. É bem interessante.

### Autorização

A autorização é algo que não tive tempo para fazer algo legal, então, apesar de existir como serviço ele diz que todo mundo tem acesso a tudo.
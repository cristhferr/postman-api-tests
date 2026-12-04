# Testes de API — Produtos

Coleção Postman para validar os endpoints de produtos da QA Automation Shop.

## Documentação da API

- [Swagger](https://northwind-test-platform.vercel.app/api-docs)  
- URL base: `https://northwind-test-platform.vercel.app/api/v1`

## Requisitos

- Postman instalado
- Acesso à API e um token válido, se exigido pela autenticação

## Configuração

1. Importe a coleção `Produtos` no Postman ou abra este repositório pelo recurso Native Git.
2. Selecione o ambiente `API`.
3. Configure `baseURL` com:
   `https://northwind-test-platform.vercel.app/api/v1`
4. Configure seu próprio token no Postman Vault e use-o na variável `bearer_token`.

Não inclua tokens ou credenciais reais neste repositório. Os segredos do Postman Vault são locais e cada pessoa deve configurar o próprio acesso.

## Executar os testes

Abra a coleção `Produtos` e execute uma requisição individual ou use o **Collection Runner** para rodar uma pasta ou a coleção inteira.

Alguns fluxos dependem de várias requisições em sequência — por exemplo, criar um produto, atualizá-lo e consultá-lo. Execute esses casos pelo Runner na ordem definida na coleção.

## Cobertura

A coleção contém cenários para:

- Listagem, paginação, filtros e ordenação
- Criação e validação de produtos
- Atualização completa com `PUT` e parcial com `PATCH`
- Exclusão e consulta do produto após a operação
Esta documentação fornece uma visão geral prática do Mock OPIN e como usá-lo - seja por meio do Conformance Suite, localmente ou por meio de testes diretos de API usando ferramentas como o Postman.

## O que é o Mock OPIN
O Mock OPIN é o transmissor de dados modelo do ecossistema do Open Insurance - é uma aplicação open source que simula um participante e seus usuários. Seu objetivo é oferecer uma implementação de referência padronizada que ajude os participantes do ecossistema a:

* Acelerar o desenvolvimento de aplicações compatíveis;
* Compreender os comportamentos de testes esperados no Conformance Suite;
* Eliminar barreiras técnicas por meio de uma ferramenta reutilizável e acessível.

Ao fornecer uma solução totalmente de código aberto e pré-configurada, o Mock OPIN pode ser integrado a pipelines internas para dar suporte a testes e desenvolvimentos, fortalecendo a garantia de qualidade em todo o ecossistema.

## Onde encontrar o Mock OPIN
O Mock OPIN está disponível como um projeto open source neste repositório e também está deployado para uso geral. O servidor Mock OPIN está devidamente registrado no Sandbox Directory, juntamente com informações essenciais para teste, como seu endpoint well-known e as URLs de recursos.

## Obtenção dos URIs do Mock OPIN
O Mock OPIN está registrado sob a organização OPEN INSURANCE BRASIL - PEERS, que tem os seguintes identificadores:

```
"OrganisationId": "4b75db2e-a0c0-4359-a077-684e88fa695c",
"OrganisationName": "OPEN INSURANCE BRASIL - PEERS",
```

Você pode procurá-lo no Diretório Sandbox usando seu `CustomerFriendlyName` ou seu `AuthorisationServerId`:

```
"CustomerFriendlyName": "Mock Insurance - sandbox",
"AuthorisationServerId": "2597c75c-01d4-414e-84ba-e61384c67382"
```
![image](https://github.com/user-attachments/assets/06e9a4fa-e88f-45a5-8400-0ef97ca4886d)

No Authorisation Server, é possível obter o endpoint well-known, registrado como “OpenID Discovery Document URI” e todos os recursos que o Mock OPIN suporta atualmente, conforme mostrado abaixo:
![image](https://github.com/user-attachments/assets/5d9d0a9e-0c6f-479e-a401-d8524c45d2df)

## Problemas e Dúvidas
Caso encontre algum problema ou tenha alguma dúvida sobre o uso do Mock OPIN, por favor, abra um ticket diretamente na seguinte página do GitLab: https://gitlab.com/raidiam-conformance/open-insurance/open-insurance-brasil/-/issues.
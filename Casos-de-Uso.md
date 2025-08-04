## O que é possível testar usando o Mock OPIN

O Mock OPIN permite que participantes do ecossistema Open Insurance Brasil testem fluxos baseados nos papéis técnicos definidos na regulamentação. Esses papéis são:

- **Iniciador:** responsável por realizar chamadas para obtenção de dados.
- **Transmissor:** responsável por disponibilizar e transmitir dados a outros participantes.

Atualmente, o Mock OPIN contempla apenas o papel de transmissor de dados. Abaixo, explicamos o que já pode ser testado e o que será possível em versões futuras.

### 1. Caso de Uso Disponível: Testar fluxo de iniciação usando o Mock OPIN como uma transmissora de dados

Hoje, o Mock OPIN simula uma instituição detentora de apólices de seguros. Isso permite que o participante teste seu papel de iniciador, realizando chamadas para consumir dados disponíveis pelo Mock.

**Exemplo de uso:**

> Um participante atua como iniciador e utiliza o Mock OPIN como instituição simulada detentora de apólices. Assim, é possível verificar como sua aplicação consome os dados de seguros disponibilizados pelo Mock OPIN.

Esse fluxo já está disponível atualmente e pode ser testado diretamente com o Mock OPIN. Para mais informações sobre quais APIs estão disponíveis para consulta e consumo de dados, acesse [APIs Disponíveis](https://github.com/br-openinsurance/MockOPIN/wiki/APIs-Dispon%C3%ADveis).

### 2. Caso de Uso Ainda Não Disponível: Testar fluxo de transmissão usando o Mock OPIN como uma iniciadora
Atualmente, o Mock OPIN ainda não implementa o papel de iniciadora. Essa funcionalidade está planejada para ser contemplada futuramente, com o lançamento do Mock TPP (Third Party Provider).

Enquanto isso, é possível usar o Motor de Conformidade para testar o fluxo de transmissão de dados de um participante. Os testes do Motor de Conformidade validam o envio de dados conforme as especificações técnicas do ecossistema. Consulte a [documentação oficial do Motor de Conformidade](https://gitlab.com/raidiam-conformance/open-insurance/open-insurance-brasil/-/wikis/Conformance-Suite-Phase-2-Tests#test-plan-execution) caso haja necessidade de apoio para realizar esses testes.

Desta forma, hoje, o Mock OPIN cobre o papel de transmissão e o Motor de Conformidade cobre o papel de iniciação/recepção. **A combinação dessas duas ferramentas viabiliza a validação dos dois papéis técnicos previstos pelo Open Insurance.**

## Próximos Passos

A equipe do Mock OPIN está desenvolvendo o **Mock TPP**, que permitirá simular também o papel de iniciador. Com isso, a ferramenta passará a cobrir os dois papéis técnicos definidos no ecossistema Open Insurance: **iniciador** e **transmissor**, viabilizando a simulação e teste completo dos mesmos.

O objetivo é oferecer uma solução completa e independente, eliminando a necessidade de ferramentas externas para testes de ponta a ponta.

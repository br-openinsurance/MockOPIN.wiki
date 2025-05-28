## O que é possível testar usando o Mock OPIN

O Mock OPIN permite que participantes do ecossistema Open Insurance Brasil testem fluxos baseados nos papéis técnicos definidos na regulamentação. Esses papéis são:

- **Iniciador:** responsável por realizar chamadas para obtenção de dados.
- **Transmissor:** responsável por disponibilizar e transmitir dados a outros participantes.

Atualmente, o Mock OPIN contempla apenas o papel de transmissor de dados. Abaixo, detalhamos o caso de uso possível hoje e o que está previsto para futuras versões da ferramenta.

### 1. Caso de Uso Disponível: Testar fluxo de iniciação usando o Mock OPIN como uma transmissora de dados

Hoje, o Mock OPIN simula uma instituição detentora de apólices de seguros. Isso permite que os participantes testem o papel de iniciador, realizando chamadas para consumir dados disponíveis pelo Mock.

**Exemplo de uso:**

> Um participante atua como iniciador e utiliza o Mock OPIN como instituição simulada detentora de apólices. Assim, é possível verificar como sua aplicação consome os dados de seguros disponibilizados.

Esse fluxo está disponível atualmente e pode ser testado diretamente com o Mock OPIN.

### 2. Caso de Uso Ainda Não Disponível: Testar fluxo de transmissão usando o Mock OPIN como uma iniciadora
O Mock OPIN ainda não implementa o papel de iniciadora. No entanto, essa funcionalidade está planejada para futuras versões da ferramenta.

Enquanto isso, o fluxo de transmissão de um participante pode ser testado por meio do Motor de Conformidade, que permite validar o envio de dados conforme as especificações do ecossistema. Assim, hoje, o Mock OPIN cobre o papel de transmissão e o Motor de Conformidade cobre o papel de iniciação/recepção. A combinação dessas duas ferramentas viabiliza a validação dos dois papéis técnicos previstos pelo Open Insurance. A expectativa é que, em breve, o Mock OPIN cubra os papéis de transmissão e iniciação, sem depender de ferramentas externas.

## Próximos Passos

A equipe responsável pelo Mock OPIN está trabalhando para ampliar a cobertura funcional da ferramenta. O objetivo é disponibilizar, em um único ambiente, os dois papéis técnicos — iniciador e transmissor — viabilizando a simulação e teste completo dos mesmos.

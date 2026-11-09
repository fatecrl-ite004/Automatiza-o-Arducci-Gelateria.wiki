# Arducci Gelateria e Açaiteria

Bem-vindo à Wiki do **Sistema de Automação e Gestão da Arducci**, desenvolvido como Trabalho de Conclusão de Curso (TCC).

Aqui estão organizados os documentos, requisitos, diagramas e arquivos do protótipo do projeto.

## Testar o sistema

- [Abrir versão Mobile](https://fatecrl-ite004.github.io/Automatiza-o-Arducci-Gelateria/prototipo-mobile-desktop/?device=mobile)
- [Abrir versão Tablet](https://fatecrl-ite004.github.io/Automatiza-o-Arducci-Gelateria/prototipo-mobile-desktop/?device=tablet)
- [Abrir versão Desktop](https://fatecrl-ite004.github.io/Automatiza-o-Arducci-Gelateria/prototipo-mobile-desktop/?device=desktop)

Pressione **Esc** para abrir os controles de apresentação.

## Organização do projeto

```text
Automatiza-o-Arducci-Gelateria/
├── README.md
├── docs/
│   ├── README.md
│   ├── requisitos/
│   ├── rastreabilidade/
│   ├── diagramas/
│   ├── casos-de-uso/
│   ├── modelagem/
│   └── arquitetura/
└── prototipo-mobile-desktop/
    ├── index.html
    ├── README.md
    ├── tela-*.html
    ├── admin-*.html
    ├── arquivos JavaScript e CSS
    ├── assets/
    ├── styles/
    └── vendor/
```

A estrutura de documentação acima considera a inclusão do pacote de documentação preparado para o projeto.

| Pasta ou arquivo | Conteúdo |
| --- | --- |
| `README.md` | Apresentação do TCC, objetivos, equipe e arquitetura planejada. |
| `docs/` | Documentação de engenharia de software. |
| `docs/requisitos/` | Requisitos funcionais e não funcionais. |
| `docs/rastreabilidade/` | Mapeamento entre requisitos, telas e cenários. |
| `docs/diagramas/` | Jornadas de compra e fluxos de pedidos, comandas, mesas e estoque. |
| `docs/casos-de-uso/` | Casos de uso e tabelas de fluxo de eventos do TCC. |
| `docs/modelagem/` | Modelo de dados, regras atualizadas e propostas complementares. |
| `docs/arquitetura/` | Arquitetura atual do protótipo e arquitetura proposta para o sistema. |
| `prototipo-mobile-desktop/` | Protótipo navegável para apresentação e testes. |
| `prototipo-mobile-desktop/index.html` | Entrada do protótipo. |
| `tela-*.html` | As 42 telas do cliente e do visitante. |
| `admin-*.html` | As 15 telas do site e da administração. |
| `assets/` | Logo, imagens, fontes de ícones e licenças. |
| `styles/` | Estilos das telas e componentes. |
| `vendor/` | Biblioteca de QR Code e sua documentação e licença. |

## Documentação

- [Requisitos funcionais](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/blob/main/docs/requisitos/requisitos-funcionais.md)
- [Requisitos não funcionais](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/blob/main/docs/requisitos/requisitos-nao-funcionais.md)
- [Instruções do protótipo](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/blob/main/prototipo-mobile-desktop/README.md)

Após adicionar o pacote de documentação ao repositório, os materiais estarão disponíveis nestas pastas:

- [Índice da documentação](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/tree/main/docs)
- [Diagramas de fluxos](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/tree/main/docs/diagramas)
- [Casos de uso](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/tree/main/docs/casos-de-uso)
- [Modelagem](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/tree/main/docs/modelagem)
- [Arquitetura](https://github.com/fatecrl-ite004/Automatiza-o-Arducci-Gelateria/tree/main/docs/arquitetura)

## Diagramas de fluxos

1. Jornada de compra — Cliente Arducci.
2. Jornada de compra — Visitante.
3. Acompanhamento de pedido.
4. Cancelamento de pedido e avaliação após a entrega.
5. Processamento de comanda sem identificação pessoal.
6. Mapa de mesas e atendimento.
7. Gestão de estoque de insumos e produtos.
8. Gestão de estoque de gelatos.

## Perfis e cenários demonstrados

- **Cliente Arducci:** acesso com cadastro, cardápio, personalização, sacola, pagamento, acompanhamento e perfil.
- **Visitante:** compra sem cadastro, identificação opcional e acompanhamento pela comanda.
- **Funcionário:** acesso às funções operacionais autorizadas para seu cargo.
- **Administrador — Caixa e Gerente:** gestão de pedidos, pagamentos, clientes, estoque, sabores, financeiro, funcionários, mesas e relatórios.
- **Painel de Controle:** comprovantes, prévias fiscais e edição visual das telas do cliente.

## Regras de negócio em destaque

- Todo pedido recebe uma comanda automática.
- O visitante pode comprar sem informar nome e WhatsApp.
- O atendimento ocorre no balcão ou com entrega à mesa informada.
- As escolhas de sabores respeitam os limites de cada produto.
- A situação do pagamento é independente do status de preparo e entrega.
- Cliente e visitante podem cancelar antes da entrega, conforme a regra definida para o sistema.
- Após a entrega, a solicitação precisa ser avaliada pelo responsável, podendo resultar em troca.
- Chat e avaliação ficam vinculados a um pedido existente.
- Cada perfil acessa somente as funções autorizadas.

No protótipo atual, o cancelamento direto está disponível apenas no status **Pendente**. A ampliação para os demais estados anteriores à entrega é um refinamento de cenário de prioridade baixa.

## Mapeamentos

- [Mapeamento das telas e requisitos](Mapeamento-das-telas)
- [Mapa do Cliente Arducci e do Visitante](Mapa-do-Cliente-e-do-Visitante)

## Etapa atual

O protótipo utiliza **HTML, CSS e JavaScript**. Pagamentos, notas fiscais e permissões são simulados, com dados mantidos no navegador.

A versão final com **React, Java/Spring Boot, API e banco de dados** faz parte da arquitetura planejada. As pastas `frontend/` e `backend/` ainda não estão presentes no repositório.

Os documentos originais do TCC são preservados. Propostas complementares e regras atualizadas estão identificadas separadamente na documentação.

## Equipe

| Integrante | Responsabilidade |
| --- | --- |
| Sabrina Clemente | Engenharia de Software e camada de negócio. |
| Luciara Pereira | Estruturação do banco de dados e MER/DER. |
| Vivian Gomes | Documentação e camada de apresentação. |
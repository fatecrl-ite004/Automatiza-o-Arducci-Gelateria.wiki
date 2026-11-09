# Arducci Gelateria e Açaiteria

Bem-vindo à Wiki do **Sistema de Automação e Gestão da Arducci**, desenvolvido como Trabalho de Conclusão de Curso (TCC).

Aqui estão organizados os documentos, requisitos e arquivos do protótipo do projeto.

## Testar o sistema

- [Abrir versão Mobile](https://fatecrl-ite004.github.io/Automatiza-o-Arducci-Gelateria/prototipo-mobile-desktop/?device=mobile)
- [Abrir versão Tablet](https://fatecrl-ite004.github.io/Automatiza-o-Arducci-Gelateria/prototipo-mobile-desktop/?device=tablet)
- [Abrir versão Desktop](https://fatecrl-ite004.github.io/Automatiza-o-Arducci-Gelateria/prototipo-mobile-desktop/?device=desktop)

Pressione **Esc** para abrir os controles de apresentação.

## Organização do projeto

```text
Automatizao-Arducci-Gelateria-TCC/
├── README.md
├── docs/
│   └── requisitos/
│       ├── requisitos-funcionais.md
│       └── requisitos-nao-funcionais.md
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

| Pasta ou arquivo | Conteúdo |
| --- | --- |
| `README.md` | Apresentação do TCC, objetivos, equipe e arquitetura planejada. |
| `docs/` | Documentação de engenharia de software. |
| `docs/requisitos/` | Requisitos funcionais e não funcionais. |
| `prototipo-mobile-desktop/` | Protótipo navegável para apresentação e testes. |
| `index.html` do protótipo | Entrada do sistema e seleção dos formatos de apresentação. |
| `tela-*.html` | As 42 telas do cliente e do visitante. |
| `admin-*.html` | As 15 telas do site e da administração. |
| `assets/` | Logo, imagens, fonte de ícones e licenças. |
| `styles/` | Estilos das telas e componentes. |
| `vendor/` | Biblioteca de QR Code e sua documentação/licença. |

## Documentação

- [Requisitos funcionais](https://github.com/LuciaraPereira/Automatizao-Arducci-Gelateria-TCC/blob/main/docs/requisitos/requisitos-funcionais.md)
- [Requisitos não funcionais](https://github.com/LuciaraPereira/Automatizao-Arducci-Gelateria-TCC/blob/main/docs/requisitos/requisitos-nao-funcionais.md)
- [Instruções do protótipo](https://github.com/LuciaraPereira/Automatizao-Arducci-Gelateria-TCC/blob/main/prototipo-mobile-desktop/README.md)

## Fluxos demonstrados

- **Cliente e visitante:** cardápio, sabores, sacola, pagamento e acompanhamento do pedido.
- **Funcionário:** Dashboard e opções operacionais liberadas para o perfil.
- **Administrador:** Caixa, clientes, estoque, sabores, financeiro, funcionários, mesas, relatórios e configurações.
- **Painel de Controle:** comprovantes, prévias fiscais e editor visual do mobile.

## Mapeamentos

- [Mapeamento das telas e requisitos](Mapeamento-das-telas)
- [Mapa do Cliente Arducci e do Visitante](Mapa-do-Cliente-e-do-Visitante)


## Etapa atual

O protótipo utiliza **HTML, CSS e JavaScript**. Pagamentos, notas fiscais e permissões são simulados, com dados mantidos no navegador.

A versão final com **React, Java/Spring Boot, API e banco de dados** faz parte da arquitetura planejada. As pastas `frontend/` e `backend/` ainda não estão presentes no repositório.

## Equipe

| Integrante | Responsabilidade |
| --- | --- |
| Sabrina Clemente | Engenharia de Software e camada de negócio. |
| Luciara Pereira | Estruturação do banco de dados e MER/DER. |
| Vivian Gomes | Documentação e camada de apresentação. |
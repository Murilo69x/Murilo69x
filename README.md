# Murilo Oliveira

**Estudante de Sistemas de Informação · Desenvolvimento Web · Buscando estágio**

[LinkedIn](https://www.linkedin.com/in/murilo-oliveira-0ab8b0368/) · [Projetos](#projetos) · [Estudos em C e Python](#estudos-em-c-e-python)

![Composição original de uma orla com arquitetura, canteiros e janelas de interface, inspirada nos meus projetos web e no Aracaju City.](assets/orla.svg)

Sou estudante de Sistemas de Informação na **Estácio** e desenvolvo minha experiência criando sites e sistemas para pequenos negócios. Meu foco é transformar necessidades do negócio em interfaces claras e funcionalidades úteis.

Busco uma oportunidade de **estágio em desenvolvimento** para aprender com uma equipe, aprofundar minha base técnica e contribuir com projetos reais.

## Tecnologias e competências

Tecnologias que apliquei nos projetos web e no desenvolvimento do Aracaju City:

| Área | Tecnologias e práticas |
| --- | --- |
| Interfaces web | HTML5, CSS, JavaScript, TypeScript e design responsivo |
| Backend e dados | PHP, MySQL, SQL e APIs REST |
| Animações e ferramentas | GSAP, ScrollTrigger, ScrollSmoother, SplitText e Vite |
| Ambiente e validação | Docker, testes funcionais, testes de concorrência e testes EditMode com NUnit |
| Desenvolvimento de jogos | Unity, C#, jogos 2D, UI Toolkit e persistência JSON — Aracaju City |
| Back-end e testes | Java, Spring Boot, NestJS, Python, FastAPI, PostgreSQL, JUnit, Testcontainers, GitHub Actions |
| Construção de produtos | Análise de requisitos, prototipagem, design de interfaces e regras de negócio |

Também estudo **C, Python e lógica de programação** nos meus repositórios acadêmicos.

Utilizo **inteligência artificial como apoio** à prototipagem, ao desenvolvimento e à resolução de problemas, com revisão e validação das soluções implementadas.

## Projetos

### Flávia Salgados — Sistema Web de Pedidos e Gestão

Aplicação para uma loja de salgados, com pedidos para **retirada no local**.

**Tecnologias:** PHP · MySQL · HTML · CSS · JavaScript · Docker

- Catálogo, personalização de itens, carrinho, cadastro, login e histórico de pedidos.
- Painel administrativo para pedidos, produtos, estoque, horários e regras de compra.
- Pedido mínimo de **R$ 20** e limite de **quatro tipos de produto** por pedido.
- Validação em ambiente local com PHP e MySQL, incluindo concorrência na venda da última unidade, cancelamento e prevenção de pedidos duplicados.

**Status:** aplicação validada localmente com Docker. Hospedagem e envio externo de e-mails ainda pendentes; o código não está disponibilizado publicamente.

### M.OV Serviços Digitais — Site Institucional e Portfólio

Site para apresentar serviços digitais, processo de trabalho e projetos.

**Tecnologias:** HTML · CSS · TypeScript · Vite · GSAP

- Interface responsiva com páginas de projetos e formulário de contato.
- Animações de rolagem com ScrollTrigger, ScrollSmoother e SplitText.
- Adaptação para dispositivos móveis e respeito à preferência por movimento reduzido.
- Portfólio com o Flávia Salgados como projeto desenvolvido e os demais exemplos identificados como conceitos demonstrativos.

**Status:** preparado para publicação na Vercel. Hospedagem e envio externo do formulário ainda dependem de configuração e validação; o código não está disponibilizado publicamente.

### pix-ledger-api — API de Transferências Estilo Pix

API REST de transferências instantâneas inspirada no Pix, focada nos problemas reais de sistemas de pagamento.

**Tecnologias:** Java 21 · Spring Boot · Spring Security · PostgreSQL · Flyway · JUnit 5 · Testcontainers · Docker

- Chave de idempotência e restrição única no banco: uma requisição repetida não gera uma segunda transferência.
- Trava pessimista em ordem fixa: transferências simultâneas não deixam saldo negativo nem causam deadlock.
- Razão contábil de partidas dobradas, limite noturno do Pix e autenticação JWT.

**Status:** código público em [pix-ledger-api](https://github.com/Murilo69x/pix-ledger-api), com 65 testes automatizados e integração contínua.

### agendai — Agendamento Online Full-Stack

Sistema de agendamento para pequenos negócios, com página pública de reserva e painel do profissional.

**Tecnologias:** TypeScript · NestJS · Prisma · PostgreSQL · React · Tailwind CSS · Docker

- Restrição de exclusão do PostgreSQL impede dois agendamentos no mesmo horário, mesmo com acessos simultâneos.
- Horários livres calculados com fuso horário, intervalos e antecedência mínima.

**Status:** código público em [agendai](https://github.com/Murilo69x/agendai), com testes na API e no front-end.

### vaga-match — Análise de Currículo e Vaga com IA

Ferramenta que compara um currículo com uma vaga de tecnologia e aponta o que falta.

**Tecnologias:** Python · FastAPI · Pydantic · Claude API · pytest · Docker

- Separa requisitos obrigatórios de diferenciais e mostra os termos da vaga que não aparecem no currículo.
- IA opcional com resposta validada; se a IA falhar, a análise continua funcionando sem ela.

**Status:** código público em [vaga-match](https://github.com/Murilo69x/vaga-match), com 109 testes automatizados.

## Estudos em C e Python

Repositórios que registram minha prática e evolução na programação:

- [Trabalho em C](https://github.com/Murilo69x/trabalho-C---Final)
- [Projeto em C](https://github.com/Murilo69x/projeto-C2026-2)
- [Estudos em Python](https://github.com/Murilo69x/Curso_python)

## Contato

Vamos conversar sobre estágio, desenvolvimento web e aprendizado em tecnologia:

[**Meu LinkedIn**](https://www.linkedin.com/in/murilo-oliveira-0ab8b0368/)



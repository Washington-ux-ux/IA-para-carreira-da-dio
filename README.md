# IA para Carreira

Este repositório contém uma entrevistar cujo entrevistador é uma IA (GEMINI) e eu respondo.

## 📋 Resumo do Perfil Profissional

* **O que atrai em tecnologia:** Criar produtos
* **Experiência em tecnologia:** Iniciante (estudando há 3 meses)
* **Disponibilidade para estudos:** 20 horas por semana (4h/dia)
* **Preferência no dia a dia:** Códigos
* **Objetivo Principal:** Primeiro emprego
* **Interesse Técnico:** Desenvolvimento Web
* **Experiência Prévia:** Nenhuma


Olá! Recebi suas informações do entrevistador. 

Vejo que você escolheu **Desenvolvedor Frontend** e tem **20 horas** por semana para estudar. Perfeito! Essa é uma carga horária excelente, o que nos permite aprofundar mais nos conceitos e construir um portfólio mais robusto em menos tempo.

Vou montar agora seu plano completo personalizado...

---

## 🧩 VISÃO DO DIA A DIA

Como é o trabalho de um(a) **Desenvolvedor Frontend**:

- **Transformar Designs em Código:** Receber layouts (do Figma ou Adobe XD) e recriá-los fielmente usando HTML, CSS e JavaScript.
- **Consumo de APIs:** Conectar a interface visual com o servidor (Backend) para exibir dados dinâmicos (ex: lista de produtos, dados de usuário).
- **Garantir Responsividade:** Ajustar o layout para que funcione perfeitamente em celulares, tablets e monitores grandes.
- **Manutenção e Debug:** Identificar e corrigir erros visuais ou de lógica na interface.
- **Otimização de Performance:** Melhorar o tempo de carregamento das páginas e a fluidez das animações.

---

## 🧠 MAPA DE SKILLS

CORE SKILLS (essenciais):
- **HTML5 Semântico & CSS3** (Flexbox e Grid Layout)
- **JavaScript (ES6+)** (Manipulação de DOM e Lógica)
- **React.js** (Biblioteca principal de mercado)

NICE-TO-HAVE (complementares):
- **TypeScript** (Tipagem estática - muito pedido para Juniors hoje)
- **Tailwind CSS** ou **Styled Components** (Estilização moderna)
- **Noções de UX/UI** (Para melhor diálogo com designers)

FERRAMENTAS E TECNOLOGIAS:
- **VS Code** (Editor de código com extensões como Prettier e ESLint)
- **Git & GitHub** (Versionamento de código indispensável)
- **Chrome DevTools** (Para inspeção e debug no navegador)

---

## 📅 ROADMAP DE 90 DIAS

ADAPTADO PARA: **20 horas**/semana (Ritmo Acelerado)

### MÊS 1 - FUNDAMENTOS SÓLIDOS

SEMANA 1-2: **Domínio de HTML & CSS Moderno**
- Criar páginas semânticas e acessíveis.
- Dominar **Flexbox** e **CSS Grid** (fazer exercícios no *Flexbox Froggy* e *Grid Garden*).
- **Extra (devido às 20h):** Aprender Sass ou Tailwind CSS básico para agilizar a estilização.

SEMANA 3-4: **Lógica de Programação com JavaScript**
- Variáveis, Tipos, Condicionais, Loops e Funções.
- Manipulação do DOM (adicionar/remover elementos na tela via código).
- Eventos (cliques, submits de formulário).
- **Projeto Prático:** Criar uma "To-Do List" ou uma "Calculadora" funcional.

### MÊS 2 - ECOSSISTEMA E FRAMEWORK

SEMANA 5-6: **JavaScript Avançado e Assincronismo**
- Arrow Functions, Destructuring, Spread Operator.
- Consumo de APIs (Fetch API e Async/Await).
- **Extra (devido às 20h):** Introdução ao **TypeScript** básico (tipar variáveis e funções).

SEMANA 7-8: **Mergulho no React**
- Entender Componentes, Props e JSX.
- Hooks essenciais: `useState` e `useEffect`.
- Gerenciamento de rotas com React Router.
- **Projeto Prático:** Criar um buscador de CEP ou Clima consumindo API pública.

### MÊS 3 - PORTFÓLIO E PREPARAÇÃO

SEMANA 9-10: **Desenvolvimento do Projeto Principal**
- Configuração do ambiente profissional (Vite + React).
- Implementação das funcionalidades principais e estilização responsiva.
- Conexão com API real ou simulada (Mock).

SEMANA 11-12: **Profissionalização e Mercado**
- Documentação do GitHub (README.md bonito).
- Deploy da aplicação na Vercel ou Netlify.
- Otimização do LinkedIn e Currículo com foco nas tecnologias aprendidas.
- **Extra:** Escrever testes unitários simples com **Jest** ou **Vitest**.

---

## 🚀 PROJETO DE PORTFÓLIO

PROJETO: **DevStore - E-commerce de Itens Tech**

O QUE FAZER:
Desenvolver uma loja virtual simulada onde o usuário pode navegar por produtos, filtrar por categorias, adicionar itens ao carrinho e visualizar o resumo da compra.

ENTREGÁVEIS:
- **Catálogo de Produtos:** Exibição dinâmica vinda de uma API (pode usar a *Fake Store API*).
- **Carrinho de Compras:** Funcionalidade de adicionar, remover e alterar quantidade (o estado deve persistir mesmo atualizando a página, usando `localStorage`).
- **Página de Detalhes:** Ao clicar no produto, ver descrição completa.

CRITÉRIOS DE ACEITAÇÃO:
- Código componentizado em React.
- Layout 100% responsivo (Mobile First).
- Uso de Context API ou Redux para gerenciar o estado do carrinho.

DICA: Como você tem 20h/semana, tente implementar um **tema Dark/Light mode** no projeto. Isso impressiona recrutadores por demonstrar domínio de CSS e gerenciamento de estado.

---

## 💬 ROTEIRO DE ENTREVISTAS

PERGUNTA 1: **O que é o Box Model no CSS?**
COMO RESPONDER:
"O Box Model é o conceito fundamental de layout no CSS, onde todo elemento é representado como uma caixa retangular. Essa caixa é composta por quatro camadas: o conteúdo (content), o preenchimento interno (padding), a borda (border) e o espaçamento externo (margin). Entender isso é crucial para calcular o tamanho real dos elementos na tela."

PERGUNTA 2: **Qual a diferença entre `var`, `let` e `const`?**
COMO RESPONDER:
"`var` tem escopo global ou de função e sofre *hoisting*. Já `let` e `const` foram introduzidos no ES6 e têm escopo de bloco. A diferença principal é que `let` permite reatribuição de valor, enquanto `const` cria uma referência constante que não pode ser reatribuída (embora objetos dentro dela possam ser mutados)."

PERGUNTA 3: **Explique o ciclo de vida de um componente React (ou useEffect).**
COMO RESPONDER:
"Em componentes funcionais, usamos o Hook `useEffect` para lidar com o ciclo de vida. Ele pode ser configurado para rodar na montagem do componente (como o antigo *componentDidMount*), em atualizações de estados específicos, ou na desmontagem (como o *componentWillUnmount*), dependendo do array de dependências que passamos."

PERGUNTA 4: **O que são Promises e Async/Await?**
COMO RESPONDER:
"São formas de lidar com operações assíncronas em JavaScript, como chamadas de API. Uma Promise representa um valor que pode estar disponível agora, no futuro ou nunca. O `async/await` é uma sintaxe mais moderna e limpa ("syntactic sugar") para trabalhar com Promises, fazendo o código assíncrono parecer síncrono e mais legível."

PERGUNTA 5: **Como você organiza seu código em um projeto React?**
COMO RESPONDER:
"Gosto de separar por responsabilidades. Geralmente crio pastas para `Components` (reutilizáveis), `Pages` (telas completas), `Services` (chamadas de API), `Contexts` (estados globais) e `Assets` (imagens/estilos). Isso facilita a manutenção e a escalabilidade do projeto."

---

## 🎓 TRILHA DIO RECOMENDADA

TRILHA: **Formação Front-end Developer**

POR QUE ESSA TRILHA:
Ela cobre exatamente seus interesses (HTML, CSS, JS) com uma profundidade ótima para iniciantes, além de introduzir o React. Como você tem disponibilidade alta, conseguirá consumir os módulos teóricos e os desafios de código (Code Challenges) da DIO rapidamente, validando seu conhecimento.

PRÓXIMOS PASSOS:
1. Acesse dio.me
2. Busque por "**Formação Front-end Developer**"
3. Inscreva-se gratuitamente
4. Siga o cronograma junto com este roadmap

---

✨ Seu plano está pronto!

Lembre-se: com 20 horas semanais, você tem uma grande vantagem competitiva. Aproveite o tempo extra para praticar muito o JavaScript puro antes de entrar no React, isso fará toda a diferença.


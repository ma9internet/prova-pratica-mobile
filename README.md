# 📱 Prova Prática Mobile (Flutter)

Bem-vindo(a)! Esta é sua prova prática para a vaga de Desenvolvedor(a) Flutter. A ideia é simular um desafio realista para avaliarmos suas habilidades de arquitetura, gerência de estado, boas práticas e testes, além do seu pensamento crítico e tomada de decisões para entendermos como você irá se comportar no dia a dia de desenvolvimento.

---

## 📦 Desafio: Catálogo do Rick and Morty

Você deverá desenvolver um aplicativo móvel consumindo a [Rick and Morty API](https://rickandmortyapi.com/) (uma API pública e gratuita).

A API foi escolhida por fornecer uma complexidade ideal para avaliarmos várias camadas lógicas, contendo paginação, relacionamento entre endpoints (Personagens, Locais e Episódios) e filtros avançados. Recomendamos fortemente o uso da abordagem REST fornecida por eles.

> A aplicação deve ser construída com o framework **Flutter** na sua versão mais recente estável.
> Evite utilizar de forma exagerada IA para escrever a lógica desta prova, pois o uso demasiado e não orgânico será identificado durante a correção técnica do seu teste.

### Funcionalidades obrigatórias

- **Listagem Paginada de Personagens**: Exibir os personagens usando infinite scrolling.
- **Busca e Filtros**: Na listagem, permitir que o usuário filtre resultados por nome, status (vivo, morto, desconhecido) e espécie.
- **Detalhes do Personagem**: Ao selecionar um personagem, navegar para uma tela que exibe informações detalhadas dele e, idealmente, uma lista dos episódios em que ele aparece (necessita de consultas adicionais ou queries inteligentes no GraphQL).
- **Favoritar Personagem (Offline)**: O usuário pode favoritar personagens. Esses personagens devem ficar salvos *localmente* no dispositivo (em banco de dados interno ou key-value store robusto) para visualização em uma tela própria, independentemente da conexão com a internet.

---

## 🛠️ Requisitos Técnicos

Daremos atenção especial para o refinamento técnico da sua solução:

- **Linguagem**: Dart e Flutter, utilizando boas práticas e features de versões recentes.
- **Arquitetura/Design**: Estrutura de projeto bem definida e escalável (ex: *Clean Architecture*, *Feature-Based*, Modularização).
- **Gerenciamento de Estado**: Escolha livre (BLoC, Riverpod, Provider, MobX, etc), mas exigimos uma implementação sólida garantindo baixo acoplamento.
- **Persistência de Dados**: Use uma biblioteca robusta (Hive, Isar, SQFlite ou similar) para gerenciar o cache offline dos favoritos.
- **Tratamentos Visuais (UI/UX)**: Implemente estados de Carregamento (Loading), Erros compreensíveis e Estados Vazios (Empty/No Results).
- **Testes Automatizados**:
  - Testes Unitários de regras de negócio, casos de uso ou controllers/cubits.
  - Testes de Widgets abrangendo ao menos um fluxo crítico da aplicação.
- **Boas Práticas e Código Limpo**: Aplicação de SOLID, componentização (DRY) e injeção de dependências.

---

## 🧩 Requisitos mínimos da interface

- App funcional no modo Portrait móvel.
- Navegação fluida.
- Fique à vontade para inovar na identidade visual inspirado em guias como Material 3 ou Cupertino. Uma interface polida será vista com bons olhos.

---

## ✨ Diferenciais (Bônus)

Estes itens não são obrigatórios, mas contarão pontos extras valiosos:

- Suporte automático a Modo Escuro (Dark Mode).
- Caching em disco de imagens vindas da internet.
- Animações Hero nas navegações ou micro-interações.
- Design System próprio e estruturado.

---

## ✅ Critérios de Avaliação

Sua entrega será avaliada seguindo a base de pesos e regras abaixo. É aconselhável ter atenção máxima aos requisitos principais:

1. **Arquitetura e Clean Code (35%)**: Separação de camadas (UI != Lógica), design patterns fundamentados e Injeção de Dependências funcional.
2. **Fluxo e Gerenciamento de Estado (25%)**: Integração limpa entre a lida com dados e UI, ausência de rebuilds visuais excessivos ou race conditions.
3. **Testabilidade (25%)**: Uso efetivo de Mocks e/ou Fakes na escrita e cobertura isolada de testes unitários focados nas regras de negócio.
4. **UI/UX e Features (15%)**: App não "crasha", entrega tudo pedido no escopo e performa bem o *infinite scroll*. Além do vídeo em sua entrega, **o avaliador irá compilar e rodar o app nativamente em todas as plataformas disponíveis no PR**. *Fica a dica:* Tenha um cuidado especial em seu `flutter create` pois avaliaremos **todas** as plataformas disponíveis.

---

## 🚀 Como Entregar

Para enviar sua prova, siga perfeitamente os passos abaixo:

1. **Faça um Fork** deste repositório para a sua conta do GitHub.
2. Crie uma nova **branch** no seu fork usando padrões de *Conventional Commits* e identificando que é o seu desenvolvimento (exemplo: `feature/prova-seunome`).
3. Desenvolva sua implementação dividindo em commits lógicos explicativos.
4. Quando sua versão estiver concluída, abra um **Pull Request (PR)** do seu fork apontando para a branch `main` do nosso repositório original.
5. Ao criar o Pull Request, preencha as informações do [template em `.github/pull_request_template.md`](.github/pull_request_template.md) informando algumas de suas decisões lógicas e instruções de como rodar localmente. Fundamental: **grave um vídeo** curto (mp4, webm ou link de YouTube/Drive) demonstrando as rotas, os filtros e a funcionalidade de favoritar funcionando, e cole neste PR. 
6. Envie o **link do seu Pull Request** concluído diretamente para quem conduz seu processo (pelo canal oficial ou e-mail de recrutamento).

---

Boa prova e mostre do que você é capaz nesse mundo de Rick and Morty! 💻🚀
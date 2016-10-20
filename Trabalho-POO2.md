## SUMÁRIO

1. Introdução.
1. Tecnologias Utilizadas.
1. Descrição das Funcionalidades.
1. Telas do Sistema.
1. Diagrama UML.


## 1. Introdução

Como os esportes estão cada vez mais disputados, informações sobre desempenho de cada atleta são muito importantes para largar na frente de seu adversário ou até mesmo montar uma equipe competitiva. O sistema consiste em armazenar todas as informações necessárias para avaliação de desempenho de cada atleta e equipe, podendo cruzar essas informações para gerar estatísticas relevantes, assim obtendo um desempenho melhor. No futebol, por exemplo, informações de scouts combinadas com o nível de aptidão física do jogador poderá nos dar um retorno muito valioso em um campeonato disputado.

## 2. Tecnologias Utilizadas

* Linguagem de programação:  Java  JDK 8.
* Projeto Web – SLDE(Sistema Levantamento de Dados Esportivos).
* Bibliotecas adicionadas: JSTL 1.2.1, Driver  JDBC do MySQL, json-lib.
* IDE : NetBeans  IDE 8.1.
* Banco de Dados: MySQL.
* Framework Front-End: BootStrap 3.0.
* API: CartolaFC API(2016) - https://github.com/wgenial/cartrolandofc/blob/master/nova-api.md

## 3. Descrição das Funcionalidades

### Tela de Login

Receberá Nome do Usuário e Senha cadastrados no sistema para efetuar login no sistema, também poderá ser direcionado a tela de cadastro ao clicar em “Crie uma agora”. Ao clicar no botão Login e existir usuário cadastrado será redirecionado a tela inicial do sistema. 

### Tela de Cadastro

Botão Cadastrar – Deve salvar um novo usuário no Banco de Dados com os dados fornecidos pelo cliente, Nome Completo, E-mail e Senha.

Botão Voltar – Volta a tela de Login. 

### Tela Inicial

Fornece uma apresentação do sistema e também uma barra de menu lateral com as opções: Início, Equipes, Jogadores, Contato e Sair.

Início – retornará para tela inicial.
Equipes – Lista todas as Equipes.
Jogadores – Lista todos os Jogadores.
Contato – Informações para contato.
Sair – Volta para tela de Login.

### Tela Equipes

Também fornece o menu padrão lateral do sistema.

Primeira Entrega – Lista todas equipes da Série A do Brasileirão com informações básicas. Nome Equipe, abreviação e sua posição no campeonato.

Segunda Entrega – Adicionar funcionalidades como, procurar equipe, selecionar equipe e mostrar dados e jogadores da mesma.

### Tela Jogadores

Primeira Entrega: Lista todos os jogadores do campeonato mostrando informações básicas como: nome, apelido, foto, número de jogos e equipe.

Segunda Entrega: Poder filtrar e mostrar melhores jogadores por scouts e mostrar por equipes.

## 4. Telas do Sistema

### Tela Login

![](https://github.com/arthurifes/SLDE/blob/master/telaLogin.jpg)

### Tela Inicial

![](https://github.com/arthurifes/SLDE/blob/master/telaInicial.jpg)

### Tela Lista Equipe

![](https://github.com/arthurifes/SLDE/blob/master/Equipes.jpg)

## 5. Diagrama UML

![](https://github.com/arthurifes/SLDE/blob/master/Diagrama%20SLDE.png)





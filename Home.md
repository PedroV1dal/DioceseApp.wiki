# Bem vindo(a) ao wiki do Diocese App

Aqui serão informado pontos como:
   - Objetivo do projeto
   - Tecnologias utilizadas na projeto
   - Funcionalidade principal
   - Como configurar o projeto para rodar e preparar para o desenvolvimento

## Objetivo 

 O app da Diocese surgiu após uma proposta na faculdade de transformar o atual site da Diocese de Santos em um aplicativo para facilitar o uso do sue público alvo, sendo muitas delas pessoas de idade. Com isso foi pensado em construir uma interface amigável e simples de ser utilizada, para que ocorra a inclusão de todas as pessoas com faixa etárias diferentes.

 A principal funcionalidade do aplicativo está na aba 'Missas' onde o usuário pode através de um mapa verificar as localizações de capelas próximas a ele, realizar a busca por área e também por filtragem e ao clicar na igreja ser direcionado ao local dela através do aplicativo nativo do celular de mapas.

 Haverá uma tela Home com links mais genéricos contendo informações estáticas que o site possuí, contando também com uma aba de agenda, onde a pessoa poderá ficar informada dos eventos que irão ocorrer ao longo dos meses. Assim como ter uma funcionalidade onde a pessoa poderá 'agendar' uma missa em seu google agenda, por exemplo, para que fique ciente e receba os alertas do horários das missas.

## Tecnologias

 O desenvolvimento foi feito em React Native, contando com suas bibliotecas internas e externas que facilitam a construção de uma interface agradável e ao mesmo tempo cria-se uma performance para o usuário ter a melhor experiência durante o uso

 Também possuí integração a partir do fetch nativo para chamar a api com os dados das capelas da Diocese e a API do google maps.

## Funcionalidades 
 
 O usuário é capaz de verificar igrejas próximas dentro de um raio
 O usuário é capaz de procurar igrejas em outros raios ao clicar em um botão 'Procurar nessa área'
 O usuário é capaz de buscar de forma filtrada as igrejas e ao clicar nelas ser direcionado para o aplicativo de mapa nativo
 O usuário é capaz de ver eventos das igrejas e agendar as missas na aba de 'Agenda'
 O usuário é capaz de sanar suas dúvidas através de um FAQ com as principais dúvidas dentro do aplicativo
 
## Ambiente para Desenvolver e Rodar

 O projeto foi criado em expo, pois é uma ferramenta que facilita o desenvolvimento sem precisar instalar e configurar o ambiente local para rodar o react native

O que é necessário:
  - Uma versão do Node mais recente
  - O aplicativo Expo Go baixado no celular
  - Caso queira, também é possível emular no Android Studio
         - Para isso deve seguir a documentação proposta no site https://docs.expo.dev/workflow/android-studio-emulator
  - Após ter o ambiente configurado basta clonar esse repositório:
    `git clone https://github.com/PedroV1dal/DioceseApp`
  - Instalar as dependências 
     `npm install`
  - Executar o projeto 
    `npx expo start`
# Question-api

O Question-Api é um projeto de API Webserver construído em Rails 7 api-only, com authenticação de Token (jwt) que tem como objetivo oferecer uma Api server para criar e gerenciar provas. Com essa API, os administradores criarão provas de multiplas escolhas onde os usuários podem escolher as provas disponível e realiazarem os teste. Os participantes poderão editar as respostas, o que alterá o score final dessa prova. A cada questão poderão quantas opções os administradores definirem. Toda prova terá uma pontuação máxima de 10, o que será divida pela quantidade de perguntas adicionadas pelos administradores.

## Base de dados da Api:
<img src="https://github.com/wlosantos/questions-app/blob/develop/public/fractal_dbase.png" width="550" />

## Acesso ao sistema

1) ### Criar um administrador
* Para a criação de usuário no endpoint Registration funciona como um sign-up padrão para o usuário;
* Depois de cadastrado com um formulário de login e senha o endpoint Session faz a identificação e gera o token;
* Com o sistema rodando, todo os usuário criação são categorizados automaticamente como 'Participante' podendo apenas gerenciar sua conta e suas provas;
* Como o gerenciamento e administração só pode ser data se o usuário for admin, o sistema cadastrará e idenficará automaticamente o primeiro cadastrado como participante e Admin;

```json
{
  "data": {
    "id": "1",
    "type": "users",
    "attributes": {
      "name": "Wendel Lopes",
      "email": "wendelopes@email.com",
      "username": "lednew",
      "role": "participant, admin"
     }
   }
} 
```
* Obs: Os demais usuário são cadastrados automaticamente como participantes, onde, somente o administrador, poderá dar a esse usuário o poder de ser um administrador.

2) ### Liberação de acesso;

* O acesso é feito pelo endpoint Sessions que identifica o usuário através de seu email e senha e gera um Token liberando assim o acesso;
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6IndlbmRlbG9wZXNAZW1haWwuY29tIn0.fxAfm1wnWPY5RrsAxnnl7RMLyYOadyfiUUGnOmoe06E"
}
```

## Gerenciando o sistema

1) ### Máterias (endpoint Subjects)
* A criação de provas só é permitida se ele estiver associada a uma matéria;

2) ### Provas/Testes (endpoint Exams)
* Cada prova terá um tema (nome) e uma matéria associada (subject);
* Cada prova possui um grupo de status (pending, waiting, approved, rejected) que determinará o acesso da prova pelos participantes. O objetivo principal é evitar o acesso a prova pelo participante enquanto ela está sendo criada;
* A prova também possui uma data final que caso seja preenchida pela administração o participante não terá acesso a essa prova;

3) ### Perguntas (endpoint Questions)
* Cada pergunta estará associada a uma prova (exam), por isso só é possível criar perguntas caso exista uma prova;
* Cada pergunta poderá ter várias opções de resposta associadas a ela, porém somente uma marcada como verdadeira;
* No ato de criação da pergunta é criado automaticamente a opção de resposta 'Nenhuma das respostas' marcada como verdadeira; Quando for criada uma opção de resposta e ela for marcada como verdadeira, automaticamente 'Nenhuma das resposta' é marcada como falso;


 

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
* Possui uma lista de todas as matérias com filtro e ordenação;

2) ### Provas/Testes (endpoint Exams)
* Cada prova terá um tema (nome) e uma matéria associada (subject);
* Cada prova possui um grupo de status (pending, waiting, approved, rejected) que determinará o acesso da prova pelos participantes. O objetivo principal é evitar o acesso a prova pelo participante enquanto ela está sendo criada;
* A prova tem uma coluna chamada blocked, que tem o objetivo de bloquear a criação de novas perguntas;
* A prova também possui uma data final que caso seja preenchida pela administração o participante não terá acesso a essa prova;
* Possui uma lista de todas as provas com filtro e ordenação;

3) ### Perguntas (endpoint Questions)
* Cada pergunta estará associada a uma prova (exam), por isso só é possível criar perguntas caso exista uma prova;
* Cada pergunta poderá ter várias opções de resposta associadas a ela, porém somente uma marcada como verdadeira;
* No ato de criação da pergunta é criado automaticamente a opção de resposta 'Nenhuma das respostas' marcada como verdadeira; Quando for criada uma opção de resposta e ela for marcada como verdadeira, automaticamente 'Nenhuma das resposta' é marcada como falso;
* Possui uma lista de todas as perguntas com filtro e ordenação;

4) ### Respostas (endpoint Answers)
* Cada resposta estará associado a uma pergunta;
* A cada resposta terá a opção de marcar como verdadeira ou falsa;
* A alteração da resposta só podem ser feita na resposta que for verdadeira, pois o restante das opções são alteradas automaticamente para falso;
* Possui uma lista de todas as respostas com filtro e ordenação;

5) ### Usuários
* Somente os administradores possuem acesso a lista de todos os usuários;

## Participantes

1) ### Acesso
* O acesso é o mesmo do administrador, faz-se um cadastro pelo endpoint (Restrations)
* Faz se o login pelo endpoint (Sessions), onde será gerado um Token de acesso;
* Acesso a edição de seus dados cadastrais, ou deletar caso queira;

2) ### Provas
* Terá acesso a todas provas (aprovadas pela administração) disponíveis no sistema;
* Poderá escolher de quais provas quer participar;
* Acesso a lista de todas as provas que participa;
* Todas as provas feitas poderão ser editadas;
* Ao termino de cada prova ele já terá acesso ao score (pontuação);
* Caso deseje ele poderá excluir-se de determinadas provas;

# Documentação dos Endpoints
* O melhor conhecimento de todos os endpoints poderá ser visto pela documentação através do link com a configuração final de /api-docs;

#### Exemplo: https://questions-api.com/api-docs

<img src="https://github.com/wlosantos/questions-app/blob/develop/public/fractal_swagger.png" />


 

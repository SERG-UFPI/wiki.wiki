# GitHub API v3
API REST oficial do GitHub que pode ser utilizada para extração de informações a respeito de projetos armazenados no GitHub, tais como: Repositórios, Organizações, Issues, Commits, dentre outros. Para maiores detalhes é possível acessar a documentação oficial em: [Documentação Oficial GitHub API v3](https://developer.github.com/v3/).

## Utilização Básica
Por padrão, todas as requisições utilizam o endpoint base `https://api.github.com` e todos os dados são enviados e recebidos no formato **JSON**.

### Requisição e Resposta
Uma requisição à API utilizando o seguinte comando cURL `curl -i https://api.github.com/users/octocat` retornará informações gerais a respeito da requisição bem como o resultado, dados a respeito do usuário `octocat`, em formato JSON.

* **Header de Resposta**
```r
HTTP/1.1 200 OK
Server: GitHub.com
Date: Tue, 22 Oct 2019 14:08:34 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 1298
Status: 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
...
````

* **Resultado JSON**
```r
{
  "login": "octocat",
  "id": 583231,
  "node_id": "MDQ6VXNlcjU4MzIzMQ==",
  "avatar_url": "https://avatars3.githubusercontent.com/u/583231?v=4",
  "gravatar_id": "",
  "url": "https://api.github.com/users/octocat",
  "html_url": "https://github.com/octocat",
  "followers_url": "https://api.github.com/users/octocat/followers",
  "following_url": "https://api.github.com/users/octocat/following{/other_user}",
  "gists_url": "https://api.github.com/users/octocat/gists{/gist_id}",
  "starred_url": "https://api.github.com/users/octocat/starred{/owner}{/repo}",
  "subscriptions_url": "https://api.github.com/users/octocat/subscriptions",
  "organizations_url": "https://api.github.com/users/octocat/orgs",
  "repos_url": "https://api.github.com/users/octocat/repos",
  "events_url": "https://api.github.com/users/octocat/events{/privacy}",
  "received_events_url": "https://api.github.com/users/octocat/received_events",
  "type": "User",
  "site_admin": false,
  "name": "The Octocat",
  "company": "GitHub",
  "blog": "http://www.github.com/blog",
  "location": "San Francisco",
  "email": null,
  "hireable": null,
  "bio": null,
  "public_repos": 8,
  "public_gists": 8,
  "followers": 2803,
  "following": 9,
  "created_at": "2011-01-25T18:44:36Z",
  "updated_at": "2019-10-10T13:13:34Z"
}
```

### Autenticação e Limite de Requisições
Dentre as informações presentes no cabeçalho de resposta é possível identificar os seguintes atributos:
```r
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
```
**X-RateLimit-Limit** informa a quantidade máxima de requisições que podem ser realizadas a cada hora e **X-RateLimit-Remaining** informa a quantidade de requisições restantes dentro da janela atual de tempo.

Para solicitações de API usando **Autenticação Básica** ou **OAuth**, você pode fazer até 5000 solicitações por hora. As solicitações autenticadas estão associadas ao usuário autenticado, independentemente de ter sido usada a Autenticação Básica ou um token OAuth. Isso significa que todos os aplicativos OAuth autorizados por um usuário compartilham a mesma cota de 5000 solicitações por hora quando se autenticam com diferentes tokens pertencentes ao mesmo usuário.

Para pedidos não autenticados, o limite da taxa permite até 60 pedidos por hora. Os pedidos não autenticados estão associados ao endereço IP de origem, e não ao utilizador que faz os pedidos.

Para maiores informações a respeito de consultas autenticadas, favor consultar a documentação oficial: [Consultas autenticadas utilizando o GitHub API](https://developer.github.com/v3/#authentication)
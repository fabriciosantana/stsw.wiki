## Introdução
* Tavern é um framework que utiliza pytest avançado, linhas de comando e biblioteca em Python para testes automatizados de APIs.
* Sintaxe baseada em YAML.
* Suporte a testes de APIs RESTful, bem como APIs baseadas em MQTT.
* Framework para teste de integração.
* Teste de Caixa Cinza.

## Como utilizar?
Link do repositório 1: [Repositório 1](https://github.com/gustavobee/teste-tavern)

Link do repositório 2: [Repositório 2](https://github.com/gustavobee/teste-frutas/tree/main)

### Documentação para utilizar o Tavern em suas aplicações Python.

Siga os passos abaixo para configurar e testar a aplicação Flask utilizando Tavern para testes de API.

### 1. Ativar o Ambiente Virtual

Crie e ative um ambiente virtual para isolar as dependências do projeto.

```bash
python3 -m venv meu_ambiente_virtual
source meu_ambiente_virtual/bin/activate
```

### 2. Instalar as Dependências

Instale o Flask e o Tavern usando o pip.

```bash
pip install Flask
pip install tavern
```

### 3. Rodar o Servidor Usando Flask

Configure a variável de ambiente `FLASK_APP` para apontar para o seu arquivo `server.py` e inicie o servidor Flask.

```bash
export FLASK_APP=server.py
flask run
```

O servidor estará em execução e acessível pelo navegador.

### 4. Rodar os Testes com Tavern

Abra outro terminal para executar os testes enquanto o servidor está em execução.

```bash
py.test test_server.tavern.yaml -v
```

Certifique-se de que o arquivo `test_server.tavern.yaml` esteja configurado corretamente para testar as rotas da sua API.


## Lista de frameworks similares
* **Postman**: Amplamente utilizada para testar APIs, oferecendo uma interface gráfica rica e intuitiva. Postman permite criar, executar e gerenciar coleções de requisições API, testar suas respostas e colaborar com outras equipes.
* **Insomnia**: Semelhante ao Postman, Insomnia é uma ferramenta de testes de API com uma interface gráfica fácil de usar. Ele é conhecido por sua simplicidade e velocidade, oferecendo funcionalidades para criar, testar e documentar APIs.
* **Pyresttest**: Um framework baseado em Python para testes de API que, assim como o Tavern, utiliza definições em YAML para especificar testes. Pyresttest é voltado para testes de carga e performance, permitindo realizar testes complexos de APIs e serviços.

## Vantagens
* **Leve de se utilizar**: O Tavern tem uma base de código pequena e utiliza o pytest como motor principal, o que o torna ágil e fácil de integrar com outros projetos.
* **Fácil de escrever, ler e entender**: Utiliza YAML para a criação de casos de teste, o que facilita a escrita e a manutenção, mesmo para desenvolvedores com pouca experiência em programação. A simplicidade na leitura torna o código mais acessível e facilita a revisão por toda a equipe.
* **Capacidade de testar qualquer coisa**: Desde os testes mais simples até as requisições mais complexas, o Tavern mantém a legibilidade e a facilidade de extensão. A ferramenta foi projetada para que os desenvolvedores possam utilizá-la sem a necessidade constante de consultar a documentação.
* **Extensível**: O Tavern cobre a maioria dos casos de teste comuns, mas, para cenários específicos, é muito fácil utilizar Python ou pytest para estender sua funcionalidade. Ele oferece suporte para o uso de fixtures, hooks e outros recursos familiares, permitindo que você personalize os testes conforme necessário.
* **Ecossistema em crescimento**: O Tavern está ganhando popularidade rapidamente e ainda está em desenvolvimento, sendo utilizada por mais de 100 empresas.

## Desvantagens
* **Possui uma comunidade de suporte pequena**: Como o Tavern é uma ferramenta relativamente nova e de nicho, sua comunidade de usuários ainda está em crescimento. Isso significa que há menos recursos, fóruns e exemplos disponíveis para resolver problemas específicos em comparação com ferramentas mais populares.
* **Manutenção e evolução demorada**: Com uma base de desenvolvedores menor, a evolução do projeto e a implementação de novos recursos tendem a ser mais lentas. Bugs ou solicitações de funcionalidades podem levar mais tempo para serem resolvidos ou implementados.
* **Integração com outras ferramentas**: A integração do Tavern com o pytest é muito eficiente, aproveitando toda a flexibilidade e os recursos. No entanto, a integração com outras ferramentas de teste, automação e CI/CD pode não ser tão fluída. Em alguns casos, pode ser necessário desenvolver soluções customizadas ou adaptar plugins para garantir que o Tavern funcione bem com outras ferramentas de monitoramento, relatórios ou pipelines de teste já estabelecidos.
* **Falta de Interface Gráfica (GUI)**: O Tavern não possui uma interface gráfica, o que pode dificultar o uso para usuários que preferem ou precisam de interfaces visuais para gerenciar e executar testes.
* **Ausência de Monitoramento e Servidores Mock**: O Tavern não oferece funcionalidades nativas para monitoramento de APIs ou servidores mock. Isso pode limitar a capacidade de realizar testes mais complexos que envolvem a simulação de respostas de API ou o monitoramento contínuo das interações da API.

## Conclusão
* O Tavern é uma ferramenta para testes de APIs, que combina a simplicidade de uso com a potência de uma estrutura de testes baseada em pytest. Ao oferecer suporte para uma variedade de protocolos e permitir a definição de testes em YAML.
* O Tavern é ideal para cenários onde é necessário testar APIs de forma detalhada, abrangendo não apenas os status codes, mas também o conteúdo das respostas e a lógica interna. Ele é particularmente útil para integração em pipelines de CI/CD devido à sua compatibilidade com pytest, facilitando a automação de testes durante o desenvolvimento e implantação.

## Documentação
[Tavern](https://tavern.readthedocs.io/en/latest/)
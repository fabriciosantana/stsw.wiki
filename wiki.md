# Guia de Uso do Locust

## O que é o Locust?

Locust é uma ferramenta de teste de desempenho/carga de código aberto para HTTP e outros protocolos. Sua abordagem amigável para desenvolvedores permite que você defina seus testes em código Python regular.

Os testes do Locust podem ser executados a partir da linha de comando ou usando sua interface web. A taxa de transferência, os tempos de resposta e os erros podem ser visualizados em tempo real e/ou exportados para análise posterior.

Você pode importar bibliotecas Python regulares em seus testes e, com a arquitetura extensível do Locust, ele é infinitamente expansível. Diferente da maioria das outras ferramentas, o design do seu teste nunca será limitado por uma interface gráfica ou linguagem específica de domínio.

## Pré-requisitos

- Python 3.7 ou superior
- Pip (gerenciador de pacotes Python)

### Instalação

1. Primeiro, certifique-se de ter o **Python** instalado. Para verificar, execute:

    ```bash
    python --version
    ```

2. Instale o **Locust** com o pip:

    ```bash
    pip install locust
    ```

3. Verifique se a instalação foi bem-sucedida:

    ```bash
    locust --version
    ```

## Criando um Teste de Carga com Locust

### 1. Estrutura básica de um teste
Um teste no Locust é definido criando uma classe que herda de `HttpUser` e implementa funções para simular comportamentos de usuários.

Exemplo básico de um arquivo de teste (`locustfile.py`):

```python
from locust import HttpUser, task, between

class MeuTeste(HttpUser):
    wait_time = between(1, 3)  # Intervalo entre requisições

    @task
    def acessar_homepage(self):
        self.client.get("/")  # Simula um GET na página inicial
```

### 2. Explicando o código:
- `HttpUser`: Classe base para definir os usuários virtuais.
- `task`: Decorador usado para definir as ações que o usuário irá realizar.
- `self.client.get("/")`: Faz uma requisição HTTP GET para a página inicial.
- `wait_time = between(1, 3)`: Define o intervalo de tempo entre as ações dos usuários (simula o comportamento real de usuários).

### 3. Executando o Locust

Após criar seu arquivo `locustfile.py`, execute o seguinte comando no terminal:

```bash
locust
```

Isso irá iniciar a interface web do Locust. Agora, você pode acessar `http://localhost:8089` no navegador para configurar o número de usuários e a taxa de crescimento de usuários por segundo.

### 4. Configurando o Teste
Na interface web do Locust, você verá dois campos:

- **Number of total users to simulate**: Quantidade total de usuários simultâneos.
- **Spawn rate**: Quantidade de novos usuários a serem adicionados por segundo.

Após configurar esses campos, clique em **Start Swarming** para iniciar o teste de carga.

## Executando o Locust em Modo Distribuído

Se precisar simular um grande número de usuários, você pode executar o Locust em modo distribuído, com múltiplos workers.

### 1. Inicie o Master Node:
    
```bash
locust -f locustfile.py --master
```

### 2. Inicie um ou mais Workers:

Em outros terminais ou máquinas, execute:

```bash
locust -f locustfile.py --worker --master-host=127.0.0.1
```

Altere `127.0.0.1` para o IP do master, se necessário.

## Relatórios e Resultados

Locust exibe uma interface com gráficos e estatísticas em tempo real durante o teste. Para salvar os resultados em um arquivo, utilize o parâmetro `--csv`:

```bash
locust -f locustfile.py --headless -u 100 -r 10 --run-time 1m --csv=resultado
```

Esse comando executa o Locust sem a interface web (modo headless), simulando 100 usuários, adicionando 10 usuários por segundo, durante 1 minuto. Os resultados serão salvos nos arquivos `resultado_stats.csv` e `resultado_failures.csv`.

## Dicas e Boas Práticas

- **Cenários Realistas**: Crie tarefas que simulem diferentes comportamentos de usuários, usando vários endpoints e ações.
- **Tempos de Espera**: Utilize `wait_time` para simular o tempo que um usuário real demora entre as ações.
- **Modo Distribuído**: Use o modo distribuído se precisar de mais poder de processamento para grandes volumes de usuários.

## Recursos Adicionais

- [Documentação Oficial do Locust](https://docs.locust.io/en/stable/)
- [Exemplos de Cenários de Teste](https://github.com/locustio/locust/tree/master/examples)
```
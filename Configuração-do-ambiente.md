### Passos para Configurar a Estação de Trabalho para a Disciplina de Teste de Software

A seguir, apresento um guia detalhado para configurar sua estação de trabalho para desenvolver um projeto em Python na disciplina de Teste de Software. Este guia inclui a instalação de ferramentas essenciais como Python, Behave, pytest, unittest, e outras bibliotecas necessárias para o desenvolvimento e teste automatizado de software.

### 1. Instalação do Git e Repositórios

**Passo 1: Instalar o Git**
- Se ainda não tiver o Git instalado, faça o download e instale-o:
  - Windows: [Git for Windows](https://gitforwindows.org/)
  - macOS: `brew install git`
  - Linux: `sudo apt-get install git` ou `sudo yum install git`

**Passo 2: Configurar o Git**
- Configure seu nome de usuário e e-mail:
  ```bash
  git config --global user.name "Seu Nome"
  git config --global user.email "seuemail@exemplo.com"
  ```

**Passo 3: Clonar e Gerenciar Repositórios**
- Use o Git para clonar repositórios de projetos e versionar seu código:
  ```bash
  git clone https://github.com/fabriciosantana/stsw
  ```

### 2. Instalação do Python

**Passo 1: Baixar e Instalar o Python**
- Acesse o site oficial do Python: [python.org](https://www.python.org/downloads/).
- Baixe a versão mais recente do Python 3.x para o seu sistema operacional (Windows, macOS, ou Linux).
- Durante a instalação, certifique-se de marcar a opção "Add Python to PATH" para facilitar o uso do Python no terminal.

**Passo 2: Verificar a Instalação**
- Após a instalação, abra o terminal (ou prompt de comando no Windows) e digite:
  ```bash
  python --version
  ```
  ou
  ```bash
  python3 --version
  ```
- Isso deve retornar a versão do Python instalada.

### 3. Instalação do pip e Virtualenv

**Passo 1: Verificar o pip**
- O `pip` é o gerenciador de pacotes do Python. Ele deve ser instalado automaticamente com o Python. Verifique digitando:
  ```bash
  pip --version
  ```

**Passo 2: Instalar o Virtualenv**
- `virtualenv` é uma ferramenta para criar ambientes virtuais isolados para projetos Python. Instale-o com o seguinte comando:
  ```bash
  pip install virtualenv
  ```

**Passo 3: Criar um Ambiente Virtual**
- Navegue até o diretório do seu projeto e crie um ambiente virtual:
  ```bash
  python -m venv .venv
  ```
- Ative o ambiente virtual:
  - No Windows:
    ```bash
    .venv\Scripts\activate
    ```
  - No macOS/Linux:
    ```bash
    source .venv/bin/activate
    ```

### 4. Instalação do Behave e Outras Bibliotecas de Teste

**Passo 1: Instalar o Behave**
- No ambiente virtual ativo, instale o Behave, que é utilizado para o desenvolvimento dirigido por comportamento (BDD):
  ```bash
  pip install behave
  ```

**Passo 2: Instalar o pytest**
- O pytest é um framework de testes poderoso e fácil de usar para Python. Para instalá-lo, execute:
  ```bash
  pip install pytest
  ```

**Passo 3: Verificar a Instalação do pytest**
- Verifique se o pytest foi instalado corretamente:
  ```bash
  pytest --version
  ```

**Passo 4: Instalar o unittest**
- O unittest é um framework de testes integrado ao Python, por isso não requer instalação adicional. Você pode começar a usá-lo diretamente no seu código Python.
- Para verificar a funcionalidade, você pode criar um arquivo de teste com o seguinte conteúdo básico:

```python
import unittest

class TestSample(unittest.TestCase):
    def test_example(self):
        self.assertEqual(1 + 1, 2)

if __name__ == '__main__':
    unittest.main()
```

### 5. Instalação e Configuração de um Editor de Código/IDE

**Passo 1: Escolher e Instalar um Editor de Código**
- Recomendo usar o Visual Studio Code (VS Code) por sua versatilidade e ampla gama de extensões.
  - Baixe e instale o VS Code: [Visual Studio Code](https://code.visualstudio.com/).
  - Configure as extensões necessárias:
    - **Python**: Para suporte ao desenvolvimento em Python.
    - **Pylance**: Para intellisense e autocompletar.
    - **Cucumber**: Para suporte ao BDD com Behave.

**Passo 2: Configurar o Ambiente no VS Code**
- Abra o diretório do projeto no VS Code.
- Certifique-se de que o ambiente virtual esteja ativado no terminal integrado do VS Code.
- Configure o VS Code para usar o Python e o ambiente virtual corretamente.

### 6. Configuração e Execução de Testes

**Passo 1: Escrever e Rodar Testes**
- **Usando behave**: Dentro do diretório dos exercícios, escreva seus casos de testes em Gherkin dentro do diretório features e simplesmente rode o comando:
  ```bash
  behave
  ```
- **Usando pytest**: Dentro do diretório dos exercícios, escreva seus testes em funções e simplesmente rode o comando:
  ```bash
  pytest
  ```
- **Usando unittest**: Dentro do diretório dos exercícios, escreva seus testes dentro de uma classe que herda de `unittest.TestCase`. Rode os testes executando o arquivo de teste diretamente ou usando o comando:
  ```bash
  python -m unittest discover
  ```
**Passo 2: Integrar Testes Automatizados no Pipeline**
- Configure sua integração contínua (CI) para rodar testes automaticamente usando GitHub Actions, GitLab CI/CD, ou outra ferramenta de CI.

### 7. Instalação do Allure e Integração com pytest e Behave

**Passo 1: Instalar o Allure CLI**
- Allure é uma ferramenta que gera relatórios de testes elegantes e compreensíveis. Para instalá-lo:
  - **Windows**:
    - Baixe o Allure CLI de [releases do Allure](https://github.com/allure-framework/allure2/releases).
    - Extraia o arquivo baixado em uma pasta.
    - Adicione o diretório `bin` do Allure à variável de ambiente `PATH` do Windows.
  - **macOS**:
    ```bash
    brew install allure
    ```
  - **Linux**:
    - Baixe e instale o Allure CLI seguindo as instruções na [documentação oficial](https://docs.qameta.io/allure/#_installing_a_commandline).

**Passo 2: Instalar o Allure-Pytest e Allure-Behave**
- Para integrar o Allure com pytest e Behave, instale os pacotes Python necessários:
  ```bash
  pip install allure-pytest
  pip install allure-behave
  ```

**Passo 3: Verificar a Instalação do Allure**
- Verifique se o Allure foi instalado corretamente executando:
  ```bash
  allure --version
  ```

**Passo 4: Executar Testes com Integração do Allure**
- Para pytest:
  - Execute os testes com pytest, especificando o diretório onde o relatório Allure será gerado:
    ```bash
    pytest --alluredir=relatorios/allure
    ```
- Para Behave:
  - Execute os testes com Behave, também especificando o diretório do relatório Allure:
    ```bash
    behave -f allure_behave.formatter:AllureFormatter -o reports/allure
    ```

**Passo 5: Gerar e Visualizar o Relatório Allure**
- Para gerar o relatório Allure:
  ```bash
  allure serve reports/allure
  ```
- Isso iniciará um servidor local e abrirá o relatório Allure no navegador.
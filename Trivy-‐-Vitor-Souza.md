# Guia de Uso do Trivy

## O que é o Trivy?

O Trivy é um scanner de segurança abrangente e versátil, desenvolvido pela Aqua Security. Ele identifica vulnerabilidades conhecidas, configurações incorretas, informações sensíveis e outros problemas de segurança em diversos alvos, sendo uma solução ideal para integrar segurança em pipelines de desenvolvimento.


### Alvos Suportados
O Trivy pode escanear:
- **Imagens de Contêiner**  
- **Sistemas de Arquivos**  
- **Repositórios Git (remotos)**  
- **Imagens de Máquinas Virtuais**  
- **Clusters Kubernetes**  
- **Serviços AWS** 

## Instalação

O Trivy oferece diversas formas de instalação e utilização, adaptando-se a diferentes necessidades e sistemas. Você pode:

- Instalar via gerenciadores de pacotes como **Homebrew**, **apt**, **yum**, **pacman**, **pkg**, entre outros.  
- Baixar o binário diretamente do [[GitHub Releases](https://github.com/aquasecurity/trivy/releases/latest)](https://github.com/aquasecurity/trivy/releases/latest).  
- Executar como um contêiner Docker, usando imagens oficiais.  
- Utilizar ferramentas como **asdf** ou **mise** para instalação e gerenciamento de versões.  
- Compilar a partir do código-fonte disponível no repositório do projeto.  
- Integrar diretamente em IDEs, Kubernetes, ou pipelines CI/CD, aproveitando extensões e plugins.  


## Exemplos de Uso  
### **1. Imagens de Contêiner**  
Analise vulnerabilidades em imagens de contêiner:  
```bash
trivy image <nome_da_imagem>
# Exemplo
trivy image nginx:latest
```

### **2. Infraestrutura como Código (IaC)**  
Detecte configurações incorretas em arquivos como Terraform ou Kubernetes:  
```bash
trivy config --path <caminho_do_arquivo>
# Exemplo
trivy config ./infra
```

### **3. Repositórios Git**  
Varra repositórios remotos para encontrar vulnerabilidades:  
```bash
trivy repo <URL_do_repositório>
# Exemplo
trivy repo https://github.com/aquasecurity/trivy
```

### **4. Sistemas de Arquivos**  
Analise diretórios locais:  
```bash
trivy fs <caminho_do_diretório>
# Exemplo
trivy fs ./projeto
```

## Parâmetros Úteis

- `--severity`: Filtra vulnerabilidades por severidade (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`).
  ```bash
  trivy image --severity HIGH,CRITICAL nginx:latest
  ```

- `--output`: Exporta os resultados para um arquivo.
  ```bash
  trivy image nginx:latest --output resultados.txt
  ```

- `--format`: Define o formato da saída (`table`, `json`, `csv`, etc.).
  ```bash
  trivy image nginx:latest --format json > resultados.json
  ```

## Integração com CI/CD

Você pode usar o Trivy em pipelines de CI/CD para impedir a publicação de artefatos inseguros. Exemplo com o GitHub Actions:

```yaml
name: Trivy Scan

on: [push]

jobs:
  trivy-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do código
        uses: actions/checkout@v3

      - name: Configuração do Trivy
        run: |
          curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/scripts/install.sh | sh

      - name: Varredura de vulnerabilidades
        run: |
          ./trivy image <seu-usuario>/<nome-da-imagem>:<tag>
```

## Relatórios e Resultados

Os resultados das varreduras incluem:

- Nome e versão da vulnerabilidade.
- Links para mais informações sobre a vulnerabilidade.
- Pacote ou configuração afetada.

Exporte os resultados em JSON ou CSV para integração com outras ferramentas ou relatórios.

## Dicas e Boas Práticas

- **Atualize o banco de dados regularmente**: O Trivy utiliza um banco de dados de vulnerabilidades que deve ser atualizado frequentemente:
  ```bash
  trivy --refresh
  ```

- **Integração contínua**: Use o Trivy como parte do pipeline de CI/CD para garantir que vulnerabilidades sejam detectadas antes de chegar à produção.

- **Foco nas severidades mais altas**: Priorize vulnerabilidades `HIGH` e `CRITICAL` para mitigar os riscos mais urgentes.

## Recursos Adicionais

- [[Documentação Oficial do Trivy](https://aquasecurity.github.io/trivy/)](https://aquasecurity.github.io/trivy/)
- [[Repositório no GitHub](https://github.com/aquasecurity/trivy)](https://github.com/aquasecurity/trivy)
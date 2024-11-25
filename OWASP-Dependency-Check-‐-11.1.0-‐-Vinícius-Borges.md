# OWASP Dependency Check - 11.1.0

O OWASP Dependency-Check é uma ferramenta open-source desenvolvida pela OWASP Foundation que ajuda a identificar vulnerabilidades conhecidas em dependências de software, como bibliotecas e frameworks de terceiros usados em aplicações. O Dependency-Check é amplamente utilizado em projetos que buscam melhorar a segurança no ciclo de vida de desenvolvimento de software (SDLC), especialmente em práticas de DevSecOps. A ferramenta pode ser usada através da linha de comando, como plugin de build (Maven/Gradle) ou integrada em ambientes CI/CD.

## ⚙️ Principais Funcionalidades

- Análise de dependências em diversos formatos de projeto
- Identificação de vulnerabilidades conhecidas (CVEs)
- Geração de relatórios em múltiplos formatos (HTML, JSON, CSV)
- Integração com ferramentas de build (Maven, Gradle, etc.)
- Suporte a arquivos de supressão para falsos positivos
- Configuração de threshold CVSS para falha de build

* * *

### **Como Funciona**

#### **1\. Identificação de Dependências**

O Dependency-Check inspeciona o código-fonte, arquivos de configuração e outros componentes do projeto para detectar as dependências utilizadas.

Para cada dependência encontrada, a ferramenta busca **identificadores únicos** que possam ser usados para correlacionar vulnerabilidades. Isso inclui:

-   Nome da biblioteca
-   Versão da biblioteca
-   Hashes do arquivo

#### **3\. Consulta ao Banco de Dados**

O Dependency-Check consulta o **National Vulnerability Database (NVD)** e outras fontes de dados de segurança para verificar se há vulnerabilidades conhecidas associadas às dependências detectadas. Ele utiliza o identificador **CVE (Common Vulnerabilities and Exposures)** para mapear vulnerabilidades específicas.

#### **4\. Avaliação e Relatório**

Com base nas informações coletadas, ele gera relatórios detalhados que incluem:

-   Vulnerabilidades encontradas, categorizadas por severidade (baseado no CVSS score).
-   Recomendações sobre versões mais seguras das dependências.
-   Falsos positivos (quando uma dependência é identificada incorretamente ou está configurada de forma segura).

#### **5\. Integração com Pipelines de CI/CD**

O Dependency-Check pode ser integrado em pipelines de CI/CD, permitindo que as vulnerabilidades sejam identificadas antes do deployment, garantindo maior segurança no software produzido.

* * *

### **Recursos Principais**

-   **Relatórios Detalhados:** Geração de relatórios em formatos como HTML, JSON e XML para fácil análise.
-   **Compatibilidade Multiplataforma:** Suporte para Windows, macOS e Linux.
-   **Atualizações Constantes:** Atualização do banco de dados de vulnerabilidades para garantir a detecção de novos riscos.
-   **Fácil Automação:** Pode ser usado como um plugin em ferramentas como Jenkins, Gradle, e Maven.
* * *

### **Vantagens**

-   Gratuito e open-source.
-   Fácil de usar e integrar em projetos.

### **Desvantagens**

-   Pode gerar falsos positivos.
-   Depende de bases públicas de dados (atrasos podem ocorrer nas atualizações).
-   Pode ser lento em projetos grandes.


## 📦 Instalação

### Windows
1. Baixe o arquivo zip mais recente do [repositório oficial](https://github.com/jeremylong/DependencyCheck/releases)
2. Extraia para um diretório (Ex: `C:\owasp-dc`)
3. Adicione o diretório `bin` ao PATH do sistema (opcional)

### Linux/Mac
```bash
wget https://github.com/jeremylong/DependencyCheck/releases/download/v11.1.0/dependency-check-11.1.0-release.zip
unzip dependency-check-11.1.0-release.zip
```

## 🚀 Uso Básico

### Linha de Comando (Windows)
```cmd
dependency-check.bat --project "Nome do Projeto" --scan C:\caminho\do\projeto --out C:\relatorios
```

### Linha de Comando (Linux/Mac)
```bash
./dependency-check.sh --project "Nome do Projeto" --scan /caminho/do/projeto --out /relatorios
```

### Maven Integration
```xml
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>11.1.0</version>
    <configuration>
        <format>ALL</format>
        <failBuildOnCVSS>8</failBuildOnCVSS>
    </configuration>
</plugin>
```

### Gradle Integration
```gradle
plugins {
    id 'org.owasp.dependencycheck' version '11.1.0'
}
```

## 🛠️ Opções Comuns

| Opção | Descrição |
|-------|-----------|
| --project | Nome do projeto |
| --scan | Diretório/arquivo para analisar |
| --format | Formato do relatório (HTML, JSON, CSV, etc.) |
| --out | Diretório de saída para relatórios |
| --failOnCVSS | Pontuação CVSS para falhar o build |
| --noupdate | Pula atualização do banco de dados |
| --suppression | Arquivo de supressão de falsos positivos |

## 📋 Exemplo de Uso Completo

```bash
dependency-check.bat ^
--project "Webapp" ^
--scan C:\projetos\webapp ^
--format HTML ^
--format JSON ^
--out C:\relatorios ^
--failOnCVSS 7 ^
--exclude C:\projetos\webapp\node_modules ^
--suppression C:\projetos\suppressions.xml
```

## 🚥 Interpretando Resultados

O relatório HTML gerado inclui:
- Lista completa de dependências analisadas
- Vulnerabilidades encontradas com detalhes
- Pontuação CVSS para cada vulnerabilidade
- Recomendações de mitigação
- Referências e links para mais informações

## ⚠️ Boas Práticas

1. Execute regularmente como parte do pipeline CI/CD
2. Mantenha o banco de dados de vulnerabilidades atualizado
3. Configure thresholds CVSS apropriados para seu projeto
4. Use arquivos de supressão para gerenciar falsos positivos
5. Revise e atualize dependências vulneráveis regularmente
6. Mantenha logs das análises para histórico

## 🔗 Links Úteis

- [Documentação Oficial](https://jeremylong.github.io/DependencyCheck/)
- [Repositório GitHub](https://github.com/jeremylong/DependencyCheck)
- [Base de Dados NVD](https://nvd.nist.gov/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)


# SSRFMap - v1.2  
SSRFMap é uma ferramenta de código aberto projetada para realizar testes de segurança explorando vulnerabilidades de **Server-Side Request Forgery (SSRF)** em aplicações web. É ideal para profissionais de segurança e desenvolvedores que desejam identificar e explorar SSRF de forma eficiente.

---

## O que é SSRF?  
Server-Side Request Forgery (SSRF) é uma vulnerabilidade que permite a um atacante manipular o servidor para enviar solicitações a recursos que ele não deveria acessar.  
- **Impactos comuns**:  
  - Escaneamento de portas internas.  
  - Acesso a metadados de serviços em nuvem (ex.: AWS, GCP).  
  - Exfiltração de dados sensíveis.  

---

## Funcionalidades da SSRFMap  
- **Detectar endpoints vulneráveis**: Identifica alvos passíveis de exploração SSRF.  
- **Escaneamento de portas**: Realiza varredura de portas internas através da vulnerabilidade.  
- **Exfiltração de dados**: Extração de informações sensíveis de serviços internos.  
- **Automação de ataques**: Customização de payloads para HTTP, FTP e outros protocolos.  
- **Relatórios claros**: Fornece saída detalhada sobre vulnerabilidades detectadas.  

---

## Vantagens  
- **Automação eficiente**: Economiza tempo na identificação de SSRF em ambientes complexos.  
- **Customização**: Payloads ajustáveis para diferentes protocolos e contextos.  
- **Fácil integração**: Suporte para execução via linha de comando.  
- **Código aberto**: Gratuita, auditável e extensível.  

## Desvantagens  
- **Requer conhecimento técnico**: Necessário entendimento sobre SSRF e redes.  
- **Falsos positivos/negativos**: Pode ser limitado por configurações específicas do servidor.  
- **Não substitui análise manual**: Não cobre cenários extremamente específicos.  

---

## Como usar a SSRFMap  

### Pré-requisitos  
- **Python 3.8 ou superior**  
- Dependências instaladas via `pip`.  

### Instalação  

Clone o repositório:  
```bash
git clone https://github.com/swisskyrepo/SSRFmap.git
cd SSRFmap
```

Instale as dependências:
```bash
pip install -r requirements.txt
```

Execute a ferramenta:
```bash
python3 ssrfmap.py
```

# Exemplo de Uso
## Escaneamento básico:
```bash
python3 ssrfmap.py -u "http://example.com/vulnerable-endpoint?url="
```

## Definindo cabeçalhos personalizados:
```bash
python3 ssrfmap.py -u "http://example.com" --headers '{"User-Agent": "SSRFMap"}'
```

## Escaneamento de portas internas:
```bash
python3 ssrfmap.py -u "http://example.com" --scan
```

## Usando payloads personalizados:
Crie um arquivo com seus payloads e forneça o caminho:
```bash
python3 ssrfmap.py -u "http://example.com" --payloads custom_payloads.txt
```
---

## Recursos Adicionais  
- [Documentação Oficial](https://github.com/swisskyrepo/SSRFmap) 
- [OWASP SSRF Prevention Cheat Sheet](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) 
 
---

## Autor  
[swisskyrepo](https://github.com/swisskyrepo)  

## Licença  
MIT  




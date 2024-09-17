# Framework Coverage (Versão 7.6.1)

**Nome**: Petrus Sampaio  

## Introdução

### O que é o Coverage:

O **coverage.py** é uma ferramenta que mede a cobertura de código durante a execução de testes.  
Ele verifica quais partes do código foram executadas e quais foram omitidas.

### Onde se encaixa na pirâmide de testes:

Principalmente na base da pirâmide, no nível de **testes unitários** e **testes de integração**.

## Principais Funcionalidades

1. **Medição da cobertura**: Mede o percentual de código executado durante os testes.
2. **Relatórios detalhados**: Gera relatórios em **HTML**, **XML**, **JSON** e em **texto simples**.
3. **Análise de código não testado**: Permite ver quais linhas de código não foram cobertas.
4. **Configurações flexíveis**: Configurações por linha de comando ou arquivo `.coveragerc`.
5. **Exclusão de código**: Possibilidade de ignorar trechos específicos do código da análise.

## Abordagens de Teste

### Caixa Preta:

Testes voltados para a funcionalidade sem considerar o código interno.  
O **coverage** complementa esta abordagem ao verificar se o código relacionado foi executado.

### Caixa Branca:

Foco na lógica interna do código, assegurando que todas as linhas, ramos e caminhos sejam cobertos.  
O **coverage** é ideal para esse tipo de análise.

## Demonstração

### Exemplo prático:

Apresentar um teste unitário com `pytest`.  
Demonstrar o uso do **coverage** para medir a cobertura desse teste.

Comandos básicos:

```bash
coverage run -m pytest
coverage report
```bash 

Gerar relatório HTML:
```bash
coverage html
```bash
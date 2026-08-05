# 🏦 Sistema Integrado de Cálculo de Investimento e Análise Numérica

## 📝 Descrição do Projeto
Este sistema é uma solução desenvolvida em Python com foco na aplicação prática de **análise numérica e modelagem matemática**. O repositório reúne algoritmos para resolução de integrais definidas e simulação de rentabilidade patrimonial, integrando os métodos numéricos da **Regra do Trapézio** e **Regra de Simpson (1/3 e 3/8)** para calcular a aproximação de áreas sob curvas e prever o crescimento de investimentos em cenários com taxas contínuas e variáveis.

O projeto foi estruturado para demonstrar como métodos clássicos de cálculo numérico podem ser aplicados em problemas de engenharia, ciência de dados e mercado financeiro. A aplicação centraliza a captura de parâmetros, organiza a execução via módulos independentes e oferece uma interface interativa via linha de comando (CLI) fácil de operar.

---

## ⚙️ Funcionalidades e Métodos Implementados

### 1. 📊 Simulador de Investimentos (`/calculadora_de_investimentos`)
* Simulação de acúmulo de capital e juros ao longo do tempo.
* Projeção de rendimentos para diferentes cenários de aportes e horizontes temporais.
* Estrutura limpa, modularizada e focada em desempenho.

### 2. 📐 Regra do Trapézio (`/regrad_do_trapezio`)
* Approxima a integral definida $\int_{a}^{b} f(x) \,dx$ dividindo a área abaixo da curva em subintervalos trapezoidais.
* Permite ajustar o número de divisões ($n$) para analisar a convergência e redução do erro.
* Ideal para funções com comportamento linear ou variações suaves.

### 3. 📈 Regra de Simpson (`/regra-de-simpson`)
* Utiliza interpolação por polinômios do segundo grau (parábolas) para obter aproximações de maior precisão em relação ao método trapezoidal.
* Excelente para funções não-lineares, minimizando a margem de erro com menos subintervalos.

---

## 🚀 Tecnologias e Conceitos Aplicados
* **Linguagem:** Python 3.x
* **Bibliotecas Padrão:** `math` (manipulação de exponenciais, logaritmos e funções trigonométricas)
* **Conceitos:** Modularização, Reuso de Código, Métodos de Integração Numérica Composta, UX via CLI (Command Line Interface).

---

## 📊 Resultados e Aprendizados

* **Arquitetura e Modularização:** Organização do código em funções bem definidas e reutilizáveis, garantindo legibilidade e facilidade de manutenção.
* **Análise Comparativa de Precisão:** Demonstração prática de como a transição de uma aproximação linear (Trapézio) para uma parabólica (Simpson) impacta a precisão das soluções numéricas.
* **Experiência de Uso (CLI):** Criação de fluxos contínuos de execução e tratamento de entrada de dados, evitando interrupções na execução e facilitando a experiência do usuário.

--
# 🔁 Exercícios com While em Python

Repositório com exercícios de **lógica de programação em Python**, desenvolvidos para praticar estruturas de repetição com `while` e `while True`.

As atividades também utilizam `break`, `continue`, contadores, acumuladores, estruturas condicionais e entrada de dados.

## 📖 Sobre o Projeto

Este projeto reúne exercícios introdutórios sobre laços de repetição em Python.

O laço `while` é utilizado quando um conjunto de instruções precisa ser repetido enquanto determinada condição permanecer verdadeira.

Já o `while True` cria uma repetição contínua, que normalmente é encerrada por meio da instrução `break`.

Os exercícios abordam:

* Contagem de números;
* Interrupção de laços;
* Uso de `continue`;
* Validação de senha;
* Identificação de números pares e ímpares;
* Cadastro contínuo de produtos;
* Soma de valores;
* Controle de limites.

## 🎯 Objetivos

Este projeto foi desenvolvido com os seguintes objetivos:

* Compreender o funcionamento do laço `while`;
* Utilizar repetições condicionais;
* Criar laços com `while True`;
* Interromper repetições com `break`;
* Ignorar uma execução utilizando `continue`;
* Trabalhar com contadores;
* Trabalhar com acumuladores;
* Receber informações do usuário;
* Aplicar estruturas condicionais;
* Validar dados;
* Utilizar operadores aritméticos;
* Fortalecer os fundamentos da lógica de programação.

## 📚 Exercícios Desenvolvidos

### 1. Contagem com Break

O programa realiza uma contagem e interrompe o laço quando o contador chega a um valor específico.

```python
contador = 1

while contador <= 10:
    print(contador)

    if contador == 5:
        break

    contador += 1
```

A instrução `break` encerra imediatamente o laço.

---

### 2. Validação de Senha

O programa solicita uma senha repetidamente até que o valor correto seja informado.

```python
while True:
    senha = input("Digite a senha: ")

    if senha == "1234":
        print("Acesso liberado.")
        break

    print("Senha incorreta.")
```

Nesse exemplo, o número de tentativas não é conhecido antecipadamente.

---

### 3. Uso do Continue

O exercício utiliza `continue` para ignorar um número durante a contagem.

```python
numero = 1

while numero <= 5:
    if numero == 2:
        numero += 1
        continue

    print(numero)
    numero += 1
```

O número 2 não é exibido.

---

### 4. Contagem até o Número 6

O programa apresenta números em sequência e encerra a repetição quando chega ao número 6.

Esse exercício reforça o uso de:

* Contador;
* Condição;
* Incremento;
* `break`.

---

### 5. Contagem sem o Número 5

O programa percorre os números de 1 até 10, mas utiliza `continue` para não exibir o número 5.

---

### 6. Números Ímpares

O programa percorre uma sequência numérica, ignora os números pares e encerra o laço antes de determinado limite.

A verificação utiliza:

```python
numero % 2 == 0
```

Quando o resto da divisão por 2 é igual a zero, o número é par.

---

### 7. Cadastro de Produtos

O programa permite cadastrar produtos continuamente.

A repetição termina quando o usuário digita:

```text
fim
```

Exemplo:

```python
while True:
    produto = input("Digite o nome do produto: ")

    if produto.lower() == "fim":
        print("Cadastro finalizado.")
        break

    print(f"Produto cadastrado: {produto}")
```

---

### 8. Soma até 20

O usuário informa números e o programa acumula os valores até que a soma seja maior ou igual a 20.

```python
soma = 0

while True:
    numero = int(input("Digite um número: "))
    soma += numero

    if soma >= 20:
        break

print(f"Total: {soma}")
```

---

### 9. Soma até 50

O exercício recebe números até que o total alcance ou ultrapasse 50.

Quando isso acontece, o programa informa que o limite foi atingido.

---

### 10. Sistema de Acesso

A atividade atualmente executada solicita uma senha até que o usuário informe:

```text
teste
```

Quando a senha está correta, o sistema exibe:

```text
Acesso liberado
```

Caso contrário, informa:

```text
Senha incorreta
```

## 🧠 Diferença entre Break e Continue

### Break

A instrução `break` encerra completamente o laço:

```python
if contador == 5:
    break
```

### Continue

A instrução `continue` ignora o restante da execução atual e retorna ao início do laço:

```python
if numero == 2:
    numero += 1
    continue
```

## 🛠️ Tecnologias Utilizadas

* Python;
* Visual Studio Code;
* Git;
* GitHub.

## 📂 Estrutura do Projeto

```text
python-exercicios-while/
├── index.py
└── README.md
```

## 🚀 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/ewertonmartinslopes/python-exercicios-while.git
```

### 2. Acesse a pasta

```bash
cd python-exercicios-while
```

### 3. Verifique a instalação do Python

```bash
python --version
```

### 4. Execute o arquivo

```bash
python index.py
```

Em alguns sistemas:

```bash
python3 index.py
```

## 📚 Conceitos Praticados

Durante o desenvolvimento foram utilizados:

* Variáveis;
* Contadores;
* Acumuladores;
* Laço `while`;
* Laço `while True`;
* Estruturas condicionais;
* `break`;
* `continue`;
* Entrada de dados;
* Conversão com `int()`;
* Operadores de comparação;
* Operadores aritméticos;
* Operador de módulo;
* Validação de senha;
* Controle do fluxo de execução.

## 💡 Aprendizados

Este projeto ajudou a compreender como criar repetições em situações nas quais não se sabe antecipadamente quantas vezes o código deverá ser executado.

Também permitiu entender a diferença entre `break` e `continue`.

Esses recursos podem ser utilizados em:

* Sistemas de login;
* Menus interativos;
* Cadastros contínuos;
* Validação de informações;
* Processamento de valores;
* Controle de tentativas.

## ⚠️ Observação

A maioria dos exercícios permanece comentada para que apenas uma atividade seja executada por vez.

Para testar outra atividade, é necessário remover os comentários do exercício desejado ou separar cada atividade em um arquivo próprio.

## 🔮 Melhorias Futuras

O projeto poderá receber:

* Separação dos exercícios em arquivos;
* Menu para escolher a atividade;
* Organização com funções;
* Tratamento de entradas inválidas;
* Limite de tentativas de senha;
* Cadastro de produtos em uma lista;
* Exibição dos produtos cadastrados;
* Testes automatizados;
* Padronização das mensagens;
* Documentação de cada exercício.

## 📌 Finalidade

Este projeto foi desenvolvido como parte das atividades do curso **Técnico em Desenvolvimento de Sistemas**.

O repositório integra meu portfólio e registra minha evolução em Python, estruturas de repetição e lógica de programação.

## 👨‍💻 Autor

**Ewerton Martins Lopes**

Estudante do curso Técnico em Desenvolvimento de Sistemas e desenvolvedor Full Stack em formação.

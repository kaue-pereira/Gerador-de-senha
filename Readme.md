
## 🔐 Password Generator (Gerador de Senhas)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)

### Um script Python simples e eficiente para gerar senhas aleatórias seguras, utilizando letras, números e caracteres especiais.

## 🚀 Como funciona?
### O script solicita ao usuário a quantidade de dígitos desejada e gera uma combinação aleatória baseada na tabela ASCII e na biblioteca string do Python.

## 🛠️ Tecnologias Utilizadas
```bash 
Linguagem: Python

Bibliotecas: random, string
```
### 📝 Como usar
Certifique-se de ter o Python instalado.

Clone o repositório ou baixe o arquivo gerador de senha.py.

## Execute o comando:

   ```Bash
    python "gerador de senha.py"
    digite o número de caracteres desejado quando solicitado.
```

## 📌 Diferenciais Técnicos
Validação de entrada para garantir que apenas números sejam aceitos.

Uso de string.punctuation para incluir símbolos de segurança.

Lógica limpa e modularizada em funções.

## 🛡️ Nota de Segurança
### Atenção: Este script utiliza a biblioteca random do Python, que gera números pseudoaleatórios. Para projetos que exigem segurança real (como sistemas de login ou transações), o recomendável é utilizar a biblioteca secrets, que é criptograficamente segura.
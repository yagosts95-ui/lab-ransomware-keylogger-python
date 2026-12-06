# DESAFIO: Simulação de Ransomware e Keylogger em Python

## 📋 Sobre o Projeto

Projeto prático desenvolvido como parte do desafio da [DIO](https://www.dio.me/), utilizando **Python 3** para simular, em ambiente 100% controlado, o comportamento de dois tipos clássicos de malware: **Ransomware** e **Keylogger**. O foco principal é compreender como essas ameaças operam internamente para aprender a detectá-las, preveni-las e mitigá-las.

> ⚠️ **Aviso Legal:** Este projeto foi realizado exclusivamente em ambiente de laboratório controlado, com fins educacionais. Nunca utilize estas técnicas em sistemas sem autorização expressa.

---

## 📂 Estrutura do Repositório

```text
lab-ransomware-keylogger-python/
├── README.md                           ← Documentação completa do projeto
├── .gitignore                          ← Regras para ignorar arquivos temporários e .venv
├── images/                             ← Evidências dos testes realizados
├── test_files/                         ← Arquivos fictícios usados nos testes controlados
│   ├── dados_confidenciais             ← Arquivo de texto simulado
│   └── senhas.txt                      ← Arquivo de credenciais fictícias
├── ransomware.py                       ← Script de simulação do ransomware
└── descriptografar.py                  ← Script para reversão da criptografia
```

---

## 🖥️ Ambiente Utilizado

| Componente | Especificação | Função |
| :--- | :--- | :--- |
| **Sistema Operacional** | Windows | Ambiente de laboratório local |
| **Linguagem** | Python 3 (`.venv` isolado) | Execução dos scripts de simulação |
| **Biblioteca** | `cryptography` (`Fernet`) | Criptografia simétrica AES-128 com HMAC |
| **Biblioteca** | `os` | Varredura de diretórios e manipulação de caminhos |
| **Versionamento** | Git & GitHub | Controle de versão e portfólio |

---

## 🔐 Cenário 1: Ransomware Simulado (`ransomware.py`)

Neste cenário, foi simulado o sequestro controlado de arquivos dentro da pasta isolada `test_files/`, utilizando criptografia simétrica **Fernet**:

1. **`gerar_chave()`:** Gera uma chave aleatória e a salva em modo binário (`"wb"`) no arquivo `chave.key`.
2. **`carregar_chave()`:** Lê a chave binária (`"rb"`) de `chave.key` para uso em memória.
3. **`criptografar_arquivo(arquivo, chave)`:** Lê os bytes originais do alvo, aplica `f.encrypt(dados)` e sobrescreve o arquivo com o conteúdo cifrado.
4. **`encontrar_arquivos(diretorio)`:** Percorre recursivamente `test_files/` com `os.walk()`, ignorando o próprio script (`ransomware.py`) e arquivos `.key`.
5. **`criar_mensagem_resgate()`:** Gera o arquivo `LEIA ISSO.txt` simulando a nota de extorsão exibida após o ataque.
6. **`main()`:** Orquestra o fluxo completo e exibe a confirmação no terminal.

### Implementação do Código

![Código do Ransomware - Parte 1](images/01-ransomware-codigo-parte1.jpg)

![Código do Ransomware - Parte 2](images/02-ransomware-codigo-parte2.jpg)

### Execução e Resultados

**1. Estado inicial dos arquivos de teste (`test_files/`):**

![Arquivo senhas.txt antes da criptografia](images/03-teste-antes-senhas.png)

![Arquivo dados_confidenciais antes da criptografia](images/04-teste-antes-dados.jpg)

**2. Comando utilizado no ambiente virtual (`.venv`):**

```powershell
python .\ransomware.py
```

![Execução do ransomware.py no terminal](images/05-execucao-ransomware.jpg)

**3. Resultado:** Arquivos cifrados, chave simétrica gerada em `chave.key` e nota de resgate criada em `LEIA ISSO.txt`:

`Ransomware executado! Arquivos Criptografados!`

![Arquivo dados_confidenciais criptografado](images/06-arquivo-criptografado.jpg)

![Chave simétrica gerada em chave.key](images/07-chave-gerada.jpg)

![Nota de resgate gerada em LEIA ISSO.txt](images/08-mensagem-resgate.jpg)

### Caminho Inverso: Descriptografia (`descriptografar.py`)

Para reverter o impacto da simulação, o script `descriptografar.py` carrega a mesma chave simétrica (`chave.key`) e aplica `f.decrypt(dados)` sobre os arquivos em `test_files/`, restaurando os bytes originais em modo binário (`"rb"` / `"wb"`).

* **Dependência da chave:** Sem o arquivo exato `chave.key`, a descriptografia falha (`InvalidToken`) — reforçando por que backups isolados e imutáveis são indispensáveis em cenários reais.

```powershell
python .\descriptografar.py
```

`Arquivos descriptografados com sucesso!`

![Código do script descriptografar.py](images/11-descriptografar-codigo.jpg)

![Execução do descriptografar.py no terminal](images/09-execucao-descriptografar.jpg)

![Arquivos de teste restaurados ao estado original](images/10-arquivos-restaurados.jpg)

---

## ⌨️ Cenário 2: Keylogger Simulado

*Em desenvolvimento conforme avanço das aulas.*

---

## 🛡️ Medidas de Mitigação e Prevenção

*Será documentada ao final dos experimentos, cobrindo antivírus/EDR, firewall, sandboxing, política de backups isolados e conscientização do usuário.*

---

## 💡 Principais Aprendizados

*Será preenchida ao final dos experimentos.*

---

## 🔗 Referências

* [DIO](https://www.dio.me/)
* [Python – Documentação Oficial](https://docs.python.org/3/)
* [Cryptography (Fernet)](https://cryptography.io/)
* [pynput – Documentação](https://pypi.org/project/pynput/)
* [smtplib – Documentação Oficial](https://docs.python.org/3/library/smtplib.html)

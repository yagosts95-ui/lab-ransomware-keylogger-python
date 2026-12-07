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
├── descriptografar.py                  ← Script para reversão da criptografia
└── KEYLOGGER/                          ← Scripts de simulação do keylogger
    ├── keylogger.pyw                   ← Captura de teclas em arquivo local (modo furtivo)
    └── keylogger_email.pyw             ← Captura com envio automático via SMTP
```

---

## 🖥️ Ambiente Utilizado

| Componente | Especificação | Função |
| :--- | :--- | :--- |
| **Sistema Operacional** | Windows | Ambiente de laboratório local |
| **Linguagem** | Python 3 (`.venv` isolado) | Execução dos scripts de simulação |
| **Biblioteca** | `cryptography` (`Fernet`) | Criptografia simétrica AES-128 com HMAC |
| **Biblioteca** | `os` | Varredura de diretórios e manipulação de caminhos |
| **Biblioteca** | `pynput` | Monitoramento de eventos globais de teclado |
| **Biblioteca** | `smtplib` / `email.mime` | Envio automatizado de relatórios via SMTP |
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

## ⌨️ Cenário 2: Keylogger Simulado (`KEYLOGGER/`)

Neste cenário, foi simulada a captura de eventos de teclado em ambiente controlado, evoluindo de um registro local em arquivo `.txt` até a execução furtiva (`.pyw`) e o envio automatizado por e-mail via SMTP.

### 1. Captura Local e Modo Furtivo (`keylogger.pyw`)

* **Captura com `pynput`:** O listener intercepta teclas pressionadas (`on_press`), grava caracteres comuns em `log.txt` e trata teclas especiais (`space`, `enter`, `tab`, `backspace`, `esc`), ignorando modificadores como `shift`, `ctrl` e `alt`.
* **Execução Furtiva (`.pyw`):** Ao renomear o script de `.py` para `.pyw`, o Windows executa o código via `pythonw.exe` em segundo plano, sem exibir janela de terminal.

![Teste de digitação em ambiente controlado](images/12-keylogger-teste-digitacao.png)

![Teclas capturadas registradas em log.txt](images/13-keylogger-log-capturado.jpg)

![Renomeação para keylogger.pyw (modo furtivo)](images/14-keylogger-pyw-furtivo.jpg)

### 2. Envio Automático por E-mail (`keylogger_email.pyw`)

* **Agendamento com `Timer`:** A função `enviar_email()` é disparada periodicamente a cada 60 segundos usando `threading.Timer`, enviando o conteúdo acumulado na variável `log` via `smtplib.SMTP("smtp.gmail.com", 587)` com `starttls()` e limpando o buffer após o envio.
* *(Nota de segurança: nenhuma credencial ou senha de aplicativo real foi incluída no repositório público.)*

![Código do keylogger_email.pyw - Parte 1](images/15-keylogger-email-codigo-parte1.jpg)

![Código do keylogger_email.pyw - Parte 2](images/16-keylogger-email-codigo-parte2.jpg)

![Execução do keylogger_email.pyw](images/17-keylogger-email-execucao.jpg)

![E-mails recebidos na caixa de entrada de teste](images/18-keylogger-email-caixa-entrada.jpg)

![Conteúdo capturado recebido no e-mail de teste](images/19-keylogger-email-conteudo-capturado.jpg)

---

## 🛡️ Medidas de Prevenção, Mitigação e Defesa

Compreender na prática como ameaças como **Ransomware** e **Keyloggers** são construídas e executadas evidencia que a segurança eficaz depende de uma abordagem em camadas (*Defense in Depth*), unindo controles técnicos, monitoramento contínuo e conscientização humana — tanto em ambientes corporativos quanto no uso pessoal.

### 1. Controles Técnicos e Monitoramento Comportamental
* **Integridade de Software e Atualizações:** Manter sistemas operacionais, firewalls e soluções antimalware rigorosamente atualizados fecha brechas conhecidas. Igualmente crítico é evitar softwares piratas ou *"crackeados"*, que frequentemente funcionam como vetores diretos de infecção e exigem a desativação das proteções nativas do sistema.
* **Detecção Baseada em Comportamento (EDR):** Como antivírus tradicionais baseados apenas em assinaturas podem falhar diante de códigos recém-criados ou ofuscados, o monitoramento comportamental é indispensável. Padrões anômalos — como processos realizando leitura e escrita massiva em disco, elevação repentina de entropia (criptografia em lote de arquivos) ou chamadas de API para interceptação global de teclado (*hooks*) — funcionam como indicadores críticos para bloqueio automático.
* **Contenção e Resiliência de Dados:** Manter backups isolados e imutáveis (seguindo a regra 3-2-1), aplicar o princípio do menor privilégio nas contas de usuário e utilizar Autenticação Multifator (MFA) garantem que, mesmo diante de uma falha pontual ou captura de credenciais, o impacto operacional seja contido.

### 2. Fator Humano e Isolamento de Ambiente
* **Conscientização contra Engenharia Social:** A maioria dos incidentes reais não começa com uma falha técnica complexa, mas com a exploração da confiança humana por meio de *phishing*, anexos maliciosos e links falsos. Treinamento contínuo e postura crítica diante de solicitações urgentes ou arquivos inesperados reduzem drasticamente a superfície de ataque.
* **Uso de Máquinas Virtuais e Sandboxing:** Sempre que houver necessidade de analisar ou executar arquivos de origem duvidosa, a prática recomendada é utilizar ambientes isolados (máquinas virtuais sem compartilhamento de rede ou *sandboxes*). Dessa forma, qualquer comportamento malicioso fica confinado ao ambiente de teste, preservando os arquivos reais e a rede local.

---

## 💡 Conclusão

> **Conhecimento, conscientização e boas práticas constituem a linha de defesa mais eficaz contra malwares.** Entender a anatomia de um ataque — da varredura e entrega furtiva até a execução e exfiltração — permite antecipar vetores de risco e implementar defesas proativas antes que o incidente ocorra.

---

## 🔗 Referências

* [DIO](https://www.dio.me/)
* [Python – Documentação Oficial](https://docs.python.org/3/)
* [Cryptography (Fernet)](https://cryptography.io/)
* [pynput – Documentação](https://pypi.org/project/pynput/)
* [smtplib – Documentação Oficial](https://docs.python.org/3/library/smtplib.html)

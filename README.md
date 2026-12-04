# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio de Segurança da Informação (DIO), com o objetivo de implementar um ambiente controlado de laboratório, simular cenários reais de ataques de força bruta e *password spraying* em serviços vulneráveis, documentar as evidências obtidas e propor medidas de mitigação.

> **Aviso Legal:** Todos os testes e comandos documentados neste repositório foram executados exclusivamente em ambiente virtual isolado (*Host-Only*) para fins estritamente educacionais.

---

## 📋 Índice

1. [Arquitetura do Ambiente de Laboratório](#1-arquitetura-do-ambiente-de-laboratório)
2. [Ferramentas e Wordlists Utilizadas](#2-ferramentas-e-wordlists-utilizadas)
3. [Cenários de Ataque Executados](#3-cenários-de-ataque-executados)
   - [Cenário 1: Força Bruta no Serviço FTP](#cenário-1-força-bruta-no-serviço-ftp)
   - [Cenário 2: Automação de Tentativas em Formulário Web (DVWA)](#cenário-2-automação-de-tentativas-em-formulário-web-dvwa)
   - [Cenário 3: Enumeração de Usuários e Password Spraying em SMB](#cenário-3-enumeração-de-usuários-e-password-spraying-em-smb)
4. [Resultados e Evidências](#4-resultados-e-evidências)
5. [Recomendações de Mitigação e Defesa](#5-recomendações-de-mitigação-e-defesa)
6. [Conclusão e Aprendizados](#6-conclusão-e-aprendizados)

---

## 1. Arquitetura do Ambiente de Laboratório

O ambiente foi configurado utilizando o **Oracle VirtualBox** com duas máquinas virtuais conectadas em rede interna isolada (**Host-Only Adapter**), garantindo que nenhum tráfego de ataque atingisse redes externas[cite: 2, 3]:

| Máquina Virtual | Sistema Operacional | Papel no Laboratório | Endereço IP (Exemplo) |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux (64-bit) | Execução de reconhecimento, enumeração e ataques com Medusa[cite: 1, 2, 3] | `192.168.56.101` |
| **Alvo (Vítima)** | Metasploitable 2 | Hospedagem de serviços intencionalmente vulneráveis (FTP, SMB, DVWA)[cite: 2, 3] | `192.168.56.102` |

*(Observação: Ajuste os endereços IP acima caso as suas VMs tenham recebido numeração diferente no VirtualBox).*

---

## 2. Ferramentas e Wordlists Utilizadas

### Ferramentas
* **Nmap:** Descoberta de portas abertas e identificação de versões dos serviços ativos no alvo.
* **Enum4linux:** Enumeração de contas de usuários e compartilhamentos no serviço SMB[cite: 1, 3].
* **Medusa:** Ferramenta modular e paralela de quebra de autenticação utilizada para testes de força bruta e *password spraying*.

### Estrutura do Repositório e Wordlists
Os arquivos de dicionário (`wordlists`) criados e utilizados durante os testes estão disponíveis neste repositório[cite: 1, 4, 5, 6, 7, 8, 9, 10]:

* `users.txt` — Lista básica de usuários comuns para testes iniciais (`user`, `msfadmin`, `admin`, `root`).
* `pass.txt` — Lista de senhas fracas e padrão (`123456`, `password`, `qwerty`, `msfadmin`).
* `smb_users.txt` — Lista completa de usuários extraídos durante a enumeração SMB (`enum4linux`).
* `smb-users.txt` — Lista filtrada com contas válidas selecionadas para o ataque SMB (`user`, `msfadmin`, `service`).
* `senhas_spray.txt` / `senhas.spray.txt` — Dicionários enxutos de senhas comuns aplicados na técnica de *password spraying* (`123456`, `password`, `msfadmin`, `Welcome123`).

---

## 3. Cenários de Ataque Executados

### Reconhecimento Inicial
Antes dos ataques, foi realizado um escaneamento no alvo para confirmar a disponibilidade dos serviços FTP (porta 21), HTTP/DVWA (porta 80) e SMB (portas 139/445):
```bash
nmap -sV 192.168.56.102
``` 

### Cenário 1: Força Bruta no Serviço FTP
O protocolo FTP transmite credenciais em texto claro e, por padrão no Metasploitable 2, não possui bloqueio após tentativas falhas. Utilizou-se o módulo `ftp` do Medusa cruzando as listas `users.txt` e `pass.txt`:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp
```

Parâmetros utilizados:

-h: IP do host alvo.

-U: Arquivo contendo a lista de usuários (users.txt).

-P: Arquivo contendo a lista de senhas (pass.txt).

-M: Módulo do serviço alvo (ftp).

### Cenário 2: Automação de Tentativas em Formulário Web (DVWA)
Para testar aplicações web, utilizou-se o módulo web-form do Medusa direcionado à página de login do DVWA (Damn Vulnerable Web Application) com nível de segurança configurado em Low:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M web-form -m FORM:"dvwa/login.php" -m DENY-SIGNAL:"Login failed" -m FORM-DATA:"post?username=&password=&Login=Login"
```

Validação: O Medusa identifica o sucesso da autenticação quando a resposta HTTP deixa de retornar a mensagem de erro definida em DENY-SIGNAL.

### Cenário 3: Enumeração de Usuários e Password Spraying em SMB
Diferente da força bruta tradicional (que testa muitas senhas para um único usuário e costuma bloquear contas), o Password Spraying testa poucas senhas muito comuns contra uma lista ampla de usuários válidos.

### Enumeração de usuários via SMB:

```bash
enum4linux -U 192.168.56.102 > enum4_output.txt
```

A partir da saída gerada (enum4_output.txt), foram extraídos os nomes de usuários do sistema (smb_users.txt e smb-users.txt).

### Execução do Password Spraying com Medusa:
```bash
medusa -h 192.168.56.102 -U smb-users.txt -P senhas_spray.txt -M smbnt
```
 
O módulo smbnt realiza a autenticação contra o serviço Samba/SMB utilizando as senhas da wordlist senhas_spray.txt.



### 4. Resultados e Evidências 

Durante os testes em laboratório, o Medusa identificou credenciais válidas devido ao uso de senhas fracas e padrão de fábrica:

Serviço Testado   Usuário Encontrado    Senha Identificada   Status da Validação
FTP               msfadmin              msfadmin             Acesso validado via cliente
DVWA              admin                 password             Login realizado com sucesso no painel web
SMB               msfadmin / user       msfadmin / 123456    Autenticação confirmada no serviço Samba



### 5. Recomendações de Mitigação e Defesa

Para proteger ambientes reais contra os ataques simulados neste projeto, recomendam-se as seguintes contramedidas:

Política de Senhas Fortes: Exigir senhas complexas (mínimo de 12 caracteres, combinando letras maiúsculas, minúsculas, números e símbolos) e proibir o uso de senhas padrão ou previsíveis (123456, password, nomes de usuário).

Autenticação Multifator (MFA): Adicionar um segundo fator de autenticação em serviços web e acessos remotos, impedindo o acesso mesmo que a senha seja comprometida.

Desativação de Protocolos Inseguros e Restrição de Enumeração: Substituir FTP por SFTP ou FTPS (com tráfego criptografado) e restringir enumeração de usuários no SMB.

Monitoramento e Alertas (SIEM): Configurar logs de auditoria para detectar picos de falhas de autenticação vindos de um mesmo IP (força bruta) ou distribuídos entre várias contas (password spraying).



### 6. Conclusão e Aprendizados
A realização deste desafio permitiu compreender na prática como atacantes exploram falhas de configuração básica, serviços legados e senhas fracas através da automação com ferramentas como o Medusa. Além da execução ofensiva em ambiente controlado, o projeto reforçou a importância da enumeração prévia para aumentar a precisão dos testes e demonstrou como medidas simples como bloqueio de tentativas, restrição de enumeração SMB e políticas de senha mitigam eficazmente esse vetor de ataque.


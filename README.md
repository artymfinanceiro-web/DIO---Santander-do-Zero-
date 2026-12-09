# Desafio Prático — Enumeração e Teste de Autenticação (Medusa / SMB)

Repositório criado para a entrega do desafio prático de cibersegurança no ambiente **Kali Linux**, documentando a preparação de listas (wordlists), execução de testes de autenticação com **Medusa** e observações de segurança.

> **Aviso:** Este laboratório foi executado exclusivamente em ambiente virtualizado e controlado para fins educacionais e de prática defensiva/ofensiva autorizada.

---

## Ambiente e Ferramentas

* **Sistema operacional atacante:** Kali Linux (terminal Zsh / Bash)
* **Ferramenta principal:** Medusa (`medusa` v2.3)
* **Alvo de laboratório:** `192.168.56.101` (ambiente de rede local / laboratório)
* **Suporte / referência:** Wordlists locais (`smb.users.txt`, `senhas_spray.txt`) e navegador no Kali para análise web/laboratório

---

## Etapas Realizadas

### 1. Preparação das Wordlists
Criação e organização das listas de possíveis usuários e senhas para o teste:

* Arquivo de usuários: `smb.users.txt`
* Arquivo de senhas (password spraying / dicionário): `senhas_spray.txt`

Exemplo de criação da lista de senhas no terminal:

```bash
echo -e "password\n123456\nWelcome123\nhmsfadmin" > senhas_spray.txt
```

### 2. Execução do Medusa no Serviço SMB
Comando utilizado para testar autenticação SMB (`smbnt`) contra o host alvo:

```bash
medusa -h 192.168.56.101 -U smb.users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Parâmetros principais:**
* `-h 192.168.56.101`: endereço IP do alvo.
* `-U smb.users.txt`: caminho da lista de usuários.
* `-P senhas_spray.txt`: caminho da lista de senhas.
* `-M smbnt`: módulo de autenticação SMB/NT.
* `-t 2` / `-T 50`: controle de paralelismo/threads.

### 3. Verificação e Troubleshooting
Durante a execução, foram validados detalhes importantes do ambiente de linha de comando:
* Conferência exata dos nomes dos arquivos no diretório (`smb.users.txt` vs. `senhas_spray.txt`) para evitar erros de arquivo não encontrado (`No such file or directory`).
* Confirmação do IP correto do alvo em laboratório (`192.168.56.101`).

---

## Organização do Repositório

* `README.md`: documentação completa do desafio, comandos e conclusões.
* `wordlists/`: listas de usuários e senhas utilizadas nos testes.
* `images/`: capturas de tela da execução e dos resultados.

---

## Principais Aprendizados e Mitigações

* **Senhas fracas e previsíveis:** listas curtas com senhas comuns mostram como credenciais padrão ou simples aumentam a superfície de ataque.
* **Políticas de bloqueio e monitoramento:** em ambientes reais, tentativas repetidas de autenticação devem ser monitoradas por logs (SIEM/IDS) e protegidas com políticas de bloqueio/MFA e autenticação forte.

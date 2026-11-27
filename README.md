# 🛡️ Auditoria de Segurança e Simulação de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido como parte do desafio da **DIO (Digital Innovation One)** com o objetivo de explorar técnicas de ataques baseados em credenciais (Brute Force e Password Spraying) em ambiente controlado e propor medidas defensivas de mitigação.

> ⚠️ **Aviso Legal:** Todos os testes documentados neste repositório foram realizados exclusivamente em ambiente virtualizado, isolado (rede *Host-Only*) e intencionalmente vulnerável, estritamente para fins educacionais.

---

## 🖥️ Topologia do Ambiente

O laboratório foi provisionado no **VirtualBox** utilizando uma rede interna isolada (`Host-Only Adapter - vboxnet0`):

| Máquina Virtual | Sistema Operacional | Papel | IP Utilizado |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Auditoria e execução dos testes | `192.168.56.101` |
| **Alvo** | Metasploitable 2 | Servidor com serviços vulneráveis (FTP, DVWA, SMB) | `192.168.56.102` |

---

## 🔍 1. Reconhecimento Inicial

Mapeamento de portas e versões de serviços ativos no alvo utilizando `Nmap`:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102

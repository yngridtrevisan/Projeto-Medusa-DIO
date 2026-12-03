# Projeto Medusa - DIO

# 🛡️ Auditoria de Credenciais e Simulação de Ataques de Força Bruta com Kali Linux e Medusa

![Kali Linux](https://img.shields.io/badge/Kali_Linux-268BEE?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Nmap](https://img.shields.io/badge/Recon-Nmap_7.99-4682B4?style=for-the-badge)
![Medusa](https://img.shields.io/badge/Brute_Force-Medusa_v2.3-B22222?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-2EA44F?style=for-the-badge)

> **⚠️ Aviso Legal e Ético:** Este projeto foi desenvolvido exclusivamente em um ambiente de laboratório isolado (rede local virtualizada) para fins educacionais e de capacitação em Segurança da Informação (Desafio Prático DIO). Nenhuma técnica aqui descrita deve ser aplicada contra sistemas, redes ou aplicações sem autorização formal e explícita do proprietário.

---

## 📑 Sumário
1. [Visão Geral e Objetivos](#-visão-geral-e-objetivos)
2. [Arquitetura e Topologia do Laboratório](#-arquitetura-e-topologia-do-laboratório)
3. [Metodologia de Auditoria Aplicada](#-metodologia-de-auditoria-aplicada)
4. [Fase 1: Reconhecimento e Enumeração de Superfície](#-fase-1-reconhecimento-e-enumeração-de-superfície)
5. [Fase 2: Cenário 1 — Força Bruta no Serviço FTP (Porta 21)](#-fase-2-cenário-1--força-bruta-no-serviço-ftp-porta-21)
6. [Fase 3: Cenário 2 — Automação em Formulário Web (DVWA)](#-fase-3-cenário-2--automação-em-formulário-web-dvwa)
7. [Fase 4: Cenário 3 — Enumeração e Password Spraying em SMB (Porta 445)](#-fase-4-cenário-3--enumeração-e-password-spraying-em-smb-porta-445)
8. [Análise de Risco e Medidas de Hardening](#-análise-de-risco-e-medidas-de-hardening)
9. [Lições Aprendidas](#-lições-aprendidas)

---

## 🎯 Visão Geral e Objetivos

Falhas na gestão de identidades, uso de credenciais padrão e ausência de mecanismos de bloqueio contra tentativas repetidas de autenticação estão entre os principais vetores de comprometimento inicial em ambientes corporativos. Este projeto documenta uma auditoria prática completa realizada contra um alvo vulnerável (**Metasploitable 2**), utilizando **Kali Linux** e a ferramenta modular **Medusa** para simular três cenários distintos de ataque:

* **Força Bruta em FTP (`vsFTPd 2.3.4`)** na porta `21/tcp`[cite: 15, 20];
* **Automação de Tentativas em Formulário Web (`DVWA`)** via módulo `web-form` sobre HTTP[cite: 14, 16];
* **Enumeração de Usuários (`enum4linux`) e Password Spraying em SMB (`Samba 3.0.20`)** na porta `445/tcp`, seguido de validação de acesso aos compartilhamentos via `smbclient`[cite: 13, 18, 21].

---

## 🖥️ Arquitetura e Topologia do Laboratório

As máquinas virtuais foram provisionadas no **Oracle VM VirtualBox** e conectadas em uma rede local isolada com o endereço `192.168.56.101/24` na interface `eth0` do alvo (`MAC: 08:00:27:b6:cc:3c`).

```text
+-----------------------------------+          Rede Isolada (192.168.56.0/24)          +-----------------------------------+
|         MÁQUINA ATACANTE          |  =============================================>  |           MÁQUINA ALVO            |
|            Kali Linux             |   1. Reconhecimento: ICMP (ping) & Nmap          |         Metasploitable 2          |
|                                   |   2. Vetor 1: Brute Force FTP (21/tcp)           |      IP: 192.168.56.101/24        |
|    Ferramentas: Nmap, Medusa,     |   3. Vetor 2: Brute Force Web / DVWA (80/tcp)    |   Serviços: vsFTPd, Apache/DVWA,  |
|    enum4linux, ftp, smbclient     |   4. Vetor 3: Enum4linux + SMB Spray (445/tcp)   |             Samba 3.0.20          |
+-----------------------------------+                                                  +-----------------------------------+

# 🔐 Projeto: Simulação de Ataques de Força Bruta com Medusa e Kali Linux
Este projeto foi desenvolvido como parte do desafio da DIO no Santander Bootcamp Cibersegurança 2025.  


## 📖 Descrição
Este projeto foi desenvolvido como parte do desafio da DIO no **Santander Bootcamp Cibersegurança 2025**.  
O objetivo é **simular ataques de força bruta** em ambientes controlados utilizando **Kali Linux** e a ferramenta **Medusa**, explorando vulnerabilidades em serviços como **FTP, DVWA (Web)** e **SMB**.  
Além disso, são propostas **medidas de mitigação** para fortalecer a segurança dos sistemas.

---

## ⚙️ Ambiente de Testes
- **VirtualBox** com duas VMs:
  - 🐉 Kali Linux (máquina atacante)
  - 💻 Metasploitable 2 (máquina vulnerável)
- Rede configurada em modo **host-only** para isolamento.

---

## 🛠️ Ferramentas Utilizadas
- **Kali Linux** – distribuição voltada para testes de segurança.
- **Medusa** – ferramenta de brute force rápida e modular.
- **DVWA (Damn Vulnerable Web Application)** – aplicação web vulnerável para testes.
- **Nmap** – para enumeração de serviços e usuários.
- **Wordlists** personalizadas criadas para os testes.

---

## 🔍 Cenários de Ataque
1. **FTP Brute Force**
   - Comando exemplo:
     ```bash
     medusa -h <IP> -u <usuario> -P wordlist.txt -M ftp
     ```
   - Resultado: acesso obtido com credenciais fracas.

2. **Formulário Web (DVWA)**
   - Automação de tentativas em login web.
   - Teste com wordlist simples.

3. **Password Spraying em SMB**
   - Enumeração de usuários com `nmap`.
   - Teste de senhas comuns em múltiplos usuários.

---

## ✅ Resultados e Aprendizados
- Identificação de credenciais fracas em serviços básicos.
- Demonstração prática de como ataques automatizados funcionam.
- Reflexão sobre a importância de:
  - Senhas fortes e únicas.
  - Políticas de bloqueio após tentativas falhas.
  - Uso de autenticação multifator.

---

## 🛡️ Recomendações de Mitigação
- Implementar **MFA (Multi-Factor Authentication)**.
- Definir **políticas de complexidade de senha**.
- Monitorar e bloquear **tentativas repetidas de login**.
- Manter sistemas e serviços sempre atualizados.

---

## 📚 Recursos Consultados
- [Kali Linux – Site Oficial](https://www.kali.org/)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa – Documentação](http://foofus.net/goons/jmk/medusa/medusa.html)
- [Nmap – Manual Oficial](https://nmap.org/book/man.html)
- [GitHub Markdown Guide](https://www.markdownguide.org/)

---

## 👨‍💻 Autor
Projeto desenvolvido por SIDNEI A. SILVA como parte do desafio da DIO.  
Bootcamp: **Santander Cibersegurança 2025**

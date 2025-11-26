Este documento apresenta a execução prática de testes de força bruta utilizando o sistema operacional Kali Linux e a ferramenta Medusa, direcionados a serviços vulneráveis disponibilizados na máquina virtual Metasploitable 2. O objetivo deste projeto é demonstrar, de forma técnica e controlada, como funcionam ataques automatizados em ambientes vulneráveis, reforçando conceitos fundamentais de auditoria, segurança ofensiva e mitigação de riscos. A atividade foi realizada em ambiente isolado, exclusivamente para fins acadêmicos e de capacitação em cibersegurança.

Arquitetura do Ambiente
Foram utilizadas duas máquinas virtuais configuradas no VirtualBox, com rede interna do tipo Host-Only, garantindo isolamento total do ambiente.

Máquinas Utilizadas:

Kali Linux: sistema ofensivo utilizado como atacante, contendo Medusa, Nmap e navegador web.

Metasploitable 2: ambiente vulnerável utilizado como alvo, contendo serviços inseguros como FTP, DVWA e SMB.

A comunicação entre as máquinas foi validada por ICMP (ping), garantindo conectividade adequada para os testes.

Objetivos do Projeto
Os objetivos deste projeto incluem: executar ataques de força bruta em diferentes serviços (FTP, Web e SMB), demonstrar o uso prático do Medusa, criar wordlists personalizadas, documentar o processo técnico com precisão, analisar vulnerabilidades e sugerir medidas de mitigação. Além disso, visa consolidar conhecimento técnico para compor o portfólio profissional.

Ataques Realizados

Descoberta de Serviços
Foi utilizada a ferramenta Nmap para identificar portas e serviços ativos na máquina Metasploitable 2. A varredura confirmou a presença dos serviços FTP, DVWA e SMB disponíveis para ataque.

Ataque de Força Bruta em FTP
Foi realizada uma tentativa de força bruta contra o serviço FTP utilizando wordlists simples criadas manualmente. O comando utilizado foi:
medusa -h 192.168.56.101 -u msfadmin -P passwords.txt -M ftp

O ataque identificou com sucesso credenciais válidas, demonstrando a vulnerabilidade do serviço devido ao uso de senhas fracas.

Ataque ao Formulário Web do DVWA
O DVWA foi acessado através do navegador e configurado no nível de segurança "Low". Foi realizado um ataque de brute force ao formulário de login utilizando o módulo web-form do Medusa. O comando executado foi:
medusa -h 192.168.56.101 -u admin -P passwords.txt -M web-form -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" -m DENY:"Login failed"

O ataque obteve credenciais válidas, evidenciando a vulnerabilidade do aplicativo web quando configurado de forma insegura.

Password Spraying em SMB
Foi criado um arquivo contendo múltiplos usuários e uma senha única para simular a técnica de password spraying. O comando utilizado foi:
medusa -h 192.168.56.101 -U smb_users.txt -P smb_password.txt -M smbnt

O ataque foi bem-sucedido e identificou combinações válidas de usuário e senha no serviço SMB.

Evidências
As evidências dos ataques realizados, incluindo capturas de tela dos resultados, devem ser organizadas em uma pasta específica e anexadas à documentação final ou ao repositório do GitHub.

Recomendações de Mitigação
Com base nos testes realizados, recomenda-se a adoção das seguintes medidas:

Implementação de políticas de senhas fortes, incluindo complexidade mínima e renovação periódica;

Limitação de tentativas de login e bloqueio temporário de contas após tentativas fracassadas;

Desativação de serviços vulneráveis ou sua substituição por versões mais seguras (por exemplo, substituir FTP por SFTP);

Aplicação de técnicas de hardening e atualizações constantes;

Monitoramento contínuo de logs e uso de ferramentas IDS/IPS;

Implementação de autenticação multifatorial.

Este projeto demonstrou, de forma prática e controlada, como serviços mal configurados são suscetíveis a ataques automatizados. Os exercícios realizados com o Medusa permitiram compreender o impacto de credenciais fracas, serviços vulneráveis e configurações inseguras. O aprendizado consolidado reforça a importância da aplicação de boas práticas de segurança e políticas de proteção, essenciais para qualquer ambiente corporativo ou acadêmico que busca resiliência contra ataques.

Simulação de Phishing e Credential Harvesting com SEToolkit

> **Aviso de Responsabilidade / Disclaimer:**  
> Este projeto foi desenvolvido estritamente para **fins educacionais e acadêmicos** em um ambiente de laboratório isolado (VirtualBox / Kali Linux), como parte do Bootcamp de Cibersegurança da [DIO](https://www.dio.me/). O objetivo é analisar o vetor de ataque de engenharia social para propor estratégias robustas de conscientização e defesa cibernética (Blue Team).


Visão Geral

O ataque de **Credential Harvesting** explora técnicas de Engenharia Social para induzir o usuário a inserir credenciais confidenciais em uma interface idêntica à aplicação legítima. 

Neste laboratório, foi utilizado o framework **Social-Engineer Toolkit (SET)** para configurar um listener HTTP e clonar a interface de autenticação, interceptando as requisições `HTTP POST` contendo os dados de login de teste.

---

Tecnologias e Ferramentas

* **Sistema Operacional:** Kali Linux (executado via Oracle VM VirtualBox)
* **Framework:** Social-Engineer Toolkit (`setoolkit`)
* **Protocolos:** HTTP / TCP (Porta 80)
* **Ambiente de Rede:** Rede Host-Only / NAT Isolada

---

 Fluxo de Execução do Laboratório

1. **Acesso com Privilégios de Administrador:**
   ```bash
   sudo setoolkit
   
---

2. Seleção de Módulos no SEToolkit:

1) Social-Engineering Attacks

2) Website Attack Vectors

3) Credential Harvester Attack Method

1) Web Templates (ou 2) Site Cloner)
   
---

3. Configuração do Listener e Alvo:

Definição do endereço IP da interface do Kali Linux como destino do harvester.

Seleção do template de autenticação.

4. Interceptação de Dados:

Ao submeter credenciais fictícias de teste na página clonada através do navegador (http://localhost), o SET interceptou os parâmetros em texto plano no terminal.

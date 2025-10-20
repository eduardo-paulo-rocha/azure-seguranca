# **Síntese: Identidade, Acesso e Segurança no Azure (AZ-900)**

O conteúdo a seguir resume os principais serviços e modelos de segurança abordados no Módulo 2 do exame AZ-900, focado em **Identidade, Acesso e Segurança** no Microsoft Azure.

## **1\. Serviços de Diretório (Microsoft Entra)**

Os serviços de diretório são o núcleo do gerenciamento de identidades na nuvem:

* **Microsoft Entra ID (anteriormente Azure AD):** É o serviço de gerenciamento de acesso e identidade (IAM) baseado em nuvem da Microsoft. Ele fornece autenticação, Logon Único (SSO), gerenciamento de dispositivos e gerenciamento de aplicativos.  
* **Microsoft Entra Domain Services:** Fornece serviços de domínio gerenciado (como ingresso no domínio e autenticação Kerberos/NTLM) para permitir que aplicativos legados (herdados) sejam executados na nuvem sem que o cliente precise gerenciar controladores de domínio.

## **2\. Autenticação, Autorização e Identidades**

O acesso é regido por dois conceitos distintos, essenciais para a segurança:

* **Autenticação:** O processo de identificação e validação da pessoa ou serviço que busca acesso (por exemplo, login com nome de usuário e senha).  
  * **Autenticação Multifator (MFA):** Aumenta a segurança exigindo dois ou mais elementos de categorias diferentes para verificar a identidade (algo que você *sabe*, *possui* ou *é*).  
* **Autorização:** Determina o nível de acesso da entidade autenticada, definindo quais dados e ações são permitidos.  
* **Identidades Externas:** O Azure gerencia a colaboração com usuários fora da organização por meio da **Colaboração B2B** (para parceiros e fornecedores) e **Azure AD B2C** (para consumidores de aplicativos publicados).

## **3\. Controle de Acesso**

* **Acesso Condicional do Entra:** É o motor de políticas de Confiança Zero que reúne sinais (como localização de IP, dispositivo e risco de usuário) para tomar decisões de acesso em tempo real, como **Bloquear acesso** ou **Exigir MFA**.  
* **RBAC (Controle de Acesso Baseado em Função):** Oferece gerenciamento de acesso de granularidade fina. Ele permite dividir tarefas e conceder aos usuários e grupos apenas o acesso mínimo necessário para trabalhar, garantindo o princípio do **privilégio mínimo**.

## **4\. Modelos e Ferramentas de Segurança**

* **Confiança Zero (Zero Trust):** É um modelo de segurança que protege os ativos em qualquer lugar, abandonando o conceito de perímetro de rede "seguro". Os princípios centrais são: **Verificar explicitamente**, **Usar acesso com privilégios mínimos** e **Assumir a violação**.  
* **Defesa em Profundidade:** É uma abordagem de segurança em camadas que fornece vários níveis de proteção para isolar ataques. As camadas incluem: **Segurança Física**, **Identidade e Acesso**, **Perímetro**, **Rede**, **Computação**, **Aplicativo** e **Dados**.  
* **Microsoft Defender para Nuvem:** É um serviço de monitoramento que fornece proteção contra ameaças em datacenters do Azure e locais. Ele oferece:  
  * Recomendações de segurança.  
  * Detecção e bloqueio de malware.  
  * Análise de ataques potenciais.  
  * Controle de acesso *just-in-time* (JIT) para portas de máquinas virtuais.
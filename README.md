# 🎣 Criação de um Phishing com o Kali Linux (SEToolkit)

Repositório desenvolvido para o Desafio de Projeto **"Criação de um Phishing com o Kali Linux"** da Formação **Cybersecurity** da [DIO](https://www.dio.me/), com base no repositório original [`cassiano-dio/cibersecurity-desafio-phishing`](https://github.com/cassiano-dio/cibersecurity-desafio-phishing).

> **Documentação técnica completa:** [`docs/relatorio-projeto.md`](./docs/relatorio-projeto.md)

---

## 🎯 Objetivo do Desafio

Demonstrar, em **ambiente de laboratório controlado**, o funcionamento da técnica de engenharia social via clonagem de página web (**Credential Harvester + Site Cloner**) utilizando o **Social-Engineer Toolkit (`setoolkit`)** no **Kali Linux**, analisando:

1. Por que o alvo clássico do roteiro (**Facebook**) bloqueia clonagens estáticas modernas;
2. Como validar a técnica na prática utilizando uma página com formulário HTML padrão;
3. Quais indicadores visuais e controles de segurança permitem identificar e mitigar esse tipo de ataque.

---

## 🖥️ Ambiente de Laboratório

| Componente | Configuração | Papel no Experimento |
|---|---|---|
| **Sistema Atacante** | Kali Linux (Oracle VirtualBox) | Execução do `setoolkit` v8.1.3 (`Codename: Maverick`) |
| **Rede VirtualBox** | Adaptador em **Modo Bridge** (`192.168.1.14`) | Exposição do servidor HTTP falso na rede local |
| **Máquina Vítima (simulada)** | Host Linux + Firefox em Navegação Privativa (`192.168.1.11`) | Acesso à URL falsa e envio de credenciais fictícias |
| **Vetor no SEToolkit** | `Social-Engineering Attacks` → `Website Attack Vectors` → `Credential Harvester` → `Site Cloner` | Clonagem da página e captura de parâmetros `POST` |

---

## 🔍 Da Tentativa no Facebook à Validação Prática

1. **Tentativa inicial (`https://www.facebook.com` / Instagram):**
   - O Facebook moderno utiliza carregamento dinâmico em React/Relay, validação de tokens e detecção de navegador/ambiente. Ao tentar renderizar o clone estático, o navegador exibiu *"Your browser is no longer supported"* e o SEToolkit capturou apenas parâmetros de telemetria, sem formulário de login.
2. **Validação com formulário HTML padrão (`https://adbelem.org.br/entrar/`):**
   - Para comprovar o funcionamento do `Credential Harvester`, utilizou-se uma página com formulário HTML tradicional.
   - Ao acessar `http://192.168.1.14` no navegador e enviar credenciais fictícias (`usuario@teste.com` / `senha123`), o SEToolkit interceptou os campos `log` e `pwd` em tempo real e exportou o log em XML (`/root/.set/reports/2026-12-24 21:50:24.991397.xml`).

---

## 📸 Evolução da Prática (`/images`)

As capturas de tela estão organizadas cronologicamente na pasta [`images/`](./images):

1. **Configuração de rede no VirtualBox**
   - [`01-kali-rede-bridge-virtualbox.png`](./images/01-kali-rede-bridge-virtualbox.png) — Placa de rede do Kali Linux configurada em **Modo Bridge**.
2. **Configuração do Social-Engineer Toolkit (SEToolkit v8.1.3)**
   - [`02-setoolkit-banner-inicial.png`](./images/02-setoolkit-banner-inicial.png) — Inicialização do `setoolkit` como `root@kali`.
   - [`03-setoolkit-menu-website-attack.png`](./images/03-setoolkit-menu-website-attack.png) — Seleção de `2) Website Attack Vectors`.
   - [`04-setoolkit-menu-credential-harvester.png`](./images/04-setoolkit-menu-credential-harvester.png) — Seleção de `3) Credential Harvester Attack Method`.
   - [`05-setoolkit-menu-site-cloner.png`](./images/05-setoolkit-menu-site-cloner.png) — Seleção de `2) Site Cloner`.
3. **Execução e captura em ambiente simulado**
   - [`06-pagina-original-adbelem.png`](./images/06-pagina-original-adbelem.png) — Página original com formulário HTML padrão (`https://adbelem.org.br/entrar/`).
   - [`07-pagina-clonada-setoolkit-http.png`](./images/07-pagina-clonada-setoolkit-http.png) — Clone hospedado localmente pelo SEToolkit em `http://192.168.1.14` (sem HTTPS).
   - [`08-simulacao-vitima-credenciais-teste.png`](./images/08-simulacao-vitima-credenciais-teste.png) — Preenchimento de credenciais fictícias de teste (`usuario@teste.com`).
   - [`09-setoolkit-captura-credenciais-e-xml.png`](./images/09-setoolkit-captura-credenciais-e-xml.png) — Captura exibida no terminal (`[*] WE GOT A HIT!`) e exportação do relatório XML.

---

## 🛡️ Contramedidas e Aprendizados

- **Conferência de URL e TLS:** páginas clonadas localmente operam sem certificado válido do domínio original (ex.: `http://192.168.1.14` marcado como *"Não seguro"*).
- **Autenticação Multifator (MFA / FIDO2):** chaves de segurança físicas ou passkeys vinculadas ao domínio impedem o reaproveitamento de senhas capturadas por phishing.
- **Proteções de aplicação:** SPAs modernas, validação de origem, *Content Security Policy (CSP)* e tokens anti-CSRF dificultam a clonagem estática automatizada.

---

## ⚠️ Aviso Ético

Todo o experimento foi realizado exclusivamente em ambiente controlado de laboratório, com credenciais fictícias e fins estritamente educacionais. A realização de ataques de phishing contra sistemas ou usuários reais sem autorização é crime previsto em lei (Art. 154-A do Código Penal).

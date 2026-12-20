###
<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="40" alt="Linux"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" height="40" alt="Bash"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="Python"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="Docker"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-plain.svg" height="40" alt="Kubernetes"/>&nbsp; <img src="https://skillicons.dev/icons?i=aws" height="40" alt="AWS"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" height="40" alt="Grafana"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/prometheus/prometheus-original.svg" height="40" alt="Prometheus"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/influxdb/influxdb-original.svg" height="40" alt="InfluxDB"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" height="40" alt="GitHub Actions"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL"/>&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="40" alt="Java"/>
</div>
<br>

<div align="left">
  <a href="mailto:taylorconde@gmail.com"><img src="https://img.shields.io/badge/-Gmail-%23333?style=for-the-badge&logo=gmail&logoColor=white" target="_blank"></a>
  <a href="https://www.linkedin.com/in/john-taylor-verified" target="_blank"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" target="_blank"></a>
</div>

---

### John Taylor — Infraestrutura & SRE | DevOps 👋

Sou profissional de **Infraestrutura e Confiabilidade (SRE)** com mais de uma década em redes, sistemas Linux e operação de ambientes críticos. Hoje atuo como **Analista de Operações e Monitoramento (NOC) na Delfos**, na operação 24/7 de uma plataforma de IA para energia renovável, com usinas eólicas e solares na América Latina e na Europa.

Meu dia a dia é manter sistemas de pé e entender por que eles caem: observabilidade, triagem de alertas, troubleshooting de telemetria e escalonamento até a resolução. Uso **Python** para automatizar rotinas operacionais e trago do desenvolvimento backend a capacidade de ler o código e entender como a aplicação se comporta em produção.

🧠 **Foco em Confiabilidade e Operações**
* **Observabilidade:** dashboards no Grafana, séries temporais no InfluxDB, métricas com Prometheus e análise de logs (ELK).
* **Resposta a Incidentes:** triagem por criticidade, primeiro tratamento, escalonamento, comunicação com cliente (PT/EN) e RCA.
* **Troubleshooting:** diagnóstico em Linux, conectividade, coletores de dados e falhas de ingestão de séries temporais.
* **Automação e DevOps:** scripts Python, CI/CD, conteinerização e operação versionada em Git (relatórios e handover de turno).
* **Redes:** VLANs, roteamento, firewall, VPN, TCP/IP e DNS, com quase 9 anos em infraestrutura de provedor de internet.

🛠️ **Stack Tecnológica & Ferramentas**

* **Observabilidade:** Grafana, Prometheus, InfluxDB, Kibana (ELK)
* **Cloud & Containers:** AWS, Kubernetes (EKS), Docker & Docker Compose
* **CI/CD & Automação:** GitHub Actions, GitLab, Jenkins, Python, Bash, Dagster
* **Sistemas & Redes:** Linux Servers, Mikrotik, Huawei, Datacom, VPN, VLAN, TCP/IP, DNS, enlaces de rádio
* **Dados:** PostgreSQL, InfluxDB, SQLite
* **Backend:** Java (17/21), Spring Boot, FastAPI, APIs RESTful
* **Processos:** ITIL, gestão de incidentes, runbooks, handover de turno

📂 **Projetos em Destaque**

🚨 **[Incident Response Simulator](https://github.com/taylorconde/incident-simulator)** Simulador local do ciclo **detectar → triar → responder → documentar**, inspirado na stack serverless da AWS (CloudWatch, Lambda, Step Functions e DynamoDB), sem depender de conta AWS.

* **Orquestração:** máquina de estados que valida, enriquece e roteia incidentes por severidade (auto-resolve, war room, on-call).
* **Pós-incidente:** gera relatórios de RCA em Markdown para incidentes HIGH e CRITICAL.
* **CI:** execução automatizada do workflow em GitHub Actions a cada push.

⚡ **[Renewable Operations Monitoring Lab](https://github.com/taylorconde/renewable-ops-monitoring)** Laboratório de operação e monitoramento de uma API de usinas de energia renovável, com FastAPI, PostgreSQL e Prometheus em Docker Compose.

* **Observabilidade:** métricas HTTP expostas em `/metrics` e coletadas pelo Prometheus.
* **Simulação de falhas:** endpoints que geram erro 500, latência, 4xx, 401/403 e exceções para treinar diagnóstico.
* **Operação:** runbook de conectividade com PostgreSQL, scripts de health check e senha injetada via Docker secrets.
* **CI:** GitHub Actions sobe a stack inteira e valida API, banco e scrape do Prometheus.

📋 **[Task Tracker API](https://github.com/taylorconde/task-tracker)** API RESTful em **Java puro (sem Spring ou Hibernate)** para entender HTTP em baixo nível.

* Servidor HTTP nativo, persistência intercambiável (PostgreSQL, SQLite, JSON) com *Repository* e *Strategy*.
* Testes JUnit 5 e E2E com Playwright em pipeline de CI/CD (GitHub Actions), ambiente conteinerizado com Docker.

📊 **[FinControl](https://github.com/taylorconde/fincontrol)** API de controle financeiro em **Java 21 e Spring Boot 3** com ingestão em lote de extratos bancários.

* Parsing de PDFs e planilhas, categorização com a API do Google Gemini, autenticação JWT.
* PostgreSQL com migrations via Flyway, índices para consultas de alto volume e tratamento global de erros para facilitar o troubleshooting.

💼 **Trajetória**

* **Delfos** — Analista de Operações e Monitoramento (NOC) | Infraestrutura e Confiabilidade · *out/2026 – atual*
* **Provedornet Telecomunicações** — Analista de Redes e Infraestrutura · *jan/2014 – nov/2022*
* **Contax** — Analista de Suporte Técnico · *fev/2013 – dez/2013*

🎯 **Abordagem Profissional**

Penso em sistemas a partir de como eles falham. Busco soluções que:
* Sejam fáceis de observar: se não tem métrica, log ou alerta, não está pronto para produção.
* Reduzam trabalho manual repetitivo com automação simples e versionada.
* Deixem rastro: runbooks, RCAs e handovers claros para quem pega o próximo turno.

📫 **Contato**
* **LinkedIn:** [https://www.linkedin.com/in/john-taylor-verified](https://www.linkedin.com/in/john-taylor-verified)
* **Email:** taylorconde@gmail.com

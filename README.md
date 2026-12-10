# Olá visitante! 👋

![Visitas](https://komarev.com/ghpvc/?username=LuizPosan&color=blueviolet&style=for-the-badge)

Muito prazer, eu sou o **Luiz Posan** e aqui você pode ver meu portfólio de repositórios! 💾

---

## 📊 Estatísticas do GitHub

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=LuizPosan&show_icons=true&theme=dracula&locale=pt-br&count_private=true&rank_icon=github" alt="Luiz Posan's GitHub stats" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=LuizPosan&layout=compact&theme=dracula&locale=pt-br&langs_count=8&hide=html,css" alt="Top Langs" height="150" />
</p>

<p align="left">
  <img src="https://streak-stats.demolab.com?user=LuizPosan&theme=dracula&locale=pt_BR&hide_border=true" alt="GitHub Streak" height="150" />
</p>

---

## 🎓 Formação Acadêmica

- 🏫 **Tecnologia da Informação** - Cursando (Faculdade de TI)

---

## 📚 Cursos & Certificações

### Em andamento:
| Curso | Plataforma | Status |
|-------|------------|--------|
| 🖥️ CC50: Introdução à Ciência da Computação | Harvard | ⏳ Em andamento |
| 💻 Formação em Desenvolvimento | DIO | ⏳ Em andamento |
| ⚛️ React - Do zero ao mestre | Online | ⏳ Em andamento |

---

## 🚀 Estudos em Engenharia de Dados: Arquitetura Lakehouse

Atualmente, venho me aprofundando no ecossistema de **Engenharia de Dados moderno**, explorando como construir pipelines escaláveis e em tempo real. 

No meu ambiente de estudos, estou desenhando e testando uma arquitetura baseada no padrão **Lakehouse** (Arquitetura Medallion), focada em ingestão via streaming e governança de dados.

### 🔄 O fluxo que estou estudando:

```mermaid
graph LR
    %% Fontes
    MySQL[(MySQL pedidos)]
    Eventos[Eventos de pagamento]
    Neo4j[(Neo4j catálogo)]

    %% Mensageria
    Kafka[Kafka]

    %% Ingestão e Armazenamento
    Connect[Kafka Connect<br/>Debezium + Iceberg sink]
    S3[(RustFS - S3)]

    %% Governança e Consulta
    Polaris[Polaris]
    Trino[Trino]

    %% Consumo
    DBT[dbt<br/>bronze -> silver -> gold]
    Superset[Superset]

    %% Fluxos
    MySQL -. binlog - CDC .-> Kafka
    Eventos --> Kafka
    Neo4j -. snapshot opcional .-> Kafka
    
    Kafka --> Connect
    Connect --> S3
    
    S3 --> Polaris
    Polaris --> Trino
    
    Trino --> DBT
    Trino --> Superset

    %% Estilização
    classDef default fill:#2d333b,stroke:#444c56,stroke-width:2px,color:#adbac7;
    classDef storage fill:#1c2128,stroke:#768390,stroke-width:2px,color:#adbac7;
    class MySQL,Neo4j,S3 storage;

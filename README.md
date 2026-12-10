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

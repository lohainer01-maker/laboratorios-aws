# Laboratórios AWS — Escola da Nuvem ☁️

Laboratórios práticos de AWS feitos no curso de Computação em Nuvem da Escola da Nuvem (AWS re/Start), em ambiente sandbox (Vocareum), na região **us-west-2**. Novembro de 2026.

## Arquitetura

```mermaid

flowchart TB
    U(["💻 LOHAINE<br/>Windows"]) 

    subgraph AWS["☁️ AMAZON WEB SERVICES"]
        direction TB

        subgraph VPC["🔒 VPC - Rede Virtual Privada"]
            EC2["🖥️ Amazon EC2<br/>Ubuntu Server"]
        end

        S3[("🪣 Amazon S3<br/>Site estático")]
    end

    U -->|"🔑 SSH + chave .pem"| EC2
    U -->|"🌐 HTTP"| S3
    S3 -->|"Hello, Escola da Nuvem!"| U

    style U fill:#243B53,color:#FFFFFF,stroke:#102A43,stroke-width:2px
    style AWS fill:#F0F7FF,stroke:#3984C6,stroke-width:2px
    style VPC fill:#E5F1FF,stroke:#2878B8,stroke-width:2px
    style EC2 fill:#D5E9FF,color:#123B5D,stroke:#2878B8,stroke-width:2px
    style S3 fill:#FFF0D6,color:#754600,stroke:#E5A12B,stroke-width:2px

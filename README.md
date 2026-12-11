# Laboratórios AWS — Escola da Nuvem ☁️

Laboratórios práticos de AWS feitos no curso de Computação em Nuvem da Escola da Nuvem (AWS re/Start), em ambiente sandbox (Vocareum), na região **us-west-2**. Novembro de 2026.

## Arquitetura

```mermaid
flowchart TB
    User([Lohaine - Windows]) -->|SSH com chave .pem| EC2
    User -->|HTTP| Site
    subgraph VPC
        EC2[Instância EC2 - Ubuntu]
    end
    Site[S3 - Site estático]
    Site -->|Hello, Escola da Nuvem!| User

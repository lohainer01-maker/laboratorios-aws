# Laboratórios AWS — Escola da Nuvem ☁️

Laboratórios práticos de AWS feitos no curso de Computação em Nuvem da Escola da Nuvem (AWS re/Start), em ambiente sandbox (Vocareum), na região **us-west-2**. Novembro de 2026.

## Arquitetura

![Arquitetura dos Laboratórios AWS](arquitetura.svg)

## Lab 1 — EC2: subir e acessar uma instância

- Criei um par de chaves `.pem` para acesso SSH.
- Ajustei as permissões da chave no Windows (`icacls`), porque o SSH recusou a chave com permissões abertas demais.
- Lancei uma instância EC2 com Ubuntu.
- Conectei na instância via SSH pelo terminal.
- Confirmei o acesso com `whoami` (usuário `ubuntu`) e `uname -a` (kernel Linux da AWS).

**Print:** `prints/ec2-ssh.png`

## Lab 2 — S3: hospedar um site estático

- Criei o bucket `s3-lohaine-lab`.
- Habilitei a hospedagem de site estático no bucket.
- Enviei a página `index.html` com o texto "Hello, Escola da Nuvem! Bem-vindo ao mundo da computação em nuvem."
- Acessei o site pelo endereço do bucket e a página carregou.

**Print:** `prints/s3-site.png`

## Tecnologias

- Amazon EC2
- Amazon S3
- SSH
- Ubuntu Linux

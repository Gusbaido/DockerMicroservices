# 🐳 Docker Microservices — Toshiro Shibakita

Projeto desenvolvido por **[Gusbaido](https://github.com/Gusbaido)** como parte do curso *Linux Experience - DIO*, baseado no repositório original de [Denilson Bonatti](https://github.com/denilsonbonatti/toshiro-shibakita).

---

## 🧩 Descrição do Projeto

O objetivo deste projeto é **implementar uma arquitetura de microsserviços utilizando containers Docker**, aplicando práticas modernas de provisionamento e orquestração com **Docker Swarm**.

A aplicação é composta por múltiplos serviços que se comunicam entre si, representando uma estrutura real de microsserviços moderna e escalável.

Durante o desenvolvimento, foram realizados os seguintes passos:
- Criação de containers individuais com `Dockerfile` e `docker-compose`;
- Inicialização de um **Cluster Docker Swarm**;
- Deploy de múltiplos serviços (**NGINX**, **MySQL**, **Aplicação Web**);
- Testes de replicação e balanceamento de carga;
- Configuração de persistência de dados e volumes.

---

## 🔄 Arquitetura do Projeto

┌───────────────┐ ┌──────────────┐ ┌──────────────┐
│ NGINX Proxy │◀──▶ │ Aplicação │◀──▶ │ Banco MySQL │
│ (Load Bal.) │ │ Web/API │ │ Persistência │
└───────────────┘ └──────────────┘ └──────────────┘
│
▼
Usuário (Cliente)

yaml
Copiar código

---

## 🧠 Conceitos aplicados
- Microsserviços e containerização  
- Orquestração com **Docker Swarm**  
- Proxy reverso com **NGINX**  
- Balanceamento de carga  
- Persistência com **volumes**  
- Escalabilidade e tolerância a falhas  

---

## 🧰 Tecnologias utilizadas
- Docker e Docker Swarm  
- NGINX  
- MySQL  
- Linux (Ubuntu/WSL)  
- Git e GitHub  

---

## 🚀 Resultados
O projeto demonstra a independência entre aplicações e infraestrutura, garantindo portabilidade, resiliência e fácil escalabilidade dos serviços através da orquestração de containers Docker.

---

## 📦 Repositório
🔗 [https://github.com/Gusbaido/DockerMicroservices](https://github.com/Gusbaido/DockerMicroservices)

---

## 💡 Créditos
Baseado no projeto de [Denilson Bonatti](https://github.com/denilsonbonatti/t

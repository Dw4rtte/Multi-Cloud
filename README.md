 <div align="center">

# ☁️ Multi-Cloud | Azure + AWS

**Integração de ambientes em nuvem por meio de VPN Site-to-Site**

<img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure">
<img src="https://img.shields.io/badge/Amazon%20AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon AWS">
<img src="https://img.shields.io/badge/Networking-0A66C2?style=for-the-badge&logo=cisco&logoColor=white" alt="Networking">
<img src="https://img.shields.io/badge/VPN-Site--to--Site-2E8B57?style=for-the-badge" alt="VPN Site-to-Site">

</div>

---

## 📌 Sobre o projeto

Este projeto consiste na implementação de uma arquitetura **Multi-Cloud**, integrando os serviços de infraestrutura da **Microsoft Azure** e da **Amazon Web Services (AWS)** por meio de uma conexão VPN Site-to-Site.

A solução estabelece uma comunicação privada entre as redes virtuais das duas plataformas, permitindo que máquinas virtuais hospedadas em diferentes provedores de nuvem se comuniquem utilizando seus respectivos endereços IP privados.

A arquitetura foi desenvolvida com foco em conectividade, segurança de rede, segmentação de ambientes e interoperabilidade entre provedores de Cloud Computing.

## 🎯 Objetivos

- Implementar uma arquitetura integrada entre Microsoft Azure e AWS.
- Configurar redes virtuais e sub-redes em diferentes provedores de nuvem.
- Estabelecer uma conexão VPN Site-to-Site entre os ambientes.
- Permitir a comunicação entre máquinas virtuais por meio de endereços IP privados.
- Implementar acesso administrativo utilizando Bastion Hosts e SSH.
- Aplicar conceitos de segurança, roteamento e conectividade em ambientes Multi-Cloud.

## 🏗️ Arquitetura da solução

A infraestrutura é composta por dois ambientes independentes, conectados por uma VPN Site-to-Site.

Cada provedor possui sua própria estrutura de rede, máquinas virtuais e recursos de conectividade, permitindo a comunicação entre os ambientes sem depender da exposição direta das máquinas virtuais à internet.

### Diagrama da topologia

<p align="center">
  <img src="./Topologia%20Multi-Cloud.drawio.png" alt="Diagrama da arquitetura Multi-Cloud entre Azure e AWS" width="100%">
</p>

<p align="center">
  <em>Topologia da integração entre Microsoft Azure e Amazon AWS.</em>
</p>

### Componentes da arquitetura

| Ambiente | Componentes |
|---|---|
| Microsoft Azure | Virtual Network (VNet), Subnets, VPN Gateway, Local Network Gateway, Virtual Machines e Bastion Host |
| Amazon AWS | Virtual Private Cloud (VPC), Subnets, Virtual Private Gateway, Customer Gateway, EC2 Instances, Route Table e Bastion Host |
| Conectividade | VPN Site-to-Site e roteamento entre redes privadas |
| Administração | Acesso remoto por SSH através dos Bastion Hosts |

## ☁️ Microsoft Azure

O ambiente Azure utiliza uma Virtual Network (VNet) para organizar os recursos de infraestrutura e permitir a comunicação entre as máquinas virtuais.

**Configuração de rede:**

| Parâmetro | Configuração |
|---|---|
| Rede virtual | `10.1.0.0/16` |
| Sub-rede | `10.1.0.0/24` |
| Gateway Subnet | `10.1.1.0/24` |
| Bastion Host | `10.1.0.7` |
| Máquina virtual | `10.1.0.4` |
| Tipo de VM | `Standard_B2s` |

**Principais recursos utilizados:**

- Azure Virtual Network (VNet).
- Azure VPN Gateway.
- Local Network Gateway.
- Máquinas virtuais.
- Bastion Host.

## ☁️ Amazon Web Services (AWS)

O ambiente AWS utiliza uma Virtual Private Cloud (VPC) para organizar os recursos de rede e hospedar as instâncias EC2 responsáveis pela infraestrutura.

**Configuração de rede:**

| Parâmetro | Configuração |
|---|---|
| VPC | `192.168.0.0/16` |
| Sub-rede privada | `192.168.1.0/24` |
| Bastion Host | `192.168.1.50` |
| Instância EC2 | `192.168.1.116` |
| Tipo de instância | `t2.micro` |

**Principais recursos utilizados:**

- Amazon Virtual Private Cloud (VPC).
- Virtual Private Gateway.
- Customer Gateway.
- Amazon EC2.
- Route Tables.
- Bastion Host.

## 🔐 Conectividade e segurança

A comunicação entre os ambientes Azure e AWS é estabelecida por meio de uma conexão VPN Site-to-Site, responsável por interligar as redes virtuais dos dois provedores.

Essa configuração permite a troca de informações entre as máquinas virtuais utilizando endereços IP privados, mantendo a comunicação dentro da infraestrutura de rede integrada.

**Principais aspectos de segurança:**

- Comunicação entre redes privadas por meio de VPN.
- Segmentação dos recursos em sub-redes.
- Utilização de Bastion Hosts para acesso administrativo.
- Acesso remoto às máquinas por meio de SSH.
- Redução da exposição direta das máquinas virtuais à internet.

## 📊 Endereçamento IP e recursos

A tabela abaixo apresenta um resumo dos principais recursos de infraestrutura utilizados no projeto.

| Provedor | Recurso | IP privado | Tipo |
|---|---|---|---|
| Azure | Bastion Host | `10.1.0.7` | `Standard_B2s` |
| Azure | VM Azure | `10.1.0.4` | `Standard_B2s` |
| AWS | Bastion Host | `192.168.1.50` | `t2.micro` |
| AWS | VM EC2 | `192.168.1.116` | `t2.micro` |

*Os endereços IP públicos não são reproduzidos nesta documentação.*

## 📚 Documentação

Para consultar os detalhes adicionais da implementação, estão disponíveis os seguintes materiais:

- [📄 Documentação do projeto (PDF)](Multi-Cloud.pdf)
- [🖼️ Diagrama da topologia](Topologia%20Multi-Cloud.drawio.png)
- [📊 Tabela de endereçamento IP](Tabela.png)

## 🧠 Conhecimentos aplicados

O desenvolvimento deste projeto envolveu a aplicação de conhecimentos relacionados a:

- Cloud Computing.
- Arquitetura Multi-Cloud.
- Infraestrutura de redes em nuvem.
- Redes virtuais e sub-redes.
- VPN Site-to-Site.
- Roteamento entre redes.
- Segurança de rede.
- Máquinas virtuais e instâncias EC2.
- Acesso remoto via SSH.
- Administração de ambientes em nuvem.

## 👨‍💻 Autor

**Dw4rtte**

Estudante de Análise e Desenvolvimento de Sistemas, com formação técnica em Redes de Computadores e interesse em infraestrutura de TI, Cloud Computing e Segurança da Informação.

<p align="left">
  <a href="https://github.com/Dw4rtte">
    <img src="https://img.shields.io/badge/GitHub-Dw4rtte-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
</p>

---

<div align="center">

**Multi-Cloud Architecture | Microsoft Azure + Amazon AWS**

</div>

# Processo de Troca do Sistema Operacional do Switch para Ubuntu


## Pré-requisitos

- Acesso à console serial e à rede de gerenciamento
- Imagem do Ubuntu OS compatível com o hardware (arquivo .bin)

- Um dos seguintes métodos de provisionamento:
----- Pendrive USB
----- Servidor HTTP


## Método A: Instalação via USB

1. Preparar o Pendrive
   
- Formatar em FAT32
- Copiar os arquivos abaixo para a raiz do pendrive:

```bash
ubuntu-focal-amd64-mini-ONIE.bin
ubuntu-preseed.cfg
```
- Conectar o pendrive na porta USB do switch


2. Remover o Sistema Operacional Atual

Reboot Switch → Menu ONIE → ONIE: Uninstall OS → Reboot

3. Instalar o Ubuntu

Reboot Switch → Menu ONIE → ONIE: Install OS → Reboot


##  Método B: Instalação via Servidor HTTP

1. Disponibilizar os Arquivos no Servidor Apache/HTTP

- Colocar os arquivos no diretório publicado pelo HTTP -- http://10.0.0.200/ubuntu-focal-amd64-mini-ONIE.bin -- :
  
```bash
ubuntu-focal-amd64-mini-ONIE.bin
ubuntu-preseed.cfg
```

2. Remover o Sistema Operacional Atual

Reboot Switch → Menu ONIE → ONIE: Uninstall OS → Reboot

3. Entrar no modo ONIE Rescue (se necessário)

```bash
onie-stop
```

4. Configurar Rede Manualmente

```bash
ifconfig eth0 10.x.x.x netmask 255.255.255.0
ip route add default via 10.x.x.254
```
   
5. Instalar o Ubuntu

```bash
onie-nos-install http://10.0.0.200/ubuntu-focal-amd64-mini-ONIE.bin
```

# Vídeo de Referência

🔗 https://www.youtube.com/watch?v=vNfMWjSmgfg 
🔗 https://www.youtube.com/watch?v=oRn9Bb3AsVs


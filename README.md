# Processo de Troca do Sistema Operacional do Switch para Ubuntu


## Pré-requisitos

- Acesso à console serial e à rede de gerenciamento
- Imagem do Ubuntu OS compatível com o hardware (arquivo .bin)

- Um dos seguintes métodos de provisionamento:
----- Pendrive USB
----- Servidor HTTP


## Método A: Instalação via USB

1. Preparar o Pendrive
   
Formatar em FAT32
Copiar os arquivos abaixo para a raiz do pendrive:

```bash
ubuntu-focal-amd64-mini-ONIE.bin
ubuntu-preseed.cfg
```
Conectar o pendrive na porta USB do switch


2. Remover o Sistema Operacional Atual

Reboot Switch → Menu ONIE → ONIE: Uninstall OS → Reboot

3. Instalar o Ubuntu

Reboot Switch → Menu ONIE → ONIE: Install OS → Reboot

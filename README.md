# Windows Spoof Driver

Driver de kernel do Windows para spoofing de identificadores de hardware, desenvolvido para contornar sistemas anti-cheat e proteções baseadas em HWID.

## ⚠️ Aviso Legal

Este projeto é fornecido apenas para fins educacionais e de pesquisa. O uso deste software para contornar sistemas de proteção, violar termos de serviço ou realizar atividades ilegais é de responsabilidade exclusiva do usuário. Os desenvolvedores não se responsabilizam por qualquer uso indevido.

## 🎯 Funcionalidades

### Spoofing de Hardware
- **Disco (Disk)**: Spoofing de serial numbers, modelos e WWN para discos SATA, NVMe e USB
- **SMBIOS**: Modificação de tabelas SMBIOS (System, Baseboard, Chassis, Memory, TPM)
- **Placa-Mãe (Motherboard)**: Randomização de seriais e UUIDs da placa-mãe
- **GPU**: Spoofing de identificadores de placa de vídeo
- **MAC Address (ARP)**: Spoofing de endereços MAC via hooks em nsiproxy e TCP
- **EFI**: Spoofing de variáveis EFI
- **TPM**: Modificação de chaves públicas RSA do TPM 1.2 e 2.0
- **USB**: Spoofing de dispositivos USB

### Tecnologias Utilizadas
- **Hypervisor (Hyper-V)**: Implementação de EPT (Extended Page Tables) para virtualização
- **Hook de Drivers**: Interceptação de IOCTLs em drivers do sistema (disk, partmgr, mountmgr, storahci, stornvme)
- **Proteção de Código**: Integração com oxorany para ofuscação de strings
- **HDE64**: Disassembler x64 para análise de instruções

## 🔧 Arquitetura

```
WindowsDriver/
├── backend/
│   ├── functions/          # Funções auxiliares e definições de páginas IA32
│   ├── hde64/              # Disassembler x64
│   ├── hyperv/visor/       # Implementação do hypervisor
│   ├── protection/         # Proteção e ofuscação de código (oxorany)
│   └── spoofing/           # Módulos de spoofing
│       ├── arp/            # Spoofing de MAC address
│       ├── disk/           # Spoofing de disco (SATA/NVMe/USB)
│       ├── efi/            # Spoofing de variáveis EFI
│       ├── gpu/            # Spoofing de GPU
│       ├── smbios/         # Spoofing de tabelas SMBIOS
│       └── registry/       # Spoofing via registro
├── main/                   # Ponto de entrada do driver
├── tpm/                    # Spoofing de TPM 1.2 e 2.0
└── oxygen-pdb/             # Biblioteca auxiliar
```

## 🚀 Como Usar

### Pré-requisitos
- Windows 10/11 (x64)
- Visual Studio 2019 ou superior com WDK (Windows Driver Kit)
- Modo de teste habilitado ou assinatura de driver

### Compilação

1. Clone o repositório:
```bash
git clone https://github.com/WinterFellCore/windows-spoof-driver.git
cd windows-spoof-driver
```

2. Abra o projeto no Visual Studio:
```bash
WindowsDriver.vcxproj
```

3. Configure para Release/x64 e compile

### Instalação

1. Habilite o modo de teste do Windows:
```cmd
bcdedit /set testsigning on
```

2. Reinicie o sistema

3. Configure a seed no registro (valor usado para gerar os IDs):
```cmd
reg add "HKLM\SOFTWARE\SPOOFER" /v P /t REG_QWORD /d <sua_seed_aqui>
```

4. Carregue o driver:
```cmd
sc create WindowsDriver type= kernel binPath= C:\caminho\para\WindowsDriver.sys
sc start WindowsDriver
```

## 🔍 Detalhes Técnicos

### Sistema de Cache
O driver implementa múltiplos sistemas de cache para garantir consistência:
- Cache de seriais (até 64 entradas)
- Cache de WWN (até 32 entradas)
- Cache de modelos (até 64 entradas)
- Cache de GUIDs de volume (até 64 entradas)

### Algoritmo de Spoofing
- Utiliza LCG (Linear Congruential Generator) para geração determinística
- Seed configurável via registro para reprodutibilidade
- Preserva formato original (hex, alfanumérico, separadores)
- Detecta automaticamente tipo de disco (NVMe, SATA SSD, HDD, USB)

### Hooks Implementados
- `\Driver\nsiproxy` - ARP spoofing
- `\Driver\nsi` - ARP adicional
- `\Driver\Tcp` - Spoofing de endereço físico de interface
- `\Driver\disk` - Interceptação de IOCTLs de disco
- `\Driver\partmgr` - Gerenciador de partições
- `\Driver\mountmgr` - Gerenciador de montagem

## 📋 Funcionalidades Detalhadas

### Disk Spoofing
- Suporte para ATA IDENTIFY, SCSI INQUIRY, NVMe IDENTIFY
- Spoofing de serial number com preservação de formato
- Spoofing de modelo baseado em banco de dados
- Spoofing de firmware revision
- Zeragem de atributos SMART (Power-On Hours, Power Cycle Count)
- Suporte para identificadores binários (EUI64, NGUID)

### SMBIOS Spoofing
- Type 1: System Information (Serial, UUID)
- Type 2: Baseboard (Serial da placa-mãe)
- Type 3: Chassis (Serial do gabinete)
- Type 4: Processor (Serial e Part Number do processador)
- Type 17: Memory Device (Serial e Part Number da RAM)
- Type 43: TPM Device (Vendor ID)

### TPM Spoofing
- Geração de chaves RSA 2048-bit usando BCrypt
- Interceptação de TPM2_ReadPublic
- Parser dinâmico para estruturas TPM2 de tamanho variável

## 🛡️ Proteções Implementadas

- Ofuscação de strings com oxorany
- Proteção contra análise estática
- Verificações de integridade de memória
- Tratamento seguro de ponteiros

## 📝 Configuração

O driver lê a seed do registro em:
```
HKLM\SOFTWARE\SPOOFER\P (REG_QWORD)
```

Esta seed é usada para gerar todos os identificadores de forma determinística, permitindo que os mesmos valores sejam gerados após reinicializações.

## 🤝 Créditos

Desenvolvido por **cocalne** (Discord)

## 📄 Licença

Este projeto é fornecido "como está", sem garantias de qualquer tipo. Use por sua conta e risco.

## ⚙️ Compatibilidade

- Windows 10 (todas as versões)
- Windows 11 (todas as versões)
- Arquitetura x64 apenas

## 🔗 Links

- Repositório: [WinterFellCore/windows-spoof-driver](https://github.com/WinterFellCore/windows-spoof-driver)
- Issues: [Reportar problemas](https://github.com/WinterFellCore/windows-spoof-driver/issues)

---

**Nota**: Este driver opera em kernel mode e requer privilégios administrativos. Certifique-se de entender completamente o código antes de executá-lo em seu sistema.

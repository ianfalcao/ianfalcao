# Odori - Pentest Lab

## Sobre o Projeto

Este repositório documenta a execução do laboratório **Odori**, disponibilizado pela plataforma HackTheBox. A máquina é um alvo Linux de dificuldade média, mas o ponto de partida do desafio é um artefato externo: um disco virtual (`VMDK`) de uma máquina Windows chamada `FILE02`, protegido por BitLocker.

O objetivo do projeto é percorrer um fluxo completo de avaliação: enumeração do alvo, análise forense do disco Windows, recuperação offline de credenciais protegidas por DPAPI, acesso ao alvo Linux via SFTP/SSH e escalonamento de privilégios até root.

O laboratório faz parte do meu processo de aprendizado em Segurança da Informação, com foco em Red Team, Pentest, forense Windows e escalonamento de privilégios em Linux.

## Objetivos

- Praticar reconhecimento e enumeração de serviços (SSH e SMB).
- Analisar uma imagem de disco Windows (VMDK/GPT) sem inicializar o sistema.
- Compreender o funcionamento do BitLocker e montar o volume em userspace.
- Extrair e interpretar as hives `SAM`, `SECURITY` e `SYSTEM`.
- Recuperar credenciais DPAPI offline com Impacket.
- Validar as credenciais no alvo e obter acesso via SFTP.
- Explorar um `ForceCommand` gravável para obter shell.
- Explorar a gravação indevida de `__pycache__` para escalar privilégios via cron do root.
- Documentar comandos, resultados e evidências com representações visuais fiéis dos logs.
- Desenvolver habilidades de análise e elaboração de relatórios técnicos.

## Laboratório

| Informação | Descrição |
|---|---|
| Plataforma | HackTheBox |
| Máquina | Odori |
| Sistema operacional alvo | Linux |
| Artefato fornecido | `odori.7z` → `file02.vmdk` (Windows `FILE02 C:`) |
| Tipo | CTF / Pentest Lab |
| Dificuldade | Média |
| Foco | Forense Windows, BitLocker, DPAPI, SFTP e privilege escalation |
| Alvo | `10.129.234.54` |

## Ambiente Utilizado

- **Sistema operacional:** Fedora Linux
- **Ferramentas:** Nmap, smbclient, 7-Zip, `qemu-img`, `dislocker` (extraído de RPM e executado em userspace), `ntfsls`, `ntfscat`, Impacket, `sshpass`, `sftp` e Python
- **IA de apoio:** DeepSeek 4.1 (uso supervisionado e por aprovação explícita)

## Metodologia

O laboratório foi desenvolvido seguindo as seguintes etapas:

1. Reconhecimento do alvo e identificação dos serviços expostos.
2. Enumeração do share SMB `backup` e obtenção do artefato `odori.7z`.
3. Extração do VMDK e conversão para uma cópia raw de trabalho.
4. Análise da tabela GPT e identificação da partição BitLocker.
5. Montagem do volume BitLocker em userspace com `dislocker`.
6. Extração das hives, das credenciais e das masterkeys DPAPI.
7. Decrypt offline da masterkey e da credencial com Impacket.
8. Acesso ao alvo via SFTP com a credencial `svc_backup`.
9. Bypass do `ForceCommand` por meio do script `/opt/restrict` gravável.
10. Escalonamento de privilégios via envenenamento de `__pycache__` e cron do root.
11. Coleta de evidências e elaboração do relatório final.

## Estrutura do Repositório

```text
Odori/
├── README.MD
├── reconhecimento.md
├── relatorio-final.md
├── reflexao.md
└── evidencias/
    ├── 01_servicos.png
    ├── 02_smb_share.png
    ├── 03_disco_gpt.png
    ├── 04_bitlocker.png
    ├── 05_hives.png
    ├── 06_dpapi_masterkey.png
    ├── 07_dpapi_credencial.png
    ├── 08_sftp_user.png
    ├── 09_restrict.png
    ├── 10_shell_svc.png
    ├── 11_archiver_pyc.png
    ├── 12_root_flag.png
    ├── 13_cadeia_de_ataque.png
    ├── 14_flags.png
    └── README.md
```

> O arquivo original `odori.7z`, o `file02.vmdk` e a cópia `file02.raw` permanecem fora deste repositório, na pasta `Odori Machine/`, por causa do tamanho (cerca de 60 GB no total).

## Documentação

- [Reconhecimento e Enumeração](reconhecimento.md)
- [Relatório Final](relatorio-final.md)
- [Reflexão Técnica](reflexao.md)
- [Evidências](evidencias/)

## Resultados

O laboratório foi concluído com sucesso. A cadeia explorada foi:

**share SMB → VMDK → BitLocker → DPAPI offline → credencial `svc_backup` → SFTP → `/opt/restrict` → shell → `__pycache__` → cron do root → root**

| # | Resultado | Origem |
|---|---|---|
| 1 | `b5c163fc45f804f4b13b443e612aa1b0` | `user.txt`, lido via SFTP como `svc_backup` |
| 2 | `c11dc8e27d08299030f922e90496687a` | `root.txt`, lido com `euid=0(root)` após o SUID em `/bin/bash` |

A credencial recuperada offline foi:

```text
FILE02\svc_backup : Napping2Curator
```

## Declaração de Uso de IA

Durante a execução deste laboratório, foi utilizada **Inteligência Artificial (DeepSeek 4.1)** como ferramenta de apoio técnico. A IA foi empregada na análise do disco Windows, na compreensão do BitLocker e do DPAPI, na montagem do fluxo de recuperação de credenciais, na interpretação das saídas do Impacket e na organização técnica da documentação.

**Todas as ações foram supervisionadas pelo estudante e executadas somente após aprovação explícita**, seguindo o ciclo **executar → explicar → aguardar**. A IA não teve autonomia para avançar etapas do laboratório: cada comando foi autorizado, executado no ambiente e validado por evidências. As decisões técnicas, a interpretação dos resultados e a validação final permaneceram sob responsabilidade do estudante.

## Considerações

Este projeto possui finalidade exclusivamente educacional e foi realizado em um ambiente controlado e autorizado, disponibilizado pelo HackTheBox.

Todas as atividades de exploração foram direcionadas exclusivamente ao laboratório.

> ⚠️ A máquina foi modificada durante a exploração (`/opt/restrict`, `__pycache__`, `/bin/bash` com SUID e `/tmp/bin/tar`). Recomenda-se realizar o reset da máquina no painel do HackTheBox antes de reutilizá-la.

## Autor

Ian Falcão | Estudante de Ciência da Computação na UNIPÊ

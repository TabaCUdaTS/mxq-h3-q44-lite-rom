# MXQ H3 Q44 Lite ROM

Firmware comunitário experimental para recuperar a utilidade de uma TV Box antiga com 1 GB de RAM, focado em reprodução de vídeo e IPTV. Não é um firmware oficial da MXQ, Allwinner ou Google.

[English](README.en.md) · [Instalação e recuperação](docs/INSTALACAO.md) · [Detalhes técnicos](docs/TECNICO.md) · [Histórico](CHANGELOG.md)

## Versão 1.0 — R5-RAW

**Testada em uma unidade física**, em 23/12/2026, por Rafael ([@TabaCUdaTS](https://github.com/TabaCUdaTS)). A gravação em modo Product do PhoenixCard terminou com `CARD OK` e a unidade iniciou sem o cartão microSD.

| Item | Resultado |
|---|---|
| Inicialização pela memória interna | Funcionou |
| Wi-Fi e controle remoto | Funcionaram |
| Interface TV Detox | Funcionou; fluidez melhor percebida pelo testador |
| SmartTube (instalado separadamente) | Funcionou |
| IPTV (app do usuário) | Funcionou |
| YouTube oficial | Não funcionou nos testes anteriores; omitido |
| Bluetooth | Não resolvido |
| Google Play | Preservada da base; certificação e atualizações não confirmadas |
| Root/SuperSU | Componentes ainda presentes; não é uma ROM sem root |
| OTA / atualizações do Android | Não disponíveis pelo projeto |

## Compatibilidade

| Componente | Unidade testada |
|---|---|
| Modelo comercial | MXQ Pro BR 4K 5G |
| Revisão da placa | Q44_V4.1_20210120 |
| Processador | Allwinner H3 (sun8iW7), Cortex-A7, 4 núcleos |
| Arquitetura | ARMv7, 32 bits |
| RAM | 1 GB |
| Armazenamento | NAND; capacidade física não confirmada de forma independente (leituras divergentes de 4/8 GB) |
| Wi-Fi | SSV6XXX_SDIO; firmware identificado como SV6256-XR819 |
| Android | 7.0 (API 24), sem identificação falsa de Android 11 |
| Kernel | 4.4.55 |
| Plataforma | dolphin_fvd_p1 / exdroid |

O nome comercial não identifica a placa. Não grave esta imagem em variantes H313, H616, Rockchip, Amlogic ou outras revisões Q44 sem verificação.

## O que mudou

- Interface TV Detox com launcher original de reserva.
- Remoção seletiva de UOTA, UOTABack, AgingDragonBox, DragonBox e Chrome 61.
- Script de pré-instalação alterado para não iniciar `qw --daemon` nem instalar APKs de diretórios arbitrários.
- Ajustes de I/O para os dispositivos NAND previstos na base.
- Configuração low-RAM preservada.
- Partição system em ext4 RAW dentro do contêiner Allwinner IMAGEWTY.

## Segurança e distribuição

Android 7 e seus componentes são antigos. Não há garantia de ausência de malware, certificação Google, atualizações ou segurança para dados sensíveis. Prefira rede de convidados e evite inserir sua conta principal. [Certificação Play Protect](https://support.google.com/googleplay/answer/7165974).

Este repositório documenta a modificação. O firmware base, drivers, aplicativos e serviços de terceiros mantêm suas respectivas licenças. A distribuição pública da imagem completa depende de confirmação das permissões aplicáveis. Não publique backups de aparelhos nem APKs de terceiros sem verificar sua origem e licença. Esta documentação não significa que a ROM completa seja código aberto.

A identificação criptográfica da R5 original está em [SHA256SUMS.txt](SHA256SUMS.txt). SmartTube é um projeto independente: obtenha-o em seu [repositório oficial](https://github.com/yuliskov/SmartTube). IPTV deve ser instalado pelo usuário, sem listas ou credenciais incluídas.

## Créditos

- Rafael / TabaCUdaTS: testes de hardware, validação prática e documentação comunitária.
- [Gabrick75/tvbox-h3-otimizacao](https://github.com/Gabrick75/tvbox-h3-otimizacao): referência de ajustes de I/O, limpeza e adaptação do launcher; consultado durante o projeto.
- TV Detox: Ansub Khan, titular indicado na licença MIT que acompanha o material original da R5.
- [olimpio7/seguranca-computacional-auditoria-tvbox](https://github.com/olimpio7/seguranca-computacional-auditoria-tvbox): referência investigada.
- [jhonathanc/mxq-h3q44-armbian-bsp](https://github.com/jhonathanc/mxq-h3q44-armbian-bsp): pesquisa sobre outra revisão H3Q44 (V3.0), não utilizada como base Android.
- [SmartTube](https://github.com/yuliskov/SmartTube): cliente independente de vídeo, sem vínculo com o firmware.

Relatos de outras unidades são bem-vindos via Issues. Informe a revisão da placa, memória, chip Wi-Fi, modo de gravação e sintomas. Não inclua senhas, MACs, números de série ou dados de conta.

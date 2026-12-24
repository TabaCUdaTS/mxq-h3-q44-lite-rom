# Notas técnicas — R5-RAW

## Identificação do pacote

- Base registrada no LEIA-ME da R5: `H3_Q44_V4.1-v8.1_20210120_(SV6256-XR819)`.
- SHA-256 da base registrado no LEIA-ME: `0903b87d0a0bed6393d849c2e939bab13cb0df9478b3e12c31778a919dfe692e`. O arquivo de origem não foi recalculado nesta revisão documental; o LEIA-ME não especifica se o hash é do ZIP ou da IMG.
- ZIP R5 original: 421.063.043 bytes; IMG: 952.758.272 bytes.
- Cabeçalho da IMG inspecionado: assinatura ASCII IMAGEWTY (não é uma imagem de disco SD bruta genérica).
- O SHA-256 da IMG e do APK SmartTube foi recalculado a partir do ZIP e corresponde ao manifesto interno; isso verifica integridade, não segurança nem autenticidade do fornecedor.

## Alterações registradas na geração da R5

| Área | Alteração |
|---|---|
| System | ext4 RAW de 890.482.688 bytes; partição original de 2 GiB |
| Contêiner | offsets e tamanho ajustados; checksums internos recalculados |
| Outros payloads | preservados em relação à base, conforme relatório original |
| Launcher | TV Detox; launcher de fábrica como reserva |
| Apps | UOTA, UOTABack, AgingDragonBox, DragonBox e Chrome 61 removidos; outras entradas da lista de bloqueio são tentativas de desativação no primeiro boot |
| Preinstall | não inicia qw --daemon nem instalação automática de diretórios arbitrários |
| I/O | deadline, rotational=0 e read_ahead_kb=256 em nandd/nandn quando suportado |
| RAM | configuração low-RAM mantida |
| Localização | tentativa de desabilitar provedores GPS/rede no primeiro boot |
| Sistema | Android 7.0/API 24 sem spoof de Android 11 |
| Kodi | ausente da base, portanto sem cache a limpar |
| Kernel e drivers | preservados, não houve correção específica de Bluetooth |

O relatório de geração registrou e2fsck -fn bem-sucedido e seis checksums V*.fex válidos. A árvore verity ficou desatualizada; o fstab da base não usava verify para system, segundo esse relatório. Isso **não** constitui validação do secure boot, segurança ou integridade de toda a cadeia de confiança. A verificação de gravação foi mantida. Estes testes de estrutura originais não foram repetidos nesta revisão documental.

## Histórico de investigação

R1 e R2 travaram no logo; a base original inicializou pelo SD. Houve também perda intermitente de comunicação com o leitor USB, evento 51 do Windows e falhas PhoenixCard. A conexão em outra porta e a confirmação de gravação ajudaram a separar as hipóteses. R3 iniciou em SD. R4 funcionou em Start up, mas travou em Product duas vezes. R5 usou a base V8.1 e system RAW. O teste Product terminou com CARD OK, seguido de boot sem cartão. Não está provado que sparse fosse a causa exclusiva da falha anterior.

Os documentos de referência do projeto Gabrick75 registravam ganho em leitura e abertura de aplicativos sob um teste A/B em outra unidade. Não atribuímos esses números à R5 nem ao aparelho de Rafael.

## Referências adicionais consultadas

- [Device tree TWRP para dolphin_fvd_p1](https://github.com/twrpdtgen/android_device_dolphin_dolphin_fvd_p1)
- [Android device tree Softwinner dolphin-fvd-p1](https://github.com/OrangePi-One-PC/android_device_softwinner_dolphin-fvd-p1)
- [Outro device tree TWRP Allwinner](https://github.com/jurugamer/twrp_device_allwinner_dolphin-fvd-p1)
- [CleanBOX-H313](https://github.com/abir614/CleanBOX-H313): plataforma diferente, não usada como base.
- [Central ROM — Allwinner](https://centralrom.com.br/?page_id=20): catálogo investigado para localizar alternativas; distribuição e procedência não verificadas.

Links são referências históricas da pesquisa, não garantias de disponibilidade, segurança ou compatibilidade. A reconstrução automatizada e o código-fonte completo da base não estão incluídos.

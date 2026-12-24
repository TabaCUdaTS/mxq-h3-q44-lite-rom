# Guia de instalação e recuperação — Q44 Lite R5

**Atenção:** a imagem só foi validada em uma unidade Q44_V4.1_20210120. Product pode apagar o sistema e os dados internos e causar brick em hardware incompatível. Não prossiga se a placa ou firmware de recuperação não corresponderem. Não use uma conta Google principal.

## Preparação

- Confira fisicamente a revisão da placa e o chipset. Reserve a ROM original correspondente.
- Use um cartão microSD confiável de pelo menos 4 GB (4 GB foi usado no teste), leitor USB estável e PhoenixCard 4.2.7.
- Obtenha a imagem por uma fonte autorizada e extraia o ZIP. Compare seu hash com SHA256SUMS.txt:
  ```powershell
  Get-FileHash -Algorithm SHA256 .\Q44-Lite-R5-RAW.img
  ```
- O cartão será apagado. Desconecte mídias USB que não serão usadas e confirme a capacidade/letra do cartão. Não use Rufus/Etcher como substituto sem entender o formato IMAGEWTY.

## 1. Teste pelo SD (Start up)

1. Abra PhoenixCard, selecione Image e a IMG correta.
2. Selecione o microSD e o modo Start up. Clique Burn.
3. Aguarde o término. Se o Windows solicitar formatação, cancele.
4. Ejete o cartão. Com a TV Box desligada, insira-o e ligue.
5. Verifique inicialização, controle remoto, Wi-Fi, HDMI e reprodução de vídeo. O primeiro boot pode demorar alguns minutos. Se travar, desligue a box e retire o cartão depois de confirmar que não há gravação interna em andamento.
6. Confirme que o firmware interno ainda inicia sem o cartão.

Este procedimento é um teste de boot; não é a etapa de instalação permanente. O teste específico da R5 em Start up não foi documentado no histórico recuperado; está aqui como etapa prudente antes de Product.

## 2. Instalação permanente (Product)

Somente após verificar a compatibilidade e a disponibilidade do firmware original de recuperação:

1. No PhoenixCard, selecione novamente a imagem correta e o microSD; escolha Product.
2. Clique Burn e aguarde conclusão sem erros. Cancele pedidos de formatação.
3. Desligue a box, insira o cartão Product e ligue.
4. Aguarde CARD OK. **Não interrompa a alimentação durante a gravação.**
5. Após conclusão, desligue a box, retire o cartão e ligue novamente.
6. Valide o boot sem SD, Wi-Fi, controle e reprodução de vídeo. Instale SmartTube a partir do seu projeto oficial e seu IPTV separadamente, se compatíveis.

No aparelho de teste, este procedimento terminou com CARD OK e o boot interno funcionou. Isso não é garantia para outras unidades.

## Diagnóstico

- Windows pede para formatar após gravar: cancele. As partições podem não ser reconhecidas.
- Burn Failed 2734 / Card Preprocess Failed 1251: no histórico houve também perda de acesso ao disco. Confira leitor, cartão e porta USB. Não conclua pelo código sozinho que a ROM ou o leitor é o culpado.
- Logo estático: não tente Product para corrigir um Start up que falhou. Verifique o firmware original e a mídia.
- Bluetooth não funcional: limitação conhecida, sem correção nesta versão.
- Se houver falha de gravação interna, use somente o firmware original comprovadamente compatível e o procedimento de recuperação específico da placa. O modo FEL/OTG pode exigir ferramentas, drivers e procedimento próprios; a recuperação em todas as situações não foi validada.

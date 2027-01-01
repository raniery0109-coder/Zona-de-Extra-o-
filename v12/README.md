# Zona de Extração — V12 (protótipo em desenvolvimento)

A V12 está isolada na branch `v12-dev`. A versão V10.1 original permanece preservada em `main`.

## Protótipo atual
- Cena 3D simples renderizada por WebGL, sem biblioteca externa.
- Execução offline dentro do WebView Android, com HTML, JavaScript e arte armazenados no APK.
- Joystick virtual e controle de câmera por toque na área direita.
- Câmera alternável entre primeira e terceira pessoa.
- Cenário geométrico com árvores, caixas de suprimentos, batedor e ponto de extração.
- Coleta de suprimentos e inventário inicial de 12 espaços.
- Inimigos que perseguem o jogador, disparo simplificado e um inimigo chefe.
- Barras de vida, fome e sede; suprimentos podem ser consumidos no acampamento.
- Objetivo: falar com o batedor, eliminar inimigos e o chefe, e chegar ao ponto de extração.

## Controles
- Celular: joystick à esquerda; arraste a área direita para girar a câmera; botões na direita para ações.
- Computador: WASD para movimentar, F para consumir suprimentos no acampamento e X para tentar extrair.
- Atirar e coletar loot usam os botões na tela.

## Projeto Android e validação automatizada
O wrapper Android fica em `android/` e carrega o jogo localmente por WebView. O workflow `.github/workflows/build-v12-android.yml` valida a sintaxe JavaScript, compara as cópias dos recursos offline, compila APKs debug e release de teste, verifica o limite de tamanho e tenta instalar/iniciar ambos em um emulador Android.

A execução **52522401783**, no commit `0c9802e8f85a1d826474f527470fda0062902d7b`, concluiu com sucesso em 29/12/2026. O workflow confirmou instalação e abertura da atividade principal para os APKs debug e release no emulador. O artefato `Zona-de-Extracao-V12-Android-builds` contém:
- `debug/app-debug.apk` — 20.592 bytes.
- `release/app-release.apk` — 19.817 bytes.

A variante release continua assinada com a chave debug e serve apenas para teste. O smoke test do emulador não substitui testes em aparelho físico nem valida o desempenho em 1,5 GB de RAM.

## Estado e limitações
Este é um protótipo inicial, não um jogo final e não um projeto Unity 6. O render 3D atual é geométrico e bastante simples. Ainda faltam modelos e animações 3D de alta qualidade, armas e balística completas, IA e combate refinados, missões e loot persistentes, salvamento robusto, áudio, otimização e testes em aparelhos Android reais. O inventário e os sistemas de sobrevivência ainda são protótipos. Não há comprovação de experiência ou desempenho comparáveis a Arena Breakout.

Metas de desempenho (até 1,5 GB de RAM), APK até 300 MB e pacotes de recursos até 2 GB são metas, não resultados medidos em dispositivos reais. A V12 não deve ser considerada pronta para lançamento enquanto esses itens e os testes funcionais não forem concluídos.

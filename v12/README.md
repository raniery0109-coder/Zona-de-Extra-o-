# Zona de Extração — V12 (protótipo em desenvolvimento)

A V12 está isolada na branch `v12-dev`. A versão V10.1 original permanece preservada em `main`.

## Tela inicial e arte
- A tela de entrada exibe a arte original de capa do projeto (`cover.webp`), armazenada localmente para funcionar offline.

## Protótipo atual
- Cena 3D simples renderizada por WebGL, sem biblioteca externa.
- Execução offline dentro do navegador ou do WebView Android.
- Joystick virtual e controle de câmera por toque na área direita.
- Câmera alternável entre primeira e terceira pessoa.
- Cenário com árvores, caixas de suprimentos, batedor e ponto de extração.
- Coleta de suprimentos e inventário inicial de 12 espaços.
- Inimigos que perseguem o jogador, disparo simplificado e um inimigo chefe.
- Barras de vida, fome e sede; suprimentos podem ser consumidos no acampamento.
- Objetivo: falar com o batedor, eliminar os inimigos e o chefe, e chegar ao ponto de extração.

## Controles
- Celular: joystick à esquerda; arraste a área direita para girar a câmera; botões na direita para ações.
- Computador: WASD para movimentar, F para consumir suprimentos no acampamento e X para tentar extrair.
- Atirar e coletar loot usam os botões na tela.

## Projeto Android
O wrapper Android fica em `android/`. Ele abre o jogo localmente em um WebView, sem depender de internet.
O workflow `.github/workflows/build-v12-android.yml` está preparado para compilar um APK de depuração e publicar o APK como artefato do GitHub Actions quando a execução do workflow estiver habilitada.

### Como obter o APK quando o build terminar
1. Abra a aba Actions do repositório.
2. Selecione **Build Android V12**.
3. Abra uma execução concluída com sucesso.
4. Baixe o artefato **Zona-de-Extracao-V12-debug**.

## Estado e limitações
Este é um protótipo inicial, não um jogo final. O build Android ainda precisa ser executado e validado. Ainda faltam: modelos e animações 3D de qualidade, mira/armas completas, IA e combate refinados, missões e loot persistentes, salvamento, áudio, otimização e testes em aparelhos Android reais. Não há confirmação de APK instalável até que o workflow produza um artefato e ele seja testado.
Metas de desempenho (até 1,5 GB de RAM), APK até 300 MB e recursos até 2 GB são metas, não resultados medidos.

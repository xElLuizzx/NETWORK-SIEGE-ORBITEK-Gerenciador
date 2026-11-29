# ORBITEK Network Manager — projeto Android inicial

Projeto Android nativo em Java, pronto para abrir no Android Studio.

## O que esta versão faz
- Detecta e exibe o gateway IPv4 informado pelo DHCP do Wi-Fi.
- Cadastra usuários com nome e MAC.
- Configura validade em horas, dias, meses ou permanente.
- Mantém os cadastros localmente no aparelho.
- Mostra usuários vigentes, expirados e desabilitados.

## Limitação importante
Esta é uma primeira versão de gerenciamento local. Ela **não altera ainda a lista de autorização do TP-Link**, não consegue descobrir o modelo exato apenas pelo gateway e não oferece convite remoto realmente resgatável. O MAC de um celular também não pode ser lido de forma confiável por uma página/link comum; Androids atuais podem usar MAC aleatório por rede. Para efetivar bloqueio/liberação e expiração no roteador, é necessário identificar o modelo/firmware e implementar o adaptador de integração compatível (API, controlador Omada ou interface local suportada). Sem esse adaptador, o cadastro é administrativo e não deve ser confundido com liberação real da rede.

## Gerar APK
1. Abra esta pasta no Android Studio (versão atual).
2. Aguarde a sincronização do Gradle.
3. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. O APK de depuração ficará em `app/build/outputs/apk/debug/app-debug.apk`.

Configuração: `minSdk 26`, `targetSdk 28`, Java, sem bibliotecas externas.

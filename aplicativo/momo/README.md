# Aplicativo MOMO

**[Baixar o MOMO para Android (APK)](https://github.com/HelenBorgees/momo-tcc/releases/download/v1.14/MOMO.apk)**

## Instalação e demonstração

1. No celular Android, baixe e abra o arquivo `MOMO.apk`.
2. Se o Android solicitar, permita a instalação pelo navegador ou gerenciador de arquivos usado para abrir o APK. Toque em **Instalar** e abra o MOMO.
3. Na tela inicial, toque em **Acessar Modo Demonstração (Sem Login)**.
4. No campo **Senha de Desenvolvedor**, digite **`0303`** e toque em **Confirmar**.

A demonstração usa dados simulados e permite conhecer as telas sem conectar o protótipo. Nos [ensaios com o dispositivo](../../README.md#ensaios-funcionais-do-sistema-integrado), o aplicativo recebe as detecções pelo Firebase e permite ao responsável confirmar as trocas e consultar o histórico.

O aplicativo foi desenvolvido em Kotlin e Jetpack Compose, com apoio do Google AI Studio na elaboração e revisão do projeto. A autenticação usa o Firebase Authentication e os dados são armazenados no Realtime Database.

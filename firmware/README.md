# Firmware do protótipo

O [programa do XIAO ESP32-C6](momo_embarcado/momo_embarcado.ino) lê a capacitância pelo FDC1004, identifica o material e envia o resultado ao Firebase. Para gravar apenas os sinais dos ensaios, use os [programas de aquisição](../aquisicao/).

## Como testar em bancada

1. Conecte o FDC1004 com SDA em D4 (GPIO 22) e SCL em D5 (GPIO 23). Na IDE do Arduino, selecione o XIAO ESP32-C6 e instale as bibliotecas **ProtoCentral FDC1004 Capacitive Sensor Library** e **ArduinoJson 7**.
2. No Firebase, habilite a autenticação por e-mail e senha para o dispositivo e por Google para o [aplicativo](../aplicativo/momo/). Use um projeto de teste e dados fictícios. As [regras do protótipo](../aplicativo/firebase/firebase_realtime_rules_prototipo.json) vinculam as contas pelos identificadores, mas não verificam a posse física do dispositivo.
3. Na pasta do programa, copie [momo_config.example.h](momo_embarcado/momo_config.example.h) para `momo_config.h`. Preencha a senha da rede temporária (mínimo de oito caracteres), a chave Web do Firebase, a URL do banco e o e-mail, a senha e o UID da conta do dispositivo.
4. Grave o programa na placa e abra o Monitor Serial a 115200 baud. Conecte o celular à rede temporária do protótipo e informe pelo MOMO os dados da rede Wi-Fi de 2,4 GHz. Reconecte o celular à internet e acompanhe o estado no aplicativo.
5. Inicie a calibração com a fralda seca e aguarde 30 segundos.

## Identificação do material

O [modelo treinado](momo_embarcado/momo_modelo_treinado.json) já está incluído no firmware. A Random Forest, com 100 árvores, detecta a primeira alteração. O algoritmo compara 21 leituras com 15 assinaturas de referência por DTW e seleciona a mais próxima.

O protótipo classifica uma vez por ciclo e não mede a saturação da fralda. Os [testes foram realizados em bancada](../README.md#ensaios-funcionais-do-sistema-integrado), sem validação clínica.

<details>
<summary>Como exportar o modelo e comparar as implementações</summary>

Na pasta principal do repositório, instale as [dependências Python](../algoritmos/requirements.txt). Os comandos abaixo usam PowerShell e um compilador C++17. A exportação gera um arquivo separado.

```powershell
python firmware/momo_embarcado/exportar_modelo_esp32.py --ensaios "aquisicao/dados/ensaios(5).zip" --analise algoritmos/rf_dtw/Random_Forest_1NN_DTW_Helen_Borges.py --saida modelo_reproduzido.h
g++ -std=c++17 -O2 firmware/momo_embarcado/teste_replay.cpp -o teste_replay.exe
python firmware/momo_embarcado/comparar_replay.py --executavel ./teste_replay.exe --ensaios "aquisicao/dados/ensaios(5).zip" --analise algoritmos/rf_dtw/Random_Forest_1NN_DTW_Helen_Borges.py
```

A comparação usa os próprios ensaios de treinamento e não mede o desempenho em novos dados. A reprodução completa do treinamento e o teste físico do modelo reexportado ainda estão pendentes.

</details>

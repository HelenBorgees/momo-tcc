# Aquisição dos dados experimentais

Os [18 registros em CSV](dados/ensaios%285%29/) reúnem as medições de capacitância feitas em bancada com materiais que simulam urina, fezes e diarreia. Para reproduzir as [análises em Python](../algoritmos/), use o [arquivo ZIP](dados/ensaios%285%29.zip).

## Ensaios

- **[Caracterização](sketches/Ensaios_de_caracterizacao/Ensaios_de_caracterizacao.ino)** — três ensaios por material. Nos ensaios de urina foram feitas quatro aplicações por registro. Nos de fezes e diarreia foi feita uma aplicação por registro.
- **[Resposta temporal](sketches/Ensaios_de_resposta_temporal/Ensaios_de_resposta_temporal.ino)** — três ensaios por material, iniciados com a fralda seca. As leituras têm intervalo nominal de 250 ms e terminam 120 s após a aplicação única.

A monografia descreve o preparo das amostras e as condições dos ensaios. Os arquivos SVG mostram as curvas e os TXT registram a temperatura e a umidade relativa. A pasta de caracterização da urina contém apenas os CSVs.

## Como fazer uma coleta

1. Conecte o FDC1004 ao XIAO ESP32-C6 por I²C, com SDA em D4 (GPIO 22) e SCL em D5 (GPIO 23). Use o canal 0 do conversor.
2. Na IDE do Arduino, instale o pacote `esp32` da Espressif e a [biblioteca ProtoCentral FDC1004](https://github.com/protocentral/ProtoCentral_fdc1004_breakout). Selecione a placa `XIAO_ESP32C6` e a porta correspondente.
3. Abra o arquivo `.ino` do ensaio escolhido e grave-o na placa. Abra a porta serial a 115200 baud.
4. Envie `I` para iniciar, `A` a cada aplicação e `F` para encerrar. O ensaio temporal também termina automaticamente.
5. Salve a saída serial de cada ensaio em um arquivo separado. As linhas iniciadas por `#` são mensagens de controle. A conversão da saída serial para CSV não está incluída no repositório.

<details>
<summary>Como ler as colunas dos CSVs</summary>

| Coluna | Significado |
| --- | --- |
| `Time(ms)` | Tempo desde o início do ensaio, em milissegundos. |
| `Capacitance(pF)` | Capacitância em picofarads. Em caso de erro, pode repetir a última leitura válida ou indicar zero se ainda não houver uma leitura válida. |
| `CAPDAC` | Valor de compensação registrado pelo conversor. |
| `Status` | 0 indica leitura válida, 1 indica CAPDAC em ajuste ou fora da faixa e −1 indica erro ou sensor indisponível. |
| `Marker` | 0 indica leitura sem evento, 1 marca a aplicação, 2 o início e 3 o fim. |

</details>

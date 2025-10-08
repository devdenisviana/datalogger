# Datalogger BH1750 - BitDogLab

Sistema de datalogger para medição de luminosidade usando sensor BH1750 com display OLED SSD1306, desenvolvido para Raspberry Pi Pico W.

## 📋 Descrição

Este projeto implementa um datalogger que permite registrar medições de luminosidade em tempo real através de um sensor BH1750. As medições são exibidas em um display OLED e podem ser iniciadas através de um botão físico. O sistema mantém um histórico de até 100 medições com timestamp.

## 🔧 Hardware Necessário

- **Raspberry Pi Pico W**
- **Sensor de Luminosidade BH1750** (comunicação I2C)
- **Display OLED SSD1306** 128x64 (comunicação I2C)
- **Botão push button**
- **Resistores pull-up** (se necessário)
- **Protoboard e jumpers**

## 📊 Especificações Técnicas

- **Microcontrolador**: Raspberry Pi Pico W (RP2040)
- **Protocolo de comunicação**: I2C
- **Capacidade de log**: 100 medições (buffer circular)
- **Precisão do sensor**: ±20% (1-65535 lux)
- **Tempo de medição**: ~180ms por leitura
- **Interface**: Display OLED 128x64 + botão físico

## 🔌 Conexões de Hardware

### Sensor BH1750 (I2C0)
- **VCC** → 3.3V (Pico)
- **GND** → GND (Pico)
- **SDA** → GPIO 0 (Pico)
- **SCL** → GPIO 1 (Pico)
- **ADDR** → GND (endereço I2C: 0x23)

### Display OLED SSD1306 (I2C1)
- **VCC** → 3.3V (Pico)
- **GND** → GND (Pico)
- **SDA** → GPIO 14 (Pico)
- **SCL** → GPIO 15 (Pico)
- **Endereço I2C**: 0x3C

### Botão de Controle
- **Botão A** → GPIO 5 (Pico)
- **Resistor pull-up interno** ativado

## 🚀 Funcionalidades

### Principais Características
- ✅ **Medição de luminosidade**: Sensor BH1750 com range de 1-65535 lux
- ✅ **Display em tempo real**: Exibição das medições no OLED
- ✅ **Datalogger**: Armazenamento de até 100 medições com timestamp
- ✅ **Interface simples**: Controle via botão físico
- ✅ **Saída serial**: Log das medições via USB/UART
- ✅ **Tratamento de erros**: Detecção de falhas de comunicação I2C

### Operação
1. **Inicialização**: O sistema inicializa os sensores e exibe "Ready" no display
2. **Medição**: Pressionar o botão A realiza uma medição de luminosidade
3. **Armazenamento**: Cada medição é salva com timestamp em milissegundos
4. **Exibição**: O valor medido é mostrado no display OLED
5. **Log serial**: Todas as medições são enviadas via porta serial USB

## 📁 Estrutura do Projeto

```
datalogger/
├── main.c              # Programa principal
├── bh1750.c           # Driver do sensor BH1750
├── bh1750.h           # Header do driver BH1750
├── ssd1306.c          # Driver do display OLED
├── ssd1306.h          # Header do driver OLED
├── CMakeLists.txt     # Configuração de build
├── pico_sdk_import.cmake
├── build/             # Arquivos de build
│   ├── datalogger.uf2 # Firmware final
│   └── ...
└── README.md          # Este arquivo
```

## 🛠️ Como Compilar e Executar

### Pré-requisitos
- **Pico SDK 2.2.0** instalado
- **CMake** (versão 3.13 ou superior)
- **Ninja build system**
- **GCC ARM toolchain**
- **VS Code** com extensão Raspberry Pi Pico

### Compilação

1. **Clone o repositório** ou baixe os arquivos do projeto

2. **Abra o projeto no VS Code**

3. **Compile usando a task configurada**:
   - Pressione `Ctrl+Shift+P`
   - Digite "Tasks: Run Task"
   - Selecione "Compile Project"

   Ou use o terminal:
   ```bash
   cd build
   ninja
   ```

4. **O arquivo `datalogger.uf2` será gerado** na pasta `build/`

### Upload para o Pico W

1. **Conecte o Pico W** ao computador segurando o botão BOOTSEL
2. **Copie o arquivo `datalogger.uf2`** para o drive que aparecer
3. **O Pico reiniciará automaticamente** com o novo firmware

Ou use a task "Run Project" no VS Code para upload automático.

## 💻 Uso do Sistema

### Operação Básica

1. **Conecte o hardware** conforme o diagrama de conexões
2. **Faça o upload** do firmware para o Pico W
3. **Abra um terminal serial** (115200 baud) para ver os logs
4. **O display mostrará "Ready"** quando o sistema estiver pronto
5. **Pressione o botão A** para realizar uma medição
6. **O valor medido será exibido** no display e no terminal serial

### Exemplo de Saída Serial
```
Datalogger BH1750 - BitDogLab
[LOG 1] 5432ms -> 145.50 lux
[LOG 2] 8901ms -> 289.75 lux
[LOG 3] 12345ms -> 1023.25 lux
```

### Interpretação dos Dados
- **Timestamp**: Tempo em milissegundos desde o boot
- **Valor lux**: Medição de luminosidade
  - 0-1 lux: Escuridão total
  - 1-10 lux: Ambiente muito escuro
  - 10-100 lux: Ambiente mal iluminado
  - 100-1000 lux: Ambiente bem iluminado
  - 1000+ lux: Luz solar direta

## 🔍 Detalhes Técnicos

### Sensor BH1750
- **Tipo**: Sensor de luz ambiente digital
- **Interface**: I2C (100 kHz)
- **Resolução**: 16 bits
- **Modo de operação**: One-time high resolution (1 lx resolução)
- **Tempo de conversão**: 120-180ms

### Display SSD1306
- **Tipo**: OLED monocromático 128x64 pixels
- **Interface**: I2C (400 kHz)
- **Driver**: SSD1306
- **Fonte**: Bitmap 8x8 pixels

### Sistema de Logs
- **Estrutura**: Array circular com 100 posições
- **Dados salvos**: Timestamp (uint32_t) + Luminosidade (float)
- **Overflow**: Sobrescreve os dados mais antigos quando cheio

## 🔧 Configurações Avançadas

### Modificar Parâmetros no Código

```c
// Alterar número máximo de logs
#define MAX_LOGS 100        // Padrão: 100 medições

// Alterar pinos de conexão
#define BUTTON_A_PIN 5      // Pino do botão
#define BH1750_ADDR 0x23    // Endereço I2C do BH1750
#define OLED_ADDR 0x3C      // Endereço I2C do OLED
```

### Velocidades I2C
- **BH1750**: 100 kHz (padrão do sensor)
- **SSD1306**: 400 kHz (para melhor performance do display)

## 🐛 Solução de Problemas

### Display não funciona
- Verifique as conexões I2C (GPIO 14/15)
- Confirme o endereço I2C do display (normalmente 0x3C ou 0x3D)
- Teste a continuidade dos fios

### Sensor BH1750 com erro
- Verifique as conexões I2C (GPIO 0/1)
- Confirme se o pino ADDR está conectado ao GND (endereço 0x23)
- Aguarde o tempo de estabilização após power-on

### Botão não responde
- Verifique a conexão no GPIO 5
- O pull-up interno está ativado (lógica invertida)
- Adicione debounce se necessário

### Problemas de compilação
- Confirme se o Pico SDK 2.2.0 está instalado corretamente
- Verifique se todas as dependências estão disponíveis
- Limpe e recompile o projeto (`ninja clean && ninja`)

## 📚 Bibliotecas e Dependências

### Pico SDK
- `pico/stdlib.h` - Funções básicas do sistema
- `hardware/i2c.h` - Interface I2C
- `hardware/gpio.h` - Controle de GPIO

### Drivers Customizados
- `bh1750.h/c` - Driver para sensor de luminosidade
- `ssd1306.h/c` - Driver para display OLED

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais como parte do material da Residência em Desenvolvimento de Produtos com Microcontroladores (DPM).

## 🤝 Contribuições

Sinta-se à vontade para contribuir com melhorias:
- Otimizações de código
- Novas funcionalidades
- Correções de bugs
- Melhorias na documentação

## 📞 Suporte

Para dúvidas ou problemas:
1. Verifique a seção "Solução de Problemas"
2. Consulte a documentação do Pico SDK
3. Teste as conexões de hardware
4. Verifique os logs via porta serial

---
**BitDogLab** - Sistema de Datalogger para Raspberry Pi Pico W
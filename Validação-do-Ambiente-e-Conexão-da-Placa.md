1) Foi utilizado o PlatformIO como ambiente de gerenciamento do Arduino Framework.
2) A seguintes configurações foram utilizadas no arquivo platfomio.ini:

[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
upload_speed = 115200
monitor_speed = 115200

<img width="615" height="228" alt="image" src="https://github.com/user-attachments/assets/3a7da245-d29f-43c5-986e-b8af5cde063c" />

3) Dificuldades encontradas:
- Configuração de ambiente com extensão e escolha da placa na plataforma.
- Configuração de baudrate e upload port no platformio.ini
4) Ganiat ajudou a fazer o teste inicial da plataforma. Denis ajudou a configurar ambiente.

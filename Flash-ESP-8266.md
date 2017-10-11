Welcome to the Upython-ESP2866 wiki!
# Introdução:
Esse tutorial ira ensina a "**__Flashar__**"  o ESP2866 usando a linguagem **Python**, para poder utilizar a linguagem **Micropython** no ESP.
# Arquivos Necessarios:
1. Instalar o **Python**, Link: `https://www.python.org/`. <br> **(Obs.: Não esqueça que adicionar ao Path na instalação)**
![](https://realpython.com/learn/python-first-steps/images/msi_install_path.png)

1. Download do arquivo **Esptool**, link: `https://github.com/espressif/esptool` <br> **(Obs.: Lembre onde esta guardada essa pasta)**

1. Download do firmware do ESP, Link: `http://micropython.org/download#esp8266`. <br>
**(Obs.: Extrema importância saber a versão do seu firmware, pois quando for procurar algo na documentação, deve-se olhar a documentação da versão instalada)**
# Instalação:
* Verifique em qual porta esta conectado o esp<br>
* Windowns: procure o gerenciador de arquivos e selecione a opção Portas(COM)
![](https://imagens.canaltech.com.br/39740.56422-Como-arrumar-a-porta-usb-1.jpg)
* Extraia o arquivo do esptool.
* Entre no terminal, e acesse a pasta do esptool via terminal.<br>
**(Obs.: Lembre, para abrir as pastas via terminal, basta digitar `cd nome-da-pasta`, para auto-completar, digite TAB)**
<br>![](https://camo.githubusercontent.com/b1e5b8f8be26865c8016cc904f76e90c0c2eb661/68747470733a2f2f696d6167652e6962622e636f2f6346487137462f436170747572617231302e706e67)
* Apos entrar na pasta, só lhe resta digita o comando <br>
**Linux:** `python esptool.py --port /dev/ttyUSB0 erase_flash` <br>
**Windowns:** `python esptool.py --port COM4 erase_flash`

* Procure o arquivo do Firmware que foi feito o download e coloque na mesma pasta que esta aberta (a pasta do sptool).
* Logo em seguida, volte para o terminal e na pasta do sptool, digite o seguinte codigo: <br> **(Obs.: "esp8266-20161017-v1.8.5.bin" é o nome do arquivo que sera feito a instalação do firmware, ao qual corresponde a versão do Micropython)**

**Linux:** `python esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 esp8266-20161017-v1.8.5.bin` <br>
**Windowns:** `python esptool.py --port COM4 --baud 460800 write_flash --flash_size=detect 0 esp8266-20161017-v1.8.5.bin`

* Feito isso, a instalação foi concluída.
# Referencias:
<https://github.com/willcribeiro/ESP8266/wiki/Instala%C3%A7%C3%A3o-do-Micropython-no-ESP8266><br>
<http://micropython.org/><br>
<http://python.org.br/>
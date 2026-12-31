# Ros2-Dockers

Ambientes de desenvolvimento ROS 2 em Docker, para Humble e Jazzy, com interface gráfica, acesso a sensores USB e seu workspace montado no container.

## Imagens

| Versão | Base | O que já vem instalado |
| --- | --- | --- |
| `humble` | `ros:humble-ros-base` | Nav2, SLAM Toolbox, Gazebo (`ros-gz`), RViz, RPLIDAR, teleop, rqt e Cyclone DDS |
| `jazzy` | `osrf/ros:jazzy-desktop-full` | Open-RMF (`rmf-dev`), Zenoh, `ros-dev-tools`, zsh e Cyclone DDS |

## Requisitos

- Linux com X11 e `xhost`, para abrir RViz e Gazebo
- Docker com Compose V2

No Ubuntu, `sudo bash install_docker_ubuntu.sh` instala o Docker com o Compose V2. No Arch: `sudo pacman -Syu docker docker-compose docker-buildx`.

## Como usar

1. Clone o repositório e crie o arquivo de configuração:

   ```bash
   git clone https://github.com/sgmaykon/Ros2-Dockers.git
   cd Ros2-Dockers
   cp .env.example .env
   ```

2. Edite o `.env`:

   | Variável | Uso |
   | --- | --- |
   | `WORKSPACE_PATH` | Pasta do seu workspace. Aparece em `/home/ultra/workspace` no container |
   | `ROS_VERSION` | `humble` ou `jazzy` |
   | `INSTANCE` | Número do container. Também define o `ROS_DOMAIN_ID` |

3. Suba o container e abra um terminal nele:

   ```bash
   chmod +x deploy.sh
   ./deploy.sh
   ```

## Vários robôs na mesma máquina

Use um `INSTANCE` diferente para cada robô. Cada container recebe o próprio `ROS_DOMAIN_ID`, então os nós de um não enxergam os do outro.

## Sensores e placas USB

O `deploy.sh` procura os dispositivos da lista `DEVICE_PORTS` (RPLIDAR, `/dev/ttyUSB0`, `/dev/ttyACM0`, joystick) e conecta ao container só os que existirem. Para usar outro, acrescente o caminho à lista.

## Observações

- O `deploy.sh` executa `xhost +local:docker`, que permite que containers locais abram janelas na sua tela. Para desfazer, rode `xhost -local:docker`.
- O container usa a rede do host, e o usuário tem `sudo` sem senha. Use a imagem para desenvolvimento, não para produção.

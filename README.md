# SEL0337 – Prática 5: systemd, Git e GitHub em Linux embarcado

**Thales Vasconcelos Aguiar de Oliveira** – NUSP 15489730
**Vinícius Rafael Trindade** – NUSP 15491900

SEL0337 – Projetos em Sistemas Embarcados – SEL / EESC / USP

Na Prática 5, um programa em Python que pisca um LED na Raspberry Pi foi transformado em um **serviço do systemd**. Assim, ele começa a rodar sozinho no boot, sem ninguém precisar fazer login (Checkpoint 1). O código foi versionado com **Git** na própria Raspberry Pi e documentado neste repositório do **GitHub** (Checkpoint 2).

## Conteúdo do repositório

```
├── blink.py            # pisca o LED na GPIO 18 até o serviço ser parado
├── blink_off.py        # executado pelo ExecStop quando o serviço é parado
├── blink.service       # unit file do systemd
├── historico_git.txt   # saída do "git log" no repositório local da Raspberry Pi
├── imagens/            # fotografias da montagem e prints do funcionamento
└── .gitignore          # arquivos que o Git não deve versionar (ex.: token)
```

## Checkpoint 1: serviço no systemd para iniciar no boot

### Conceitos envolvidos

- **Boot da Raspberry Pi:** o *bootloader* (firmware da GPU, que lê a partição `boot` do cartão SD) carrega o **kernel Linux** e o **device tree**. O device tree descreve o hardware da placa para o kernel, que então carrega os *device drivers*. Em seguida, o kernel monta o **rootfs** (sistema de arquivos raiz) e executa o primeiro processo do espaço de usuário (PID 1), o *init system*.
- **Init system:** é o processo que inicia e gerencia todos os outros serviços do sistema. O **SysVinit** usava *shell scripts* em `/etc/init.d` executados em sequência. O **systemd**, usado no Raspberry Pi OS, inicia serviços em paralelo, controla as dependências entre eles, reinicia serviços que falham e registra suas saídas no *journal*.
- **Unit file:** é o arquivo `.service` que descreve um serviço para o systemd: o que executar (`ExecStart`), o que executar ao parar (`ExecStop`), com qual usuário e em qual momento do boot. Os unit files do sistema ficam em `/lib/systemd/system`.
- **systemctl:** é o comando usado para gerenciar os serviços: `start`, `stop`, `status`, `enable` (iniciar no boot), `disable` e `daemon-reload` (recarregar os unit files após alterações).

### Aplicação

O `blink.py` alterna a GPIO 18 entre nível alto e baixo a cada 0,2 s, fazendo o LED piscar. O `blink.service` faz o systemd executar esse programa no boot:

- O `ExecStart` chama o próprio interpretador `/usr/bin/python3`, porque o `.py` depende dele e de suas bibliotecas (como a `RPi.GPIO`) para executar. A opção `-u` desativa o buffer de saída, para os `print` chegarem logo ao journal.
- O `WantedBy=multi-user.target` faz o `systemctl enable` incluir o serviço no boot em modo multiusuário.
- Ao executar `sudo systemctl stop blink`, o systemd roda primeiro o `ExecStop` (`blink_off.py`, que registra a parada no journal). Depois, envia `SIGTERM` ao `blink.py`, que trata esse sinal e chama `GPIO.cleanup()`, apagando o LED.

### Montagem

| Raspberry Pi | Componente |
|---|---|
| GPIO 18 (pino físico 12) | resistor (ex.: 330 Ω) → anodo do LED |
| GND (ex.: pino 6) | catodo do LED |

![Montagem do LED na Raspberry Pi](imagens/montagem.jpg)

### Como executar

```bash
mkdir -p /home/sel/pratica5
cp blink.py blink_off.py /home/sel/pratica5/
sudo cp blink.service /lib/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start blink      # LED começa a piscar
sudo systemctl stop blink       # roda o ExecStop e o LED apaga
sudo systemctl enable blink     # passa a iniciar no boot
sudo reboot
```

Se o usuário ou o caminho dos arquivos forem outros, ajuste `User=`, `ExecStart=` e `ExecStop=` no `blink.service`.

### Funcionamento

No boot aparece a mensagem `[ OK ] Started Blink LED em Python` e o LED começa a piscar sem nenhum login. O estado do serviço pode ser conferido com `systemctl status blink`, e as mensagens dele com `journalctl -u blink`.

![Serviço blink ativo no systemctl status](imagens/systemctl_status.png)

![Mensagem do ExecStop no journalctl após o systemctl stop](imagens/journalctl.png)

## Checkpoint 2: Git e GitHub

O **Git** é um sistema de controle de versão (VCS) distribuído: cada repositório local guarda o histórico completo de alterações do código, organizado em *commits*. O **GitHub** hospeda o repositório remoto, que serve de backup, documentação (este `README.md`) e forma de distribuir e colaborar no projeto.

Todo o versionamento foi feito na Raspberry Pi. A configuração inicial do usuário foi:

```bash
git config --global user.name "usuario_do_github"
git config --global user.email "email@usp.br"
```

O GitHub não aceita a senha da conta no `git push`. No lugar dela, é usado um **Personal Access Token (classic)**, gerado em *Settings → Developer settings → Personal access tokens*. O token fica salvo em um arquivo `.txt` na Raspberry Pi, para ser copiado no momento do push. Esse arquivo está no `.gitignore`, para nunca ser enviado ao repositório.

### Comandos utilizados

| Comando | Para que serve |
|---|---|
| `git clone https://github.com/...` | copia o repositório remoto para a Raspberry Pi |
| `git init` | cria um repositório Git em uma pasta local |
| `git status` | mostra os arquivos modificados e os que estão no *staging* |
| `git add <arquivo>` | coloca alterações no *staging* para o próximo commit |
| `git commit -m "mensagem"` | grava uma nova versão no histórico local |
| `git push` | envia os commits locais para o GitHub |
| `git pull` | traz para a Raspberry Pi as alterações feitas no GitHub |
| `git checkout -- <arquivo>` | descarta alterações não commitadas de um arquivo |
| `git checkout -b <branch>` | cria e muda para outro *branch* |
| `git reset <arquivo>` | tira um arquivo do *staging* |
| `git reset --soft HEAD~1` | desfaz o último commit, mantendo as alterações |
| `git rm <arquivo>` | remove um arquivo do repositório e do disco |
| `.gitignore` | lista arquivos que o Git deve ignorar (token, `__pycache__`) |
| `git log` | mostra o histórico de commits |

### Histórico de versões

Ao final, o histórico foi salvo com:

```bash
git log > historico_git.txt
```

O resultado está em [`historico_git.txt`](historico_git.txt).
# SEL0337-Pratca5-Checkpoint2

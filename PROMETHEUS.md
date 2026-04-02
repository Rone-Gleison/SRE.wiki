## TOPOLOGIA
## INSTAÇÂO E CONFIGURAÇÃO
### Pré-requisito
- Adicionar um disco somente para dados e databse do prometheus, abaixo seguem especificações:
	- Armazenamento = 500GB (aproximadamente, podendo variar de acordo com a necessidade);
	- Criptografar com luks;
  - Sistema de arquivos = xfs;
  - Ponto de montagem = /var/lib/prometheus.
  
### Instalação

1. Baixar o Prometheus e seus binários:
```
wget https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-amd64.tar.gz
```
2. Descompactar arquivo baixado:

```
#### Entendendo os arquivos do Prometheus:

- **prometheus**: é o binario do serviço do prometheus.
- **prometheus.yaml**: é o arquivo de configuração do prometheus, nele realizamos todas as confirmações do serviço.
- **promtool**: utilitário de linha de comando, util para trobleshooting.
- **consoles** e **consoles_libraries**: Arquivos utilizados para dashboard e seleções de visualização.


#### Conteúdo do /etc/prometheus/prometheus.yaml:

<details>
<summary><b>PROMETHEUS.YAML</b></summary>

```
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

tar xfz prometheus-2.52.0.linux-amd64.tar.gz
```
</details>

## INCLUIR NOVO HOST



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
tar xfz prometheus-2.52.0.linux-amd64.tar.gz
```
## INCLUIR NOVO HOST



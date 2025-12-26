# Pi-hole Homelab

Bloqueio de anúncios e rastreadores em nível de DNS usando Pi-hole com Docker.

---

## Descrição Geral

Este repositório demonstra a implementação de um servidor **Pi-hole** em ambiente homelab, utilizando **Docker** para bloquear anúncios, rastreadores e conteúdo indesejado diretamente na camada DNS, protegendo todos os dispositivos conectados à rede local.

O projeto foi desenvolvido como material de referência técnica para construção de ambientes de laboratório caseiros focados em privacidade, segurança e controle de tráfego de rede. Serve como base para estudo, reprodução e customização de infraestrutura de rede doméstica.

---

## O que é Pi-hole e Por Que Usar no Homelab?

**Pi-hole** é uma solução de bloqueio de anúncios e rastreadores que atua como servidor DNS local. Ao invés de bloquear conteúdo apenas no navegador (como fazem extensões), o Pi-hole intercepta as requisições DNS de **toda a rede**, impedindo que dispositivos se conectem a domínios maliciosos ou indesejados.

### Vantagens no Contexto de Homelab

- **Bloqueio em nível de rede:** Protege smartphones, smart TVs, IoT e qualquer dispositivo conectado à rede
- **Visibilidade total:** Análise detalhada do tráfego DNS da rede doméstica
- **Customização avançada:** Suporte a múltiplas listas de bloqueio e whitelist personalizadas
- **Infraestrutura educacional:** Ferramenta ideal para aprender sobre DNS, Docker, redes e containerização
- **Baixo consumo de recursos:** Pode rodar em hardware modesto (Raspberry Pi, VMs, servidores caseiros)
- **Privacidade:** Reduz o rastreamento online e o vazamento de dados
- **Performance:** Cache de DNS melhora a velocidade de navegação

---

## Arquitetura e Visão Geral

O projeto utiliza uma arquitetura simples e eficiente baseada em containers Docker:

```
[Dispositivos da Rede] → [Pi-hole Container (DNS:53)] → [DNS Upstream (Cloudflare/Google)]
                                    ↓
                          [Blocklists + Cache Local]
                                    ↓
                          [Interface Web Admin :80]
```

### Componentes Principais

- **Docker Compose:** Orquestração do container Pi-hole com configurações declarativas
- **Pi-hole Container:** Servidor DNS rodando em container isolado com Alpine Linux
- **Volumes Persistentes:** Armazenamento de configurações, logs e dados entre reinicializações
- **Interface Web:** Dashboard de administração acessível via navegador
- **DNS Upstream:** Servidores DNS confiáveis para resolução de domínios legítimos (ex: 1.1.1.1, 8.8.8.8)
- **Blocklists:** Listas atualizadas de domínios maliciosos e publicitários

### Fluxo de Funcionamento

1. Cliente na rede faz requisição DNS (ex: `tracking-ads.example.com`)
2. Pi-hole verifica se o domínio está nas listas de bloqueio (gravity database)
3. **Se bloqueado:** Retorna endereço nulo (`0.0.0.0` ou `NXDOMAIN`)
4. **Se permitido:** Encaminha para DNS upstream e retorna resposta legítima
5. Resultado é cacheado para melhorar performance em consultas futuras

---

## Pré-requisitos

Antes de iniciar, certifique-se de ter o seguinte ambiente preparado:

### Software Necessário

- **Docker:** Versão 20.10 ou superior
- **Docker Compose:** Versão 2.x ou superior (ou plugin `docker compose`)
- **Sistema Operacional:** Linux (recomendado), Windows com WSL2, ou macOS
- **Editor de texto:** Para ajustar configurações (vim, nano, VS Code, etc.)

### Conhecimentos Recomendados

- Fundamentos de redes (DNS, TCP/IP, portas, DHCP)
- Conceitos básicos de Docker e containerização
- Linha de comando Linux/Unix
- Noções de administração de sistemas

### Requisitos de Infraestrutura

- Acesso root ou privilégios administrativos no host
- **Porta 53/UDP** disponível para DNS
- **Porta 80/TCP** disponível para interface web (customizável)
- Mínimo de **512MB RAM** disponível
- Mínimo de **1GB** de espaço em disco livre
- Conectividade com a internet para download de blocklists

### Requisitos de Rede

- IP estático ou reserva DHCP para o servidor Pi-hole (recomendado)
- Acesso ao painel de administração do roteador (para configuração de DNS)
- Permissões de firewall para tráfego DNS na porta 53

---

## Estrutura do Repositório

```
pihole-homelab/
├── compose.yaml            # Arquivo Docker Compose do Pi-hole
├── .env.example           # Template de variáveis de ambiente
├── .gitignore             # Arquivos ignorados pelo Git
└── README.md              # Documentação (este arquivo)
```

### Descrição dos Arquivos

- **`compose.yaml`:** Define o serviço Pi-hole, volumes, portas e configurações de rede. Usa variáveis de ambiente do arquivo `.env`
- **`.env.example`:** Template para configuração de credenciais, timezone e personalizações. **Copie para `.env` antes de usar**
- **`.gitignore`:** Exclui arquivos sensíveis (`.env`) e volumes Docker do controle de versão
- **`README.md`:** Documentação completa do projeto

---

## Como Utilizar o Projeto

Este repositório serve como base para deploy do Pi-hole em ambientes Docker. Para **instruções detalhadas passo a passo**, incluindo configuração de rede, troubleshooting e cenários avançados, consulte o artigo completo:

**📖 [Bloqueio de Anúncios via DNS com Pi-hole e Docker: Guia Prático](https://codeinloop.com.br/bloqueio-de-anuncios-via-dns-com-pi-hole-e-docker-guia-pratico/)**

### Resumo dos Passos

#### 1. Clone o Repositório

```bash
git clone https://gitlab.com/codeinloop/pihole-homelab.git
cd pihole-homelab
```

#### 2. Configure as Variáveis de Ambiente

```bash
cp .env.example .env
nano .env  # ou seu editor preferido
```

Ajuste os valores no arquivo `.env`:
- **`PIHOLE_WEBPASSWORD`:** Senha da interface web administrativa (padrão: `codeinloop`) - **ALTERE ANTES DE USAR!**
- **`TZ`:** Timezone do servidor (ex: `America/Sao_Paulo`, `America/Fortaleza`, `America/Recife`)
- **`DNS_UPSTREAMS`:** Servidores DNS upstream (ex: Cloudflare `1.1.1.1;1.0.0.1`, Google `8.8.8.8;8.8.4.4`)
- **`DNS_LISTENING_MODE`:** Modo de escuta DNS (`ALL`, `LOCAL`, `SINGLE`, `BIND`)

#### 3. Inicie o Pi-hole

```bash
docker compose up -d
```

Aguarde o download da imagem e inicialização do container.

#### 4. Verifique o Status

```bash
docker compose ps
docker compose logs -f pihole
```

#### 5. Acesse a Interface Web

```
http://<ip-do-servidor>/admin
```

Faça login com a senha configurada no arquivo `.env` (variável `PIHOLE_WEBPASSWORD`).

#### 6. Configure os Clientes


**Configuração no Roteador:**
- Acesse o painel do roteador
- Configure o DNS primário no servidor DHCP para o IP do Pi-hole
- Todos os dispositivos receberão a configuração automaticamente

---

## Validação do Funcionamento

Após a configuração, valide se o Pi-hole está funcionando corretamente:

### 1. Teste de DNS via Terminal

```bash
# Linux/macOS
nslookup doubleclick.net <ip-do-pihole>

# Deve retornar 0.0.0.0 se o domínio estiver bloqueado
```


### 2. Verificação de Estatísticas

No dashboard do Pi-hole, você deve ver:
- Total de queries processadas
- Percentual de queries bloqueadas
- Queries por cliente
- Top domínios bloqueados



---

## Referências e Links Úteis

### Artigo Principal

- **[Bloqueio de Anúncios via DNS com Pi-hole e Docker: Guia Prático](https://codeinloop.com.br/bloqueio-de-anuncios-via-dns-com-pi-hole-e-docker-guia-pratico/)** - Tutorial completo com configurações detalhadas e troubleshooting

### Documentação Oficial

- **[Pi-hole Documentation](https://docs.pi-hole.net/)** - Documentação oficial completa
- **[Pi-hole Docker Hub](https://hub.docker.com/r/pihole/pihole)** - Imagem oficial do Docker
- **[Pi-hole Docker Documentation](https://docs.pi-hole.net/docker/)** - Guia específico para Docker
- **[Pi-hole Docker Configuration](https://docs.pi-hole.net/docker/configuration/)** - Referência de variáveis de ambiente



### Ferramentas Complementares

- **[Dockge](https://github.com/louislam/dockge)** - Interface web moderna para gerenciar stacks Docker Compose
- **[Docker Compose Documentation](https://docs.docker.com/compose/)** - Referência do Docker Compose
- **[DNSPerf](https://www.dnsperf.com/)** - Teste de performance de servidores DNS
- **[DNS Leak Test](https://dnsleaktest.com/)** - Verificação de vazamento de DNS

---

## Licença e Contribuições

### Licença

Este projeto é disponibilizado sob a **licença MIT**, permitindo uso, modificação e distribuição livre. Consulte o arquivo `LICENSE` para detalhes completos.

O Pi-hole é um projeto open-source licenciado sob **EUPL-1.2**.

### Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:

- Reportar bugs e problemas via issues
- Sugerir melhorias e novas funcionalidades
- Enviar pull requests com correções ou aprimoramentos
- Compartilhar suas configurações e casos de uso

### Como Contribuir

1. Faça fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/melhoria`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/melhoria`)
5. Abra um Pull Request

### Agradecimentos

- Equipe do **Pi-hole** pelo excelente projeto open-source
- Comunidade Docker pela infraestrutura de containers
- Mantenedores de blocklists públicas
- Comunidade homelab brasileira


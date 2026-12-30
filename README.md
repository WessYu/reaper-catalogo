# REAPER Catalog

Catálogo interativo de ferramentas de segurança ofensiva, hardware e sistemas embarcados, organizado como índice de estudo e referência técnica.

**Site:** https://wessyu.github.io/reaper-catalogo/

São **211 ferramentas** catalogadas em **10 áreas**, cada uma com finalidade, contexto de uso, relevância, custo, plataforma e orientações práticas de estudo.

## Áreas

| Área | Ferramentas |
| --- | ---: |
| Forense Digital | 50 |
| Wi-Fi / BLE / RF (Sub-GHz) | 33 |
| Hardware / ESP32 / Cardputer | 32 |
| Recon / OSINT | 24 |
| Web / Bug Bounty | 20 |
| Rede / AD / Infraestrutura | 13 |
| Privacidade / Defesa | 11 |
| IA / Agentes | 10 |
| Produtividade / Outros | 10 |
| NFC / RFID / IR | 8 |
| **Total** | **211** |

## Funcionalidades

- Busca instantânea por nome e conteúdo
- Filtros por área, relevância, custo e plataforma
- Ordenação dos resultados
- Favoritos salvos localmente no navegador
- Seleção aleatória de ferramenta para estudo
- Cards expansíveis com detalhes e referências
- Atalhos de teclado: `/` foca a busca e `Esc` fecha o card aberto

## Tecnologia

Aplicação estática em um único arquivo HTML, sem etapa de build e sem dependências externas. Pode ser publicada no GitHub Pages ou aberta diretamente do disco.

```text
.
├── index.html   # aplicação completa: dados, interface e lógica
└── README.md    # este documento
```

## Uso local

Abra o `index.html` em qualquer navegador moderno, ou sirva a pasta com um servidor estático:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Escopo

Este repositório é um índice de estudo. Ele não distribui as ferramentas catalogadas; cada card aponta para o projeto ou referência correspondente. Ferramentas de segurança devem ser utilizadas somente em ambientes próprios, laboratórios ou sistemas com autorização expressa e escopo definido.

## Autor

**Wesley Cruz (WessYu)** — pentester e desenvolvedor, com foco em segurança web, infraestrutura, mobile e hardware embarcado.

- GitHub: https://github.com/WessYu
- REAPER Cardputer: https://github.com/WessYu/REAPER-Cardputer

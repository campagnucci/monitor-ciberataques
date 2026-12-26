# Monitor de ciberataques em municípios

Painel com os ataques digitais noticiados contra prefeituras, câmaras e órgãos municipais brasileiros desde 2022, organizados pelo efeito que causaram na cidade.

## Como atualizar

1. Edite `dados/casos.csv`: uma linha por caso. Abra e salve em UTF-8, com vírgula como separador.
2. Troque a data em `dados/info.json`.
3. Envie as mudanças. A página lê os arquivos direto, sem etapa de compilação.

A coluna `cidades_mapa` define os pontos no mapa, no formato `Nome/UF`, com ponto e vírgula entre as cidades: `Ipiaú/BA; Cairu/BA`. O nome precisa ser igual ao de `dados/coordenadas.json`. Se não for, o caso entra na lista e nos totais, mas sem ponto no mapa, e o console do navegador avisa.

Em `efeito`, use um destes valores: Dinheiro desviado, Serviço fora do ar, Site ou canal adulterado, Dados expostos, Ataque contido, Efeito não informado.

## Arquivos

| Arquivo | O que tem |
| --- | --- |
| `index.html` | O painel inteiro: texto, estilo e código |
| `dados/casos.csv` | A base de casos, com as fontes |
| `dados/coordenadas.json` | Sedes dos municípios, de [kelvins/municipios-brasileiros](https://github.com/kelvins/municipios-brasileiros) |
| `dados/estados.json` | Contornos dos estados para o mapa |
| `METODOLOGIA.md` | Recorte, critérios, limitações e correções |

## Ver no computador

```
python3 -m http.server
```

Depois, abra `http://localhost:8000`.

## Licença

Conteúdo e dados sob [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br), exceto quando indicado.

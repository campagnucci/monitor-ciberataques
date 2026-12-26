# Metodologia

**Recorte:** ataques cibernéticos a prefeituras, câmaras municipais e órgãos municipais (autarquias, fundos, secretarias) noticiados entre 01/01/2019 e 26/12/2026.

**Origem dos casos de 2019 a 2021:** 57 vêm do [levantamento publicado em 28/06/2022](https://fecampagnucci.com/municipios-a-deriva-sem-seguranca-digital-mais-de-300-foram-atacados-em-3-anos/), reclassificados pelas categorias atuais. Outros 19 foram encontrados depois: Telêmaco Borba (PR), de abril de 2020, e 18 casos de uma busca complementar feita em 26/12/2026. Mesmo somadas, essas buscas são menos amplas que a atual, e por isso os anos não são comparáveis diretamente. A coluna no_levantamento_original marca com "sim" os 66 casos listados no artigo: 5 de 2019, 12 de 2020, 40 de 2021 e 9 de 2022. Quando a fonte original saiu do ar, o link foi mantido e, se havia, a cópia no Web Archive está em fonte_complementar. Os campos que dependiam de ler uma fonte fora do ar ficam como "Não verificado".

**Fontes:** notícias de veículos locais e especializados (Security Leaders, CISO Advisor, Baguete, G1 regionais etc.), notas oficiais das próprias prefeituras/câmaras e agregadores de incidentes (KonBriefing Research, painel Security Leaders, ransomware.live). Cada registro traz ao menos um link.

**Exclusões (como no original):** roubo de credenciais de redes sociais pessoais de autoridades; ataques a governos estaduais, tribunais, universidades e empresas. Incluídos como categoria nova: invasão de canais oficiais (YouTube, Instagram, WhatsApp) de órgãos municipais e vazamento de dados.

**Efeito (categoria principal):** dinheiro desviado, serviço fora do ar, site ou canal adulterado, dados expostos, ataque contido ou efeito não informado. Vale o mais grave noticiado. Método, via_fornecedor, alcance (caso individual ou onda) e confirmação são campos à parte. tipo_ataque_2022 guarda a categoria anterior, para comparar com o levantamento de 2022.

Ondas coletivas (vários municípios no mesmo ataque, ex.: 31 prefeituras de MG em mai/2025; ~24 instituições do ES via fornecedor em ago/2026) aparecem em uma linha só, com a coluna n_municipios indicando quantos foram atingidos, como o caso das 245 prefeituras de SC no levantamento original.

**Precisão das datas:** AAAA-MM-DD quando o dia é conhecido; "(aprox.)" quando só a semana; AAAA-MM quando só o mês; AAAA quando só o ano.

**Confirmação:** "Alegado pelo grupo" marca casos reivindicados por criminosos sem confirmação do órgão. Tentativas bloqueadas e suspensões preventivas entram como efeito "Ataque contido". É o caso de Teresina (PI) e Campo Grande (MS) em dezembro de 2021: os sites saíram do ar por prevenção, sem ataque confirmado aos municípios.

**Limitações:** o levantamento é a ponta do iceberg. A cobertura de 2025-2026 é mais completa porque agregadores passaram a catalogar casos sistematicamente; parte do crescimento aparente pode ser efeito de melhor registro. Valores desviados são os noticiados (nem sempre finais) e recuperações costumam ser subnotificadas.

**Dados pessoais:** "confirmada", "possível" ou "negada" conforme o que o órgão ou a investigação disse; "alegada" quando só o grupo criminoso afirma; "Não informado" quando a fonte foi lida e não trata disso; "Não verificado" quando a fonte ainda não foi relida para este campo.

**Resposta do órgão:** o que foi noticiado (nota pública, polícia, ANPD, titulares). "Não verificado" não significa que o órgão ficou em silêncio.

**Valor recuperado:** valor_recuperado_rs só traz números informados na fonte; condenações e acordos sem pagamento confirmado ficam descritos em valor_recuperado e fora da soma.

**Datas de divulgação:** casos sem data do ataque usam a data da notícia, do anúncio ou da prisão, indicada na própria coluna. Lagoa Santa, Castelândia e Cromínia (GO) foram atacadas entre 2024 e 2026.

**Ransomware (sentido amplo):** inclui a extorsão por grupos criminosos com ou sem criptografia de sistemas. Casos em que o grupo só anuncia dados roubados, como Salvador (BA) e Cássia (MG), entram aqui e ficam como alegados até o órgão confirmar.

**Correções de 26/12/2026:** Saquarema (RJ), de fevereiro de 2021, passou a ransomware, com exposição de dados alegada pelo grupo Avaddon. O valor desviado em Piratini (RS) passou de R$ 500 mil para R$ 528 mil. Apiacá (ES) entra como dinheiro desviado, sem valor: em 2019 a prefeitura falou em tentativa não efetivada, mas em 2022 a Polícia Federal a incluiu entre as cidades lesadas. Com o recorte ampliado para 2019, Telêmaco Borba (PR) voltou à base. Em relação ao artigo de 2022, Eldorado passou de SP para MS, e o ataque a Mateus Leme (MG) passou de setembro para 30/08/2020, conforme as fontes.

**Correções de 25/12/2026:** Telêmaco Borba (PR) saiu, porque a fraude é de abril de 2020, fora do recorte da época. Os dois registros de Luz (MG) viraram um, com R$ 1,39 milhão. Naque (MG) entra sem valor, porque a prefeitura não confirmou a estimativa de R$ 4 milhões.

# Atalho.

Acervo open source, em português, de ferramentas para baixar mídias autorizadas, salvar imagens, converter arquivos e descobrir bancos de conteúdo.

**[Acessar Atalho](https://void-atalho.vercel.app)** · Desenvolvido por **VOID**

## Recursos

- Prioridade a downloaders sem anúncios; filtro e indicação de publicidade declarada ou não verificada.
- 25 links: 6 downloaders por link e 19 ferramentas, bancos de mídia e extensões, organizados por categoria.
- Busca por nome, plataforma e formato.
- Favoritos e preferência de tema armazenados no navegador.
- Guias de uso, fontes consultadas e dicas de segurança, com instalação por lojas oficiais de navegadores.
- Interface responsiva em HTML, CSS e JavaScript, sem dependências de build.

## Downloaders em destaque

- **Cobalt** — primeira recomendação para várias redes. [Código aberto e declaração de ausência de anúncios, rastreadores e paywalls](https://github.com/imputnet/cobalt). [Plataformas compatíveis](https://github.com/imputnet/cobalt/blob/main/api/README.md).
- YouTube: YTSave.
- TikTok: SSSTik.
- Pinterest: SSSPin.
- Instagram: FastDL.
- Reddit: RapidSave.

A ausência de anúncios dos demais downloaders não foi confirmada; eles permanecem como alternativas. Conversores, PDFs, bancos de mídia, design e extensões aparecem em seções próprias.

## Ferramentas extras e privacidade

- **Decant e VERT:** conversores de arquivos de código aberto que declaram ausência de anúncios. Algumas conversões de vídeo do VERT podem exigir servidor.
- **AudioMass e SVGOMG:** edição de áudio e otimização de SVG.
- **BentoPDF e PairDrop:** edição de PDFs e transferência entre dispositivos.
- **Openverse, Mixkit, Google Fonts e Lucide:** mídia, tipografia e ícones; respeite a licença de cada recurso.
- **uBlock Origin, uBlock Origin Lite e AdGuard:** escolha somente um bloqueador adequado ao navegador, usando a loja indicada pelo projeto.
- **VirusTotal:** consulta de reputação de URLs públicas; não envie dados privados, credenciais ou arquivos confidenciais.

A ausência de publicidade declarada e o código aberto não são garantias de segurança. Extensões devem ser instaladas de fontes oficiais e ter permissões revisadas.

## Rodar localmente

```bash
git clone https://github.com/angelxDk/void-atalho.git
cd void-atalho
python3 -m http.server 8080 --directory dist
```

Abra `http://localhost:8080`. Também é possível abrir diretamente o arquivo `dist/index.html`.

## Estrutura

```text
dist/
  index.html    Interface do acervo
  style.css     Estilos e temas
  app.js        Catálogo, busca, favoritos e guias
  favicon.png   Ícone do projeto
vercel.json     Configuração da hospedagem estática
LICENSE         Licença MIT do código
```

## Deploy

O projeto não depende de backend, instalações ou variáveis de ambiente. Importe este repositório na Vercel, usando o framework **Other**, sem comando de build e com a pasta de saída `dist`.

## Contribuir

Abra uma issue para sugerir um link, comunicar uma alteração em serviço externo ou relatar um problema. Para contribuir com código, faça um fork, crie uma branch e envie um pull request. Ao adicionar ferramentas, preencha a entrada em `dist/app.js` com URL, descrição, fonte, categorias e instruções.

O acervo aponta para serviços externos. A curadoria de 17 de dezembro de 2026 não representa auditoria de segurança ou garantia de disponibilidade. Utilize ferramentas apenas para mídias que você possui ou tem autorização para guardar; respeite os termos e direitos autorais.

## Licença

O código-fonte do Atalho é disponibilizado sob a [licença MIT](LICENSE). Marcas e conteúdos de terceiros não são licenciados por este repositório.

© 2026 VOID

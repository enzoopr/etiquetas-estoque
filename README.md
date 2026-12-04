# Etiquetas de estoque

Gera etiquetas de 10 x 5 cm com QR Code à esquerda e o mesmo texto à direita.

- Uma etiqueta por linha digitada.
- Importação de CSV, XLSX e XLS (primeira aba).
- Download de modelo Excel.
- Tamanho do texto ajustável de 12 a 96 pt, com redução automática para caber.
- Impressão ou PDF, uma etiqueta por página.
- Arquivos importados são processados no navegador.

## Executar localmente

Requer Node.js 22 ou superior. Execute npm start e abra http://localhost:3000.
Não há dependências para instalar.
Também é possível abrir index.html diretamente no navegador, sem servidor.

## Railway

Crie um projeto a partir deste repositório e selecione a branch main.
O Dockerfile e o arquivo railway.json estão na raiz. O servidor usa a porta
fornecida pelo Railway em PORT. A rota /health verifica a aplicação.
Depois de publicar, gere um domínio público nas configurações do serviço.

## Impressão

Papel 100 x 50 mm, escala 100%, sem margens, cabeçalhos ou rodapés.
Cada etiqueta ocupa uma página.

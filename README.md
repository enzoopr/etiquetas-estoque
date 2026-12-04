# Etiquetas de estoque

Gera etiquetas para prateleiras e caixinhas bin:
- Prateleira: 10 x 5 cm, QR Code à esquerda e texto à direita, uma etiqueta por página.
- Caixinha bin: 3 x 3 cm, QR Code acima e endereço abaixo, até 54 etiquetas por folha A4, com contornos de recorte.

- Uma etiqueta por linha digitada.
- Importação de CSV, XLSX e XLS (primeira aba).
- Download de modelo Excel.
- Tamanho do texto ajustável: 12 a 96 pt nas prateleiras e 5 a 16 pt nos bins, com redução automática para caber.
- Impressão ou PDF conforme o formato escolhido.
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

Prateleiras: papel 100 x 50 mm, escala 100%, sem margens.
Bins: papel A4 retrato, escala 100%, margens de 10 mm. Cada folha leva até 54 etiquetas (6 colunas e 9 linhas).
Desative cabeçalhos e rodapés nos dois formatos.
Faça uma impressão de teste dos bins e confira a leitura do QR Code na caixinha antes de imprimir o lote.

# Como rodar este protótipo HTML

Arquivos:

- `index.html` — protótipo HTML estático do UniTrampo

Opções para abrir localmente:

1) Abrir no navegador (mais simples)

 - No Windows Explorer, dê um duplo clique em `index.html` ou clique com o botão direito > Abrir com > seu navegador.

2) Servir por um servidor estático simples (recomendado para evitar problemas com fetch/rota)

 - Se tiver Python 3 instalado, abra o PowerShell na pasta `c:\Users\W10\Desktop\trampo` e rode:

```powershell
python -m http.server 8000
```

 - Em seguida abra `http://localhost:8000` no navegador.

3) Usando o PowerShell (sem Python) com um servidor Node.js rápido (se tiver Node):

```powershell
npx http-server -p 8000
```

Observações:

- Se quiser que eu adicione interatividade (filtros funcionais, busca, formulários) ou exporte para um projeto mais completo, diga o que deseja e eu implemento.

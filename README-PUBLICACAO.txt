BATATARIA BACKUP - PÁGINAS PÚBLICAS DE IDENTIFICAÇÃO OAUTH

Objetivo
Publicar uma pequena página institucional e as páginas de privacidade/termos para o cadastro OAuth do Google. Estas páginas não contêm dados da empresa, código administrativo, tokens ou chaves.

Domínio planejado
backup.henrisbatataria.com

URLs planejadas após a publicação
https://backup.henrisbatataria.com/
https://backup.henrisbatataria.com/privacidade.html
https://backup.henrisbatataria.com/termos.html

ATENÇÃO
1. Este site precisa ser publicado em um repositório GitHub SEPARADO e PÚBLICO (por exemplo, batataria-oauth-pages).
2. NÃO altere a visibilidade do repositório privado jorgprado/batataria-backup.
3. Não coloque este site no repositório de backup privado se a conta usa GitHub Free; o GitHub Pages em contas Free exige repositório público.
4. Não publique nenhum .env, token, Client Secret, SUPABASE_SERVICE_ROLE_KEY ou age-identity.txt.
5. O domínio é apenas um subdomínio. Ao configurar DNS na Hostinger, adicione apenas o registro CNAME para o host "backup" e não altere @, www, MX ou nameservers.
6. O registro CNAME planejado é: Host/Nome=backup; Aponta para=jorgprado.github.io; TTL=padrão. Configure o Custom domain no GitHub Pages antes/de acordo com as instruções do GitHub.
7. A propriedade de henrisbatataria.com também deve ser verificada no Google Search Console, conforme o Google Auth Platform solicitar.

As páginas representam a configuração pretendida do BATATARIA Backup. Antes de publicar, confira se as práticas descritas continuam verdadeiras após o workflow ser finalizado e testado. Em particular, a retenção de 30 dias/365 dias e o processo de restauração ainda precisam ser efetivamente validados.

Publicação pelo GitHub Pages
- Criar um novo repositório público chamado batataria-oauth-pages.
- Enviar os arquivos desta pasta para a raiz da branch main.
- Em Settings > Pages, selecionar Deploy from a branch, branch main, pasta /(root), salvar.
- Em Custom domain, informar backup.henrisbatataria.com e salvar.
- Na Hostinger, zona DNS de henrisbatataria.com, adicionar CNAME com nome backup e destino jorgprado.github.io.
- Aguardar propagação DNS e emissão HTTPS pelo GitHub Pages.
- Abrir e testar todas as três URLs por uma janela anônima.
- No Google Auth Platform, adicionar henrisbatataria.com a Authorized domains e verificar a propriedade no Search Console.
- Só então preencher as URLs de Homepage, Privacy Policy e Terms of Service e considerar publicar o OAuth app.

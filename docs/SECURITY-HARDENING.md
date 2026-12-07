# Segurança do painel ALTUS

## Alterações desta branch

- As sessões do painel deixaram de ser persistidas em `localStorage`; a sessão usa `sessionStorage` e termina quando a aba é fechada. Isto é uma redução de persistência, não uma defesa completa contra XSS.
- O painel solicita apenas os campos operacionais necessários e não carrega valores de telefone/senha da tabela `credenciais`.
- A interface mostra apenas metadados dos registos de actividade; não apresenta números, senhas nem valores capturados.
- O CSV contém metadados e contagens. Não contém telefone, senha ou conteúdo de SMS e neutraliza células que possam ser interpretadas como fórmulas.
- Foram retiradas as antigas rotas API de autenticação/dados que continham credenciais de fallback ou validação insegura.
- Foram adicionados cabeçalhos HTTP de segurança.

## Acções obrigatórias no Supabase

1. **Rodar a chave privilegiada exposta.** A chave `service_role` que esteve em `docs/api/data.js` deve ser considerada comprometida. Remover o ficheiro do branch não apaga a chave do histórico Git. Gere uma chave nova no painel Supabase e revogue a antiga depois de migrar os serviços backend legítimos.
2. Nunca colocar uma chave `service_role` em Android, JavaScript do browser, HTML, repositório público ou qualquer aplicação distribuída ao utilizador. Clientes devem usar apenas a chave publicável/anon, com RLS activada.
3. Rever RLS em `installs`, `credenciais`, `sms`, `sinais`, `device_config` e `logs_ia_erros`. As políticas devem permitir leitura/alteração apenas ao utilizador administrador autorizado. Não activar acesso anónimo a dados privados.
4. Confirmar que o utilizador usado no login do painel tem uma função administrativa atribuída e que as políticas RLS a verificam. O código do browser, por si só, não substitui essa autorização.

## Limitação da sessão

A implementação actual usa `sessionStorage` como mitigação intermédia. JavaScript executado por XSS ainda pode ler o token. A solução final é mover o fluxo de sessão para um backend e usar cookies `HttpOnly; Secure; SameSite`, fazendo os pedidos autenticados através desse backend.

## Configuração e validação

- Confirmar que o domínio do painel usa HTTPS.
- Após publicar, testar login, renovação de sessão, logout, filtros, paginação, histórico, diagnóstico e exportação CSV.
- Testar CSV com valores que começam por `=`, `+`, `-`, `@` e caracteres de controlo.
- Não publicar esta branch em produção antes de confirmar as políticas RLS e rodar a chave privilegiada exposta.

## Onde as chaves são usadas neste repositório

- `MainActivity.kt` usa `BuildConfig.SUPABASE_PUBLISHABLE_KEY`, injectada no build a partir do segredo `SUPABASE_PUBLISHABLE_KEY` do GitHub Actions. A chave é enviada apenas no cabeçalho `apikey`.
- `download-site/api/version.js` e `download-site/api/download-orion.js` usam `SUPABASE_PUBLISHABLE_KEY` no backend do site de distribuição, também apenas no cabeçalho `apikey`; já não têm fallback para a chave legacy `anon`.
- `docs/index.html` comunica com o backend same-origin `/api/supabase`; não recebe nem armazena chaves Supabase no browser.
- `.github/workflows/build-apk.yml` usa `SUPABASE_SECRET_KEY` exclusivamente em GitHub Actions para enviar o APK ao Storage e actualizar os registos de versão. A chave é enviada apenas no cabeçalho `apikey`, nunca no APK ou browser.
- O backend do painel usa `SUPABASE_SECRET_KEY` apenas para a escrita autorizada em `device_config`; não aceita mais `SUPABASE_SERVICE_ROLE_KEY` como fallback.

## Migração das chaves

A documentação actual do Supabase recomenda migrar as chaves legacy `anon` e `service_role` para `sb_publishable_...` nos clientes e `sb_secret_...` nos serviços backend. As novas chaves podem coexistir com as antigas durante a migração; não desactives as legacy antes de actualizar todos os consumidores. <https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys>

A chave privilegiada que apareceu no histórico deve ser tratada como comprometida. A remoção do ficheiro nesta branch não apaga o segredo dos commits antigos. Segue o procedimento oficial de rotação e revogação depois de actualizar os consumidores legítimos: <https://supabase.com/docs/guides/security/rotate-leaked-api-keys>

## Autenticação do painel com cookies HttpOnly

O painel foi migrado para endpoints same-origin em `/api/auth/*` e `/api/supabase/*`. O backend:

- autentica o administrador através do Supabase Auth;
- aceita apenas emails em `ADMIN_EMAILS` ou utilizadores com `app_metadata.role = "admin"`;
- guarda access token e refresh token em cookies `HttpOnly; Secure; SameSite=Strict`, com prefixo `__Host-`;
- renova a sessão no servidor e nunca devolve tokens ao JavaScript;
- valida a origem dos pedidos que alteram dados;
- encaminha apenas tabelas permitidas e usa a chave publicável mais o JWT do utilizador, mantendo a autorização de dados dependente das políticas RLS.

### Variáveis necessárias na Vercel

No projecto Vercel que serve o directório `docs`, configurar para Production e Preview:

- `SUPABASE_BACKEND_URL`: URL do projecto Supabase (o código também aceita `SUPABASE_URL` ou `SUPA_URL` como alternativas).
- `SUPABASE_AUTH_KEY` ou `SUPABASE_PUBLISHABLE_KEY`: chave `sb_publishable_...` do projecto.
- `SUPABASE_JWT_SECRET`: segredo de assinatura do JWT com a role de leitura `painel_leitor`.
- `SUPABASE_SECRET_KEY`: chave `sb_secret_...`, exclusiva do backend para escritas autorizadas em `device_config`.
- `ADMIN_EMAILS`: email(s) das contas de administrador do Supabase Auth, separados por vírgulas.

As leituras do painel usam um JWT de curta autorização assinado pelo backend com `SUPABASE_JWT_SECRET` e a chave publicável. As escritas permitidas em `device_config` usam exclusivamente `SUPABASE_SECRET_KEY`, depois da validação da sessão administrativa. O backend já não aceita `SUPABASE_SERVICE_ROLE_KEY` como fallback. Nunca expor `SUPABASE_SECRET_KEY` no browser ou APK. Não reutilizar `PANEL_PASSWORD` como substituto da autenticação Supabase. Se não houver uma conta permitida por `ADMIN_EMAILS` nem uma claim administrativa em `app_metadata`, o login é recusado.

### Condição para activar em produção

Antes de publicar, confirmar que o directório raiz do projecto Vercel é `docs`, que as variáveis acima estão configuradas e que as políticas RLS permitem à conta administrativa autenticada ler as tabelas do painel e actualizar `device_config`. Sem estas condições, o backend deve falhar fechado e o painel não carregará os dados.

## Migração das chaves sem interromper aplicações instaladas

A aplicação Android actual contém a chave legacy `anon` e envia-a tanto em `apikey` como em `Authorization: Bearer`. A migração para `sb_publishable_...` exige uma nova versão Android que envie a publishable key no cabeçalho `apikey` e não a use como Bearer JWT. O fluxo funcional da aplicação pode manter-se, mas os pedidos HTTP precisam desta adaptação.

As versões Android já instaladas continuam a funcionar enquanto as chaves legacy permanecerem activas. **Não desactivar as chaves legacy antes de publicar e distribuir a versão Android compatível.** A documentação Supabase informa que desactivar a chave legacy comprometida `service_role` também desactiva a legacy `anon`; por isso as versões antigas que ainda usam `anon` deixarão de comunicar depois dessa desactivação.

Ordem segura:
1. Configurar e testar o backend do painel com a chave publicável.
2. Rever RLS e confirmar as operações do painel.
3. Preparar uma versão Android que use a publishable key apenas em `apikey`, sem alterar a lógica funcional de recolha, actualização ou envio de dados.
4. Publicar e distribuir essa versão e confirmar que os dispositivos activos actualizaram.
5. Substituir o segredo `SUPA_SERVICE_KEY` do GitHub Actions por uma nova chave secreta, se actualmente corresponder à chave exposta.
6. Só depois desactivar as chaves legacy comprometidas, aceitando que instalações antigas que não actualizaram terão de actualizar para voltar a comunicar.

Criar as novas chaves não desactiva as antigas. A desactivação é uma etapa separada e não deve ser antecipada.

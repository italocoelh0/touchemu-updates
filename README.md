# Assets para o OAuth Consent Screen (Google Cloud)

Estes arquivos são públicos e devem ir para a raiz do repo **`touchemu-updates`**
(com GitHub Pages habilitado em `main` / `/root`).

## Arquivos

| Arquivo | Uso no Google Cloud Console |
|---------|-----------------------------|
| `privacy.html` | **Link da Política de Privacidade** → `https://italocoelh0.github.io/touchemu-updates/privacy.html` |
| `terms.html` | **Link dos Termos de Serviço** → `https://italocoelh0.github.io/touchemu-updates/terms.html` |
| `logo.png` | **Logotipo do app** (120×120 PNG, 393 bytes) |

## Preenchimento sugerido

| Campo do Console | Valor |
|------------------|-------|
| Nome do app | `dofus-bot` |
| E-mail para suporte do usuário | `acontadoemu@gmail.com` |
| Página inicial do aplicativo | `https://github.com/italocoelh0/touchemu-updates` |
| Link da Política de Privacidade | `https://italocoelh0.github.io/touchemu-updates/privacy.html` |
| Link dos Termos de Serviço | `https://italocoelh0.github.io/touchemu-updates/terms.html` |
| Domínios autorizados | `italocoelh0.github.io`, `github.com` |
| E-mail do desenvolvedor | `acontadoemu@gmail.com` |
| User Type | **External** (obrigatório para `@gmail.com` pessoal) |

## Justificativa do escopo (`gmail.readonly`)

Cole no campo de justificativa quando o Google pedir:

> O aplicativo é um cliente desktop local para o jogo Dofus Touch. Ele precisa de
> acesso de leitura ao Gmail apenas para localizar o e-mail de código de verificação
> enviado pela Ankama e preencher o código automaticamente no cliente do jogo. Nenhum
> outro e-mail é lido, armazenado ou transmitido. Todo o processamento ocorre no
> computador do usuário. A política de privacidade está publicada em
> https://italocoelh0.github.io/touchemu-updates/privacy.html

## Depois de publicar

1. Google Cloud Console → **Publish App** (escopo sensível → verificação)
2. Aguardar aprovação (horas a dias úteis)
3. Rodar `npm run gmail:oauth` na pasta `viewer` para gerar o novo refresh token
4. Rodar `npm run build` para o token entrar no exe

## Gerar o logo novamente

```bash
cd viewer
node scripts/generate-oauth-logo.js
```

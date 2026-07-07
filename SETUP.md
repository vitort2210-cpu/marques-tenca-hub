# Hub Marques & Tenca Advogados — Guia de Provisionamento

Este hub é uma cópia isolada do modelo usado na Zelo, **100% separado** (Firebase, GitHub e mídia próprios). O código já está pronto; falta apenas **você criar as contas na nuvem e colar as chaves** nos lugares marcados com `TODO`.

Tempo estimado: ~30–40 min.

---

## 0. Estrutura dos arquivos

```
marques-tenca-hub/
├── index.html            ← Hub principal (login, abas, checklist OAB)
├── planejador/index.html ← Planejador de cada ciclo (aberto pelo hub)
├── firestore.rules       ← Regras de segurança do banco
├── logo.svg              ← Logo recriado (troque pela arte oficial se quiser)
├── .nojekyll             ← Necessário para o GitHub Pages
└── SETUP.md              ← Este guia
```

Todos os valores a preencher aparecem como `TODO_...` no topo de `index.html`
(bloco “CONFIG — Marques & Tenca”) e os mesmos de Firebase em `planejador/index.html`.

---

## 1. Firebase (banco + login)

1. Acesse <https://console.firebase.google.com> → **Adicionar projeto**.
2. Nome do projeto: **`marques-tenca-hub`** (se o ID já existir, o Firebase sugere um; anote o ID real).
3. Pode desativar o Google Analytics (não é necessário).
4. Dentro do projeto, crie um **App da Web** (ícone `</>`): dê um apelido (ex.: “Hub Web”) e **não** marque “Firebase Hosting”.
5. O Firebase mostra o objeto `firebaseConfig`. Copie os valores e cole em **dois arquivos** (`index.html` e `planejador/index.html`), substituindo:
   - `apiKey: "TODO_FIREBASE_API_KEY"`
   - `messagingSenderId: "TODO_SENDER_ID"`
   - `appId: "TODO_APP_ID"`
   - (Confira se `projectId`/`authDomain`/`storageBucket` batem com o ID real do projeto — se o ID sugerido tiver um sufixo, ajuste as 3 linhas.)

### 1a. Ativar o Firestore
1. Menu lateral → **Firestore Database** → **Criar banco de dados**.
2. Modo de produção. Região: **`southamerica-east1` (São Paulo)**.
3. Aba **Regras** → apague o conteúdo e cole **todo** o arquivo `firestore.rules` → **Publicar**.

### 1b. Ativar o login com Google
1. Menu → **Authentication** → **Começar**.
2. Aba **Sign-in method** → habilite **Google** → salve.
3. Aba **Settings → Authorized domains** → adicione o domínio do GitHub Pages:
   **`vitort2210-cpu.github.io`** (e `localhost` já vem por padrão).

> Enquanto o projeto não estiver criado, o hub abre na tela de login mas não conecta — é o esperado. O código tem um timeout de 8s que evita travar caso o Firestore esteja indisponível.

---

## 2. Cloudinary (imagens e vídeos) — conta nova e dedicada

1. Crie uma conta em <https://cloudinary.com> (nova, só para o Marques & Tenca).
2. No **Dashboard**, copie o **Cloud name** e cole em `index.html`:
   `const CLOUDINARY_CLOUD = "TODO_CLOUDINARY_CLOUD";`
3. **Settings → Upload → Upload presets → Add upload preset**:
   - **Preset name:** `marques_tenca` (exatamente este — já está no código)
   - **Signing Mode:** **Unsigned**
   - (Opcional) **Folder:** `marques-tenca` para organizar os arquivos.
   - Salve.

---

## 3. EmailJS (notificações) — opcional, mas recomendado

Se pular esta etapa, o hub funciona normalmente; apenas não envia e-mails de aviso.

1. Crie conta em <https://www.emailjs.com>.
2. **Email Services** → adicione um serviço (ex.: Gmail) → copie o **Service ID**.
3. **Email Templates** → crie um template com as variáveis `{{item}}`, `{{ciclo}}`, `{{quem}}`, `{{link}}`, `{{destino}}` → copie o **Template ID**.
4. **Account → API Keys** → copie a **Public Key**.
5. Cole os três em `index.html`:
   - `EMAILJS_SERVICE  = "TODO_EMAILJS_SERVICE";`
   - `EMAILJS_TEMPLATE = "TODO_EMAILJS_TEMPLATE";`
   - `EMAILJS_PUBLIC   = "TODO_EMAILJS_PUBLIC";`

---

## 4. GitHub + publicação (GitHub Pages)

1. Crie um repositório **novo e separado**: <https://github.com/new> → nome **`marques-tenca-hub`** (público).
2. Suba os arquivos desta pasta (`index.html`, `planejador/`, `firestore.rules`, `logo.svg`, `.nojekyll`, `SETUP.md`).
   - Pela web: **Add file → Upload files** (arraste tudo). O `.nojekyll` pode não aparecer no explorador do Windows — se sumir, crie um arquivo vazio com esse nome no repositório.
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: **`main`** / **`/root`** → Save.
4. Em ~1 min o site fica em: **`https://vitort2210-cpu.github.io/marques-tenca-hub/`**
5. Confirme que esse domínio está nos **Authorized domains** do Firebase (passo 1b).

---

## 5. Depois da reunião de confirmação — liberar acesso ao cliente

Quando o escritório confirmar, adicione os e-mails **Google** deles em **dois lugares**:

**a) `index.html`** (topo, bloco de papéis):
```js
const CLIENTE_EMAILS      = ["advogado@exemplo.com"];   // e-mail(s) do escritório
const VISUALIZADOR_EMAILS = ["designer@estudio.com"];   // designer (opcional, só leitura)
```
Adicione os mesmos em `NOTIFY_EMAILS` se quiser que recebam os avisos.

**b) `firestore.rules`** (função `isAuthorized`): descomente/adicione os mesmos e-mails e **publique as regras de novo** no Console.

> Os dois precisam bater: o `index.html` controla o que aparece; as `firestore.rules` controlam quem pode ler/gravar no banco.

Papéis:
- **editor** (você): acesso total.
- **cliente**: valida copy/design, vê métricas e base de dados.
- **visualizador** (design): sobe artes e vê a base, sem validar.

---

## 6. Logo oficial (opcional)

O hub usa `logo.svg` (recriação da marca). Para usar a arte oficial:
- Salve o arquivo como **`logo.png`** na raiz do repositório. O código tenta `logo.png` primeiro e só usa o `logo.svg` como reserva — nenhuma alteração de código necessária.

---

## Checklist rápido

- [ ] Projeto Firebase criado e `firebaseConfig` colado nos 2 HTML
- [ ] Firestore criado + `firestore.rules` publicadas
- [ ] Login Google ativado + domínio do Pages autorizado
- [ ] Cloudinary: cloud name colado + preset `marques_tenca` (unsigned)
- [ ] EmailJS: 3 chaves coladas (ou etapa pulada de propósito)
- [ ] Repositório criado + arquivos enviados + Pages ligado
- [ ] (Pós-reunião) e-mails do cliente/design no `index.html` **e** nas `firestore.rules`

---

## Novidade em relação ao hub da Zelo

**Checklist de conformidade OAB (Provimento 205/2021)** nas abas **Copy** e **Conteúdos**:
cada peça tem um checklist de 6 itens (sobriedade, sem captação, sem promessa de resultado,
sem menção promocional a honorários, sem comparação, identificação profissional). O selo mostra
`X/6` e fica **✓ Conforme** quando tudo é marcado — para revisar cada peça antes de aprovar.

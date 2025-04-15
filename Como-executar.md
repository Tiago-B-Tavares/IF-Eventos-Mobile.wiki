# 📦 Como rodar localmente

### 1. Clone o repositório
```
git clone https://github.com/seu-usuario/ifeventos-mobile.git
cd ifeventos-mobile
```

### 2. Instale as dependências
```
npm install
```

### 3. Crie o arquivo de variáveis de ambiente
```
cp .env.example .env
```

> ✍️ Edite o arquivo `.env` com suas configurações (exemplo abaixo):

```env
API_URL=http://localhost:3333
CLERK_PUBLISHABLE_KEY=chave_publica_do_clerk
```

Certifique-se de que a API do backend esteja rodando na URL definida acima.

### 4. Inicie o app com Expo
```
npx expo start
```

Use o app **Expo Go** no celular ou o emulador Android/iOS para testar.

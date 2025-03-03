```shell
npx create-next-app@latest
```

```shell
Would you like to use TypeScript? No / `Yes`
Would you like to use ESLint? No / `Yes`
Would you like to use Tailwind CSS? No / `Yes`
Would you like your code inside a `src/` directory? No / `Yes`
Would you like to use App Router? (recommended) No / `Yes`
Would you like to use Turbopack for `next dev`?  No / `Yes`
Would you like to customize the import alias (`@/*` by default)? `No` / Yes
What import alias would you like configured? @/*
```

Instalar icones
```shell
npm install  @tabler/icons-react
```

#### Configurando o Banco de Dados
```shell
npm install prisma --save-dev

npx prisma init --datasource-provider sqlite
npx prisma init --datasource-provider postgresql

```

#### Criiando a primeira migration
```shell
prisma migrate dev --name init
```

#### Quando alterar algo na Model ou criar uma tabela nova
```shell
prisma migrate dev --name added_job_title

npx prisma migrate dev --name sessions
```





```shell
npm install prisma --save-dev
```

```shell
npm i -g vercel

vercel login

vercel env add DATABASE_URL

vercel rm env DATABASE_URL

vercel --prod

vercel logout
```

### Para funcionar o banco neon na vercel, inserir esta linha no arquivo package.json dentro de "scripts": {}
```shell
"scripts": {
    "postinstall": "prisma generate"
  },
```

### Site para pegar validação do e-mail
```shell
https://regexr.com/

([A-Z])\w+[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?

```


```shell
npm i date-fns
```


```shell
```
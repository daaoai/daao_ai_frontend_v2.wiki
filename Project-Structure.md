## 🔧 **Project Structure**

```bash
daao_ai_frontend/
│
├── public/                # Public assets (e.g., favicon)
│   ├── favicon.ico        # favicon
│   ├── assets/            # assets used in design (svg)
│   └── images/            # images served public (jpg/webm if possible)
├── src/                   # Source files
│   ├── assets/            # Other assets (not much)
│   │   ├── icons/         # Icon assets
│   │   └── images/        # Image assets
│   ├── components/
│   │   ├── dashboard/     # components used for all the cards etc in the app
│   │   ├── landing/       # only used on the landing page
│   │   ├── navigation/    # only for nav bars
│   │   ├── table/         # only for tables
│   │   ├── ui/            # shadcn installs, don't mess
│   │   ├── footer.tsx
│   │   ├── head-component.tsx
│   │   ├── logo-component.tsx
│   │   ├── page-layout.tsx
│   │   └── theme-provider.tsx
│   ├── lib/               # Utility functions and configurations
│   │   ├── links.tsx
│   │   ├── types.ts       # define new types here if they will be reused
│   │   └── utils.ts       
│   ├── pages/             # Next.js pages and API routes
│   │   ├── api/           # API routes (e.g., NextAuth)
│   │   ├── app/           # main app pages
│   │   ├── _app.tsx       # Next.js custom App component
│   │   ├── 404.tsx        # 404 page
│   │   └── index.tsx      # Homepage
│   └── wagmi.ts           # Wagmi configuration for Web3
├── .env.example           # Example environment variables
├── .gitignore             # Files and directories to ignore in Git
├── bun.lockb              # Bun lock file for dependencies
├── components.json        # Shadcn component configuration
├── next-env.d.ts          # Next.js environment types
├── next.config.js         # Next.js configuration
├── package.json           # Project dependencies and scripts
├── postcss.config.js      # PostCSS configuration for TailwindCSS
├── README.md              # Project documentation
├── tailwind.config.ts     # TailwindCSS configuration
└── tsconfig.json          # TypeScript configuration

```
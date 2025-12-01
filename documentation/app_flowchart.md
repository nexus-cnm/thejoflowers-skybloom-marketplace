flowchart TD
    Home[Home Page] -->|Go to Sign In| SignIn[Sign In Page]
    Home -->|Go to Sign Up| SignUp[Sign Up Page]
    SignIn -->|Submit Credentials| AuthAPI[Auth API Route]
    SignUp -->|Submit Credentials| AuthAPI
    AuthAPI -->|Use Better Auth| BetterAuth[Better Auth Service]
    BetterAuth -->|Query User| DB[Database via Drizzle ORM]
    DB -->|Return User Data| BetterAuth
    BetterAuth -->|Return Session| AuthAPI
    AuthAPI -->|Authentication Success| Dashboard[Dashboard Layout]
    AuthAPI -->|Authentication Failure| Home
    Dashboard --> Sidebar[App Sidebar]
    Dashboard --> ThemeToggle[Theme Toggle Component]
    Dashboard -->|Click Sign Out| AuthAPI
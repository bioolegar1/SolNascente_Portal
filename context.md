# Planejamento do Projeto - Temperos & Condimentos

Este documento organiza o desenvolvimento utilizando a metodologia de **Milestones** (Marcos de Entrega) e **Issues** (Tarefas).

---

## 🚩 Milestone 1: Fundação (Setup & Infra)
**Objetivo:** Ter o ambiente de desenvolvimento pronto, o banco de dados estruturado e a segurança básica configurada. Ao final deste marco, não teremos telas visuais, mas teremos toda a lógica de dados pronta.

### Issues Vinculadas:

#### Issue 01: [SETUP] Inicialização do Projeto Nuxt
**Descrição:**
Configurar o "esqueleto" da aplicação.
- [ ] Inicializar Nuxt 3.
- [ ] Configurar ESLint + Prettier (Qualidade de código).
- [ ] Instalar `@nuxtjs/supabase` e `@nuxtjs/tailwindcss`.
- [ ] Configurar variáveis de ambiente (`.env`).

#### Issue 02: [DB] Arquitetura do Banco de Dados
**Descrição:**
Rodar scripts SQL no Supabase para criar a estrutura.
- [ ] Criar tabela `categories`.
- [ ] Criar tabela `products` (com JSON para tabela nutricional).
- [ ] Criar tabela `product_images`.
- [ ] Criar tabela `profiles` (Admin).

#### Issue 03: [SECURITY] Storage e RLS (Políticas de Segurança)
**Descrição:**
Configurar onde as imagens ficam e quem pode mexer nelas.
- [ ] Criar Bucket `catalog-images`.
- [ ] Bloquear delete/update para usuários anônimos (RLS).
- [ ] Liberar leitura pública dos produtos.

---

## 🚩 Milestone 2: Backoffice (Painel Administrativo)
**Objetivo:** Permitir que o dono da empresa cadastre os 100 produtos. Ao final deste marco, o sistema já é útil para a empresa, servindo como um catálogo interno digitalizado.

### Issues Vinculadas:

#### Issue 04: [AUTH] Login e Proteção de Rotas
**Descrição:**
Garantir que apenas o admin acesse o painel.
- [ ] Tela de Login.
- [ ] Integração com Supabase Auth.
- [ ] Middleware para bloquear rota `/admin` para não logados.

#### Issue 05: [FEATURE] CRUD de Categorias
**Descrição:**
Gestão básica das categorias dos temperos.
- [ ] Listar categorias.
- [ ] Criar/Editar/Excluir categorias.

#### Issue 06: [FEATURE] Gestão de Produtos e Upload
**Descrição:**
A parte mais complexa do sistema admin.
- [ ] Formulário de cadastro (Nome, Descrição, Nutricional).
- [ ] **Upload de Imagens:** Enviar para o Storage -> Pegar Link -> Salvar no Banco.
- [ ] Listagem de produtos cadastrados com paginação simples.

---

## 🚩 Milestone 3: Vitrine (Área Pública)
**Objetivo:** Apresentar os produtos para o cliente final e garantir que o Google encontre o site (SEO). É a entrega final do MVP.

### Issues Vinculadas:

#### Issue 07: [UI] Identidade Visual e Home Page
**Descrição:**
A cara do site.
- [ ] Componentes globais: Navbar (Menu) e Footer.
- [ ] Página Inicial (Banner e Categorias destaque).
- [ ] Páginas Institucionais (Sobre e Contato).

#### Issue 08: [FEATURE] Catálogo e Busca
**Descrição:**
Onde o cliente encontra o que quer.
- [ ] Página `/produtos`.
- [ ] Filtro lateral (Query no Supabase).
- [ ] Barra de busca (Search text).

#### Issue 09: [SEO] Página de Detalhe do Produto
**Descrição:**
A página que vende o produto.
- [ ] Rota dinâmica `/produto/[slug]`.
- [ ] Galeria de imagens (Carrossel).
- [ ] Exibição da Tabela Nutricional formatada.
- [ ] Meta Tags dinâmicas (Título e Descrição para o Google).

---

## 💡 Como usar este guia no GitHub?

1.  Vá na aba **Milestones** do seu repositório e crie os 3 Milestones listados acima (Fase 1, Fase 2, Fase 3).
2.  Crie as **Issues** listadas.
3.  Dentro de cada Issue, no menu lateral direito, procure a opção **Milestone** e selecione a qual fase aquela tarefa pertence.

**Resultado:** Você verá uma barra de progresso enchendo conforme completa as tarefas da Fase 1, te dando clareza visual de quanto falta para terminar.
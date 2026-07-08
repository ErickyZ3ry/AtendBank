# ATENDBANK    
[gestores] 
       │
       ├──► [colaboradores] ──► [transacoes] (Histórico de Saldos)
       │         │
       │         ├──► [pedidos_loja] (Fila de Compras/Estoque)
       │         │
       │         └──► [pedidos_folga] (Fila de Escala)
       │
       ├──► [produtos] (Inventário e Controle de Estoque)
       ├──► [regras] (Critérios de Pagamento da Folha)
       └──► [configuracoes] (Preços Globais e Calendário)

---

## 🚀 Guia de Instalação e Configuração

### 1. Preparação do Banco de Dados (Supabase)
Execute o script abaixo dentro do **SQL Editor** do seu painel Supabase para criar a estrutura e a tabela de fila de atendimento da lanchonete:

Para o código completo é necessário solicitar a versão a atual.

```sql
CREATE TABLE IF NOT EXISTS pedidos_loja (
    id SERIAL PRIMARY KEY,
    colaborador_id UUID REFERENCES colaboradores(id) ON DELETE CASCADE,
    gestor_id UUID REFERENCES gestores(id) ON DELETE CASCADE,
    itens TEXT NOT NULL, 
    valor_total INTEGER NOT NULL,
    status TEXT DEFAULT 'PENDENTE', 
    criado_em TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now())
);

ALTER TABLE pedidos_loja DISABLE ROW LEVEL SECURITY;
NOTIFY pgrst, 'reload schema';
(Certifique-se também de criar um bucket público chamado avatars na aba de Storage para que o compressor de imagens possa salvar os avatares devidamente).

2. Vinculação do Código
No topo dos arquivos gestor.js e app.js, configure as variáveis de ambiente com as credenciais do seu projeto:

JavaScript
const SUPABASE_URL = '[https://seu-projeto.supabase.co](https://seu-projeto.supabase.co)';
const SUPABASE_KEY = 'sua-chave-anon-public-jwt';
🔒 Copyright e Termos Legais
Todo o código-fonte, arquitetura de dados, lógicas de interface e marcas associadas a este ecossistema estão sob proteção de direitos autorais proprietários.

Plaintext
============================================================================
PROJETO: ATENDBUCKS | ATENDGESTOR | CENTRAL
============================================================================
Copyright (c) 2026 Erick Araújo. Todos os direitos reservados.

AVISO LEGAL:
Este software e seu código-fonte são de propriedade exclusiva de Erick Araújo.
É estritamente proibida a cópia, reprodução, distribuição, publicação,
modificação ou uso (comercial ou não) deste código sem a autorização 
prévia e expressa do autor.

Desenvolvido e arquitetado por: Erick Araújo
============================================================================

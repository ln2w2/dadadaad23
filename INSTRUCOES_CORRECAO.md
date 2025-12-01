# Correção do Contador de Visitantes

## O que foi corrigido?

O problema era que o contador estava usando **localStorage**, que é específico de cada navegador. Quando você abria o site em outro navegador, a contagem reiniciava porque cada navegador tem seu próprio localStorage isolado.

## Solução implementada

Agora o sistema usa um **banco de dados SQLite no servidor** para armazenar os IPs dos visitantes de forma persistente. Isso garante que:

1. ✅ A contagem funciona entre diferentes navegadores
2. ✅ A contagem funciona entre diferentes dispositivos
3. ✅ Os dados persistem mesmo após reiniciar o servidor
4. ✅ Cada IP único é contado apenas uma vez

## Arquivos modificados

### 1. `/server/index.ts` - Backend com banco de dados
- Adicionado banco de dados SQLite
- Criada tabela `visitors` para armazenar IPs únicos
- Adicionado endpoint `POST /api/visit` para registrar visitas
- Adicionado endpoint `GET /api/visitors` para obter contagem

### 2. `/client/src/pages/Home.tsx` - Frontend
- Removida dependência do localStorage
- Agora faz requisição para o backend via API
- Registra visita com IP do visitante
- Exibe contagem total de visitantes únicos

### 3. `/package.json` - Dependências
- Adicionado `better-sqlite3` para banco de dados
- Adicionado `@types/better-sqlite3` para TypeScript

## Como instalar e testar

### 1. Instalar dependências

```bash
cd /home/ubuntu
pnpm install
```

### 2. Executar em modo desenvolvimento

```bash
pnpm dev
```

O servidor iniciará em `http://localhost:5173` (Vite dev server)

### 3. Testar a funcionalidade

1. Abra o site no navegador
2. Veja o contador no rodapé da página
3. Abra em outro navegador (Chrome, Firefox, Edge, etc.)
4. O contador **não deve reiniciar** - deve manter o mesmo valor
5. Feche e abra novamente - o contador persiste

### 4. Build para produção

```bash
pnpm build
pnpm start
```

O servidor de produção iniciará em `http://localhost:3000`

## Estrutura do banco de dados

### Tabela: `visitors`

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | INTEGER | ID único (auto-incremento) |
| `ip` | TEXT | Endereço IP do visitante (único) |
| `first_visit` | DATETIME | Data/hora da primeira visita |
| `last_visit` | DATETIME | Data/hora da última visita |

## API Endpoints

### POST /api/visit
Registra uma nova visita com o IP do visitante.

**Request:**
```json
{
  "ip": "123.456.789.0"
}
```

**Response:**
```json
{
  "success": true,
  "totalVisitors": 42
}
```

### GET /api/visitors
Retorna o total de visitantes únicos.

**Response:**
```json
{
  "success": true,
  "totalVisitors": 42
}
```

## Localização do banco de dados

O arquivo do banco de dados será criado automaticamente em:
- Desenvolvimento: `/home/ubuntu/server/visitors.db`
- Produção: `/home/ubuntu/dist/visitors.db`

## Observações importantes

1. **Backup**: Faça backup do arquivo `visitors.db` regularmente
2. **Deploy**: Ao fazer deploy, certifique-se de que o servidor tem permissão de escrita no diretório
3. **Escalabilidade**: Para sites com muito tráfego, considere migrar para PostgreSQL ou MySQL
4. **Privacy**: O sistema armazena IPs - certifique-se de estar em conformidade com LGPD/GDPR

## Testando em diferentes navegadores

Para verificar que está funcionando corretamente:

1. Abra no Chrome - veja o contador (ex: 1 visualização)
2. Abra no Firefox - o contador deve mostrar o mesmo valor (1 visualização)
3. Abra no Edge - o contador continua mostrando o mesmo valor
4. Use uma VPN ou rede diferente - o contador aumenta (novo IP)

## Troubleshooting

### Erro: "Cannot find module 'better-sqlite3'"
Solução: Execute `pnpm install` novamente

### Contador não atualiza
Solução: Verifique o console do navegador para erros de API

### Banco de dados não persiste
Solução: Verifique permissões de escrita no diretório do servidor

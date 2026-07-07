# Template de Migração para `gws_edocman_documents`

## Objetivo

Este documento serve como modelo para futuras migrações de documentos para o componente **eDocman**.

### Premissas

- **Destino:** sempre será a tabela `gws_edocman_documents`.
    
- **Origem:** pode variar entre diferentes bancos e tabelas.
    
- O objetivo é apenas alterar os campos da origem, mantendo a estrutura do destino.
    

---

# Estrutura da Migração

A migração sempre seguirá o padrão:

```sql
INSERT INTO banco_destino.gws_edocman_documents (

    /* Colunas da tabela de destino */

)
SELECT

    /* Campos da origem + valores padrão */

FROM banco_origem.tabela_origem;
```

---

# Template Base

```sql
INSERT INTO banco_destino.gws_edocman_documents (

    id,
    title,
    alias,
    filename,
    original_filename,
    document_version,
    image,
    document_url,
    access,
    license_id,
    short_description,
    description,
    metakey,
    metadesc,
    rating_count,
    rating_sum,
    hits,
    downloads,
    asset_id,
    created_user_id,
    created_time,
    modified_user_id,
    modified_time,
    checked_out,
    checked_out_time,
    ordering,
    published,
    user_ids,
    language,
    indexed_content,
    tags,
    indicators,
    publish_up,
    publish_down,
    params,
    view_url,
    file_size,
    document_history,
    is_locked,
    locked_by,
    locked_time,
    owner_group_ids,
    accesspicker,
    download_limit_per_user,
    send_reminder,
    download_password,
    exclude_indexing,
    missing_files,
    checked_on,
    disable_download,
    hide_search_engines

)

SELECT

    /* ===== CAMPOS DA ORIGEM ===== */

 -- Identificação  
docman_document_id AS id,  
titulo AS title,  
slug AS alias,  
  
-- Arquivos  
arquivo AS filename,  
arquivo AS original_filename,  
'' AS document_version,  
NULL AS image,  
NULL AS document_url,  
  
-- Acesso  
1 AS `access`,  
0 AS license_id,  
  
-- Descrição  
'' AS short_description,  
CAST(descricao AS CHAR) AS description,  
'' AS metakey,  
'' AS metadesc,  
  
-- Estatísticas  
0 AS rating_count,  
0.00 AS rating_sum,  
hit AS hits,  
0 AS downloads,  
  
-- Controle Joomla  
0 AS asset_id,  
1 AS created_user_id,  
data_publicacao AS created_time,  
1 AS modified_user_id,  
NOW() AS modified_time,  
NULL AS checked_out,  
NULL AS checked_out_time,  
0 AS `ordering`,  
publicar AS published,  
  
-- Idioma e publicação  
NULL AS user_ids,  
'*' AS language,  
NULL AS indexed_content,  
NULL AS tags,  
NULL AS indicators,  
data_publicacao AS publish_up,  
NULL AS publish_down,  
  
-- Configurações  
NULL AS params,  
NULL AS view_url,  
'' AS file_size,  
NULL AS document_history,  
  
-- Controle  
0 AS is_locked,  
0 AS locked_by,  
NULL AS locked_time,  
NULL AS owner_group_ids,  
0 AS accesspicker,  
  
-- Download  
-1 AS download_limit_per_user,  
0 AS send_reminder,  
NULL AS download_password,  
  
-- Finalização  
0 AS exclude_indexing,  
0 AS missing_files,  
0 AS checked_on,  
0 AS disable_download,  
0 AS hide_search_engines
FROM `sombraa1_MPX_Nova_Bandeirante_trans`.`downloads`;

```

---

# Campos que normalmente precisam ser alterados

Estes campos variam conforme a estrutura da base de origem.

|Destino|Exemplo de origem|
|---|---|
|id|codigo|
|title|titulo|
|alias|slug / alias|
|filename|arquivo|
|original_filename|arquivo|
|image|imagem|
|document_url|url|
|description|descricao|
|hits|hit|
|created_time|data_publicacao|
|published|publicar|
|publish_up|data_publicacao|

---

# Campos que normalmente permanecem fixos

Esses valores raramente precisam ser alterados.

|Campo|Valor|
|---|---|
|access|1|
|license_id|0|
|document_version|''|
|rating_count|0|
|rating_sum|0.00|
|downloads|0|
|asset_id|0|
|created_user_id|1|
|modified_user_id|1|
|modified_time|NOW()|
|ordering|0|
|language|'*'|
|accesspicker|0|
|download_limit_per_user|-1|
|send_reminder|0|
|exclude_indexing|0|
|missing_files|0|
|checked_on|0|
|disable_download|0|
|hide_search_engines|0|

---

# Fluxo recomendado

## 1. Identificar a tabela de origem

Exemplo:

```sql
DESCRIBE downloads;
```

---

## 2. Mapear os campos

Criar apenas o SELECT.

```sql
SELECT
    codigo AS id,
    titulo AS title,
    descricao AS description
FROM downloads;
```

Validar o resultado.

---

## 3. Completar os valores padrão

Adicionar os campos obrigatórios da tabela `gws_edocman_documents`.

---

## 4. Executar a migração

```sql
INSERT INTO ...
SELECT ...
FROM ...
```

---

## 5. Validar

Quantidade de registros:

```sql
SELECT COUNT(*)
FROM banco_destino.gws_edocman_documents;
```

---

# Checklist

Antes de executar a migração, confirme:

-  Banco de origem correto.
    
-  Banco de destino correto.
    
-  Tabela de origem correta.
    
-  Campos da origem mapeados.
    
-  Valores padrão conferidos.
    
-  Datas mapeadas corretamente.
    
-  Arquivos físicos existentes.
    
-  Teste realizado apenas com `SELECT`.
    
-  Backup realizado.
    
-  Quantidade de registros validada.
    

---

# Boas práticas

- Nunca execute o `INSERT` sem validar primeiro o `SELECT`.
    
- Utilize `AS` para deixar explícito o mapeamento entre origem e destino.
    
- Documente cada migração, registrando quais campos da origem foram associados às colunas do eDocman.
    
- Mantenha este template como base e altere apenas os campos da origem (`campo_id`, `campo_titulo`, `campo_descricao`, etc.) conforme cada novo projeto. Dessa forma, a estrutura do destino permanece padronizada em todas as migrações.        │
        ▼
Aplicação de valores padrão
        │
        ▼
INSERT
        │
        ▼
gws_edocman_documents
```

---

# Boas Práticas

## 1. Sempre validar com SELECT

Antes de executar o `INSERT`, execute apenas:

```sql
SELECT
    ...
FROM downloads;
```

Assim é possível verificar se todos os dados estão sendo transformados corretamente.

---

## 2. Conferir a quantidade de registros

Origem:

```sql
SELECT COUNT(*)
FROM downloads;
```

Destino:

```sql
SELECT COUNT(*)
FROM dados_origem.gws_edocman_documents;
```

---

## 3. Conferir arquivos

Se `filename` e `original_filename` forem preenchidos posteriormente, confirme que os arquivos físicos existem no servidor.

---

## 4. Conferir IDs

Caso a tabela de destino utilize `AUTO_INCREMENT`, considere não migrar a coluna `id`, evitando erros de chave primária duplicada (`#1062`).

---

# Padrão Utilizado

Este modelo segue o fluxo:

```text
Banco Origem
      │
      ▼
Tabela Origem
      │
      ▼
SELECT
      │
      ▼
Mapeamento
      │
      ▼
Valores Padrão
      │
      ▼
INSERT
      │
      ▼
Tabela Destino
      │
      ▼
Validação
```

Este padrão pode ser reutilizado para qualquer migração de tabelas entre bancos MySQL, bastando alterar os nomes dos bancos, tabelas e o mapeamento dos campos.



SELECT

    /* ===== CAMPOS DA ORIGEM ===== */

    -- Identificação
    docman_document_id             AS id,
    title                          AS title,
    slug                           AS alias,

    -- Arquivos
    storage_path                   AS filename,
    NULL                           AS original_filename,
    ''                             AS document_version,
    NULL                           AS image,
    NULL                           AS document_url,

    -- Acesso
    1                              AS `access`,
    0                              AS license_id,

    -- Descrição
    ''                             AS short_description,
    CAST(description AS CHAR)      AS description,
    ''                             AS metakey,
    ''                             AS metadesc,

    -- Estatísticas
    0                              AS rating_count,
    0.00                           AS rating_sum,
    0                              AS hits,
    0                              AS downloads,

    -- Controle Joomla
    0                              AS asset_id,
    created_by                     AS created_user_id,
    created_on                     AS created_time,
    1                              AS modified_user_id,
    NOW()                          AS modified_time,
    NULL                           AS checked_out,
    NULL                           AS checked_out_time,
    0                              AS `ordering`,
    enabled                        AS published,

    -- Idioma e publicação
    NULL                           AS user_ids,
    '*'                            AS language,
    NULL                           AS indexed_content,
    NULL                           AS tags,
    NULL                           AS indicators,
    publish_on                     AS publish_up,
    NULL                           AS publish_down,

    -- Configurações
    NULL                           AS params,
    NULL                           AS view_url,
    ''                             AS file_size,
    NULL                           AS document_history,

    -- Controle
    0                              AS is_locked,
    0                              AS locked_by,
    NULL                           AS locked_time,
    NULL                           AS owner_group_ids,
    0                              AS accesspicker,

    -- Download
    -1                             AS download_limit_per_user,
    0                              AS send_reminder,
    NULL                           AS download_password,

    -- Finalização
    0                              AS exclude_indexing,
    0                              AS missing_files,
    0                              AS checked_on,
    0                              AS disable_download,
    0                              AS hide_search_engines

FROM sombraa1_camara_ribeirao.gymb7_docman_documents;
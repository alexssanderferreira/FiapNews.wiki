# Levantamento de Requisitos para o Portal de Notícias

## Introdução

O objetivo deste documento é definir os requisitos e critérios de aceitação para o desenvolvimento de um portal de notícias usando a plataforma .NET. Este portal permitirá a publicação, edição e visualização de notícias de várias categorias, além de oferecer opções de assinatura com planos básicos e premium.

![image](https://github.com/RafaelPontin/fiapnews/assets/16031920/c8397875-4a08-4931-a5d4-75ef36a22e7a)

## Requisitos Notícias

1. **Categorias de Notícias**
   - As notícias devem ser categorizadas por Categoria (por exemplo, política, esportes, tecnologia, entretenimento).
   - Os administradores podem adicionar, editar e excluir categorias. 

2. **Gerenciamento de Notícias**
   - Os autores podem criar, editar e excluir notícias.
   - Cada notícia deve ter os seguintes campos obrigatórios: título, conteúdo, autor, categoria, data e hora de criação e região.
   - Além dos campo obrigatórios a notícia pode ter: subtítulo, lead, imagens, notícias relacionadas e tags.
   - Os usuários podem visualizar as notícias por categoria.

## Requisitos Usuário

4. **Gerenciamento de Usuários**
   - Os usuários podem se cadastrar, fazer login e alterar senhas.
   - Os usuários podem alterar nome, e-mail, e foto.
   - Existem três tipos de usuários: administradores, autores e assinantes.
   - Os administradores têm acesso completo ao sistema.
   - Os autores podem criar e editar notícias.
   - Existem dois tipos de assinantes (pago e gratuito)


5. **Comentários**
   - Os assinantes pagos podem comentar em notícias.
   - Os comentários podem ser moderados pelos administradores antes da publicação.


## Requisitos de Assinatura

6. **Gerenciamento de Assinaturas**
   - Os assinantes têm um perfil que inclui informações como nome, foto e e-mail.
   - Os assinantes podem escolher entre uma assinatura Básica(gratuito) ou Pago.
   - Cada plano de assinatura deve ter um preço associado.

## Requisitos de Autor

7. **Autores**
   - Os autores têm um perfil que inclui informações como nome, redes sociais, descrição, e-mail e foto.

## Critérios de Aceitação

Os seguintes critérios devem ser atendidos para considerar o portal de notícias como completo:

1. Os usuários podem se cadastrar, fazer login e alterar senha.

2. Os administradores podem adicionar, editar e excluir categorias.

3. Os autores podem criar, editar e excluir notícias com sucesso.

4. Os assinantes podem escolher entre uma assinatura Gratuita ou Pago.

5. Os assinantes, administradores e autores podem comentar em notícias.

6. Os administradores podem moderar comentários.

7. As medidas de segurança estão implementadas e eficazes.